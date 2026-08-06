# Building & running JCore on Windows 10

JCore is a bare-metal x86-32 kernel built with a Linux toolchain (clang,
GNU `as`/`ld`, GRUB). There is no native Windows build path — use **WSL2**
(Ubuntu). This guide was validated end-to-end (build + boot in QEMU) on
Ubuntu 24.04 under WSL2-equivalent conditions.

## 1. Install WSL2 + Ubuntu

In an elevated PowerShell:

```powershell
wsl --install -d Ubuntu
```

Reboot if prompted, then open the "Ubuntu" app from the Start menu and
finish the first-run user setup.

## 2. Install the toolchain (inside the Ubuntu/WSL2 shell)

```bash
sudo apt-get update
sudo apt-get install -y git clang lld nasm binutils \
    qemu-system-x86 grub-pc-bin xorriso mtools
```

**Clang is mandatory — GCC does not work with this Makefile as-is:**
`CORECCFLAGS` hardcodes `-target i386-pc-linux-gnu` (a clang-only flag,
GCC rejects it), and independently, several source files (`main.c`,
`load.c`) use C99 `for(int i = ...)` declarations that GCC's `-std=gnu89`
treats as hard errors while clang only warns. Don't bother with
`gcc-multilib`.

## 3. Clone the repo

```bash
git clone https://github.com/xtenone/jcore.git
cd jcore
```

(Submodules `Zero`, `OS`, `test`, `AIZero`, `Compiler` exist but the
`Compiler` submodule's pinned commit is currently orphaned upstream —
`git submodule update --init` will fail for it. This only affects the
Java userland payload, not the kernel build below.)

## 4. Build the kernel

The stock `make jxcore` fails on a stock Ubuntu install for three
independent reasons (all fixed by flags below, **no source edits
needed**):

1. The default assembler invocation is missing `-m32` for `as`.
2. The default linker settings link as `elf_x86_64` on a 64-bit host,
   which rejects the 32-bit object files.
3. Modern clang (18.x) defaults to PIC codegen and treats a few legacy
   C89 patterns as hard errors instead of warnings.

Build with:

```bash
CC=clang make jxcore \
  COREASFLAGS=--32 \
  CORELDOPTS="-m elf_i386" \
  CORECCFLAGS="-g -nostdinc -m32 -target i386-pc-linux-gnu -std=gnu89 -fno-builtin -fno-stack-protector -Wno-error=return-type -mno-sse -mno-sse2 -mno-mmx -msoft-float -fno-pic -fno-pie -Wno-error=int-conversion -Wno-error=implicit-function-declaration -Wno-error=implicit-int -Wno-error=incompatible-pointer-types"
```

This produces `jxcore`, a statically linked 32-bit ELF (Multiboot2), in
the repo root. (Note: `DEFINES` cannot be overridden this way — GNU
Make's command-line-variable rules block `settings.makefile`'s
`DEFINES +=` lines once `DEFINES` is set from the command line. Only
`CORECCFLAGS`/`COREASFLAGS`/`CORELDOPTS` are safe to override like this,
since the Makefile assigns them with plain `=`.)

## 5. Build a bootable ISO and run it in QEMU

`run.sh` depends on the (currently broken) `Compiler` submodule and an
`i686-elf`-cross `grub-mkrescue`. Skip it — build the ISO directly with
the regular Ubuntu `grub-mkrescue` instead:

```bash
mkdir -p isodir/boot/grub
cp jxcore isodir/boot/jxcore
cat > isodir/boot/grub/grub.cfg <<'EOF'
set timeout=0
menuentry "jxcore" {
    multiboot2 /boot/jxcore
    boot
}
EOF
grub-mkrescue -o MyOS.iso isodir
qemu-system-i386 -cdrom MyOS.iso -nographic -no-reboot
```

**What "it worked" looks like:** SeaBIOS text, then the GRUB menu,
then kernel debug output on the console. You should see it reach a
`thread.c` assertion about a domain magic number / `Sched_block` —
that's expected and not a build problem: it's the kernel correctly
booting and then failing to find its `init2.jll` Java payload, because
that payload is only produced by the broken `Compiler` submodule build
that `run.sh` normally drives. Reaching that assertion proves the
bootloader → kernel entry → early init path all work.

Press `Ctrl-A` then `X` to exit QEMU (`-nographic` mode).

## Known open issues

- The `Compiler` submodule's pinned commit is orphaned upstream, so the
  full Java userland (`init2.jll`) can't currently be built from a fresh
  clone — only the bare kernel boots, without a payload to run.
- A handful of non-fatal `-Wvisibility` / `-Wincompatible-pointer-types`
  warnings remain during the build; they don't stop compilation.
