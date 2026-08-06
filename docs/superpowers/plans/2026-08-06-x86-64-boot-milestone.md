# x86-64 port van JCore — wat is er nodig (Milestone 1: boot tot eerste thread)

Status: Onderzoek/scoping — niet geïmplementeerd.
Date: 2026-08-06

## Context

`jcore` (xtenone/jcore) is een bare-metal x86-32 kernel (JX-afgeleide Java-in-kernel OS, C + AT&T-assembly) die vandaag uitsluitend als 32-bit protected-mode kernel bouwt en boot (`elf_i386`, Multiboot2, **geen paging** — draait puur op flat-segment GDT-bescherming). `MISSION.md` in de repo noemt de x86-64-port al als doel; dit plan zet dat om in een concreet, gefaseerd stappenplan.

Dit is geen kleine aanpassing: het raakt paging (bestaat nu niet), GDT/IDT/TSS-formaten (volledig andere hardware-layout op x86-64), de calling convention (cdecl-stack-args → SysV AMD64 register-args), en het objectmodel (elke Java-objectreferentie is nu een 4-byte `jint`-slot). Op basis daarvan zijn er samen met de gebruiker twee fundamentele keuzes gemaakt:
- **Objectreferenties** worden uiteindelijk volledig verbreed naar 8 bytes (native pointerbreedte), niet compressed/offset-based.
- **Scope van dit plan** is het "boot-tot-eerste-thread"-milestone: long-mode bring-up (paging, GDT/IDT/TSS, calling convention) tot en met het draaien van de eerste kernel-thread. SMP, de VESA/real-mode-BIOS-trampoline, en de volledige GC/objectmodel-migratie zijn expliciet **niet** in scope — die volgen later.

Bronnen: een architecturale inventarisatie is al gedaan en bevestigt o.a. dat `CR0.PG` nergens in `src/` wordt gezet, dat er twee GDT-definities bestaan (`src/arch/multiboot.c` = actief, `src/Assembly/asm.S` = vermoedelijk dood), en dat `linker.ld` geen `OUTPUT_FORMAT` bevat (het ELF-formaat komt puur van de `-m elf_i386`-linkerflag in `Makefile:73`).

## Aanpak: 5 fasen, elk apart testbaar in QEMU

### Fase 0 — Voorbereiding (laag risico, bouwt niets nieuws)
- `src/Headers/types.h`: `jint` → `int32_t`, `u4_t` → `uint32_t` (nu `long`, dat wordt 8 bytes onder LP64 — dit ontkoppelt "Java int-breedte" van "native pointer-breedte", de kernoorzaak van de huidige verwarring). `addr_t` is al `void*` en schaalt vanzelf mee.
- `Makefile`: nieuw `ARCH=x86_64`-pad toevoegen (`-m64 -target x86_64-pc-linux-gnu`, `-m elf_x86_64`) náást het bestaande i386-pad, niet erover heen.
- **Exit:** bestaande 32-bit ISO boot nog steeds ongewijzigd onder `qemu-system-i386` (pure regressietest).

### Fase 1 — Long-mode-transitie, los getest
- **Nieuw bestand:** `src/Assembly/longmode.S` (gemengde `.code32`/`.code64` in één object).
- **Aangepast:** `src/Assembly/crt0.S` (aanroep invoegen ná de bss-zero-loop, vóór `call multiboot_main` — regel 58 in de huidige file), `linker.ld` (page-aligned, genulde sectie voor page tables).
- Volgorde binnen `longmode.S` (moet exact in deze volgorde, eerste 5 stappen in 32-bit-adresseerbare code/data):
  1. `.code32`: statische PML4→PDPT→PD (2MB-pages) identity-mapping van laag fysiek geheugen (kernel-image + stack + marge, bv. 0–16MB) in een `.align 4096`-bss-regio.
  2. Tabel-basis → `%cr3`.
  3. `%cr4 |= PAE`.
  4. `EFER`-MSR (0xC0000080) → `LME`-bit zetten via `rdmsr`/`wrmsr`.
  5. `%cr0 |= PG` — dit landt in 32-bit **compatibility mode**, nog niet 64-bit.
  6. `lgdt` naar een kleine bootstrap-64-bit-GDT (null / 64-bit-code met L-bit / 64-bit-data, hier lokaal gedefinieerd, niet in `multiboot.c`); `ljmp $CS64, $entry64`.
  7. `.code64`-label `entry64:` zet een 64-bit stack op, schrijft een herkenbaar patroon direct naar serial 0x3F8, `hlt`-loop.
- **Aanrader:** een losstaand `make test-longmode`-target dat alleen `crt0.S + longmode.S + stack.S` linkt tot zijn eigen Multiboot2-ELF, zodat de transitie-mechaniek geïsoleerd geverifieerd wordt vóór de echte C-kernel geraakt wordt.
- **Exit:** `qemu-system-x86_64 -cdrom ... -nographic -no-reboot -no-shutdown -d int,cpu_reset,guest_errors` toont het serial-patroon, geen `#GP`/`#PF`/triple-fault in de int-log.
- **Risico's:** page-table-plaatsing mag niet overlappen met `. = 2M;` linkadres; ontbrekende CPUID long-mode-support-check (guard toevoegen, panic-loop bij afwezigheid); far-jump-operand-encodering naar 64-bit target onder GAS.

### Fase 2 — Echte GDT/IDT/TSS + globale build-omschakeling
- **Aangepast:** `Makefile` (globaal naar `-m64`/`elf_x86_64`), `src/arch/multiboot.c` (nieuwe `x86_desc`/`x86_gate` (16 bytes i.p.v. 8) / `x86_tss`-structs, `base_gdt_init`, `base_gdt_load`, verbrede `pseudo_descriptor` — huidige `unsigned long linear_base` is 4 bytes onder `-m32`, GDTR-base moet een volledig 64-bit lineair adres kunnen bevatten), `src/Headers/arch/segments.h` + `src/Headers/arch/context.h` (64-bit CS/DS-selectors toevoegen — **deze twee bestanden dupliceren nu al dezelfde constanten, blijf ze gesynchroniseerd houden**), `src/arch/irq.c` (`base_trap_inittab`/`icore_irq_inittab` — nog niet in detail gelezen, hier auditen).
- L-bit-codesegment + flat datasegment voor de permanente GDT; TSS-descriptor is een 16-byte "system segment" die **twee** GDT-slots inneemt — `GDTSZ` daarop aanpassen (klassieke stille-corruptie-bug als dit gemist wordt).
- IST1 bekabelen voor `#DF` (vector 8) en een reserve-IST voor NMI via de nieuwe TSS's IST-slots.
- Herladen van Fase 1's bootstrap-GDT naar deze permanente GDT (`lgdt` + far retf/jmp om CS te herladen).
- **Exit:** bewust een divide-by-zero triggeren; de ISR draait via de echte IDT/TSS/IST, print, loopt — geen triple fault. Bewijst gate-formaat + IST-plumbing los van scheduler-werk.
- Ook checken: `src/Assembly/timer.S:239` hardcodeert `$0x10` als ruwe literal (i.p.v. de macro zoals `hwint.S:88` wel doet) — meenemen bij het doorzoeken naar overige ruwe selector-literals.

### Fase 3 — Interrupt-return-pad + boot-pad objectconsistentie
- **Aangepast:** `src/Assembly/exception.S`, `hwint.S`, `timer.S` (`iret` → `iretq`: onvoorwaardelijk 5×8-byte SS/RSP/RFLAGS/CS/RIP-frame, i.p.v. de huidige 3×4-byte `iret`-aanname), `src/Headers/core/object.h` (nieuw `ref_t`-type van 8 bytes, alleen toegepast op de referentievelden die het domain-zero/init-thread boot-pad daadwerkelijk raakt — geen GC-brede migratie hier), `src/core/main.c` (`start_domain_zero` + de minimale class-loading die dat triggert).
- Verifiëren/documenteren dat domain-zero-bootstrap nooit een GC-cyclus triggert, zodat `src/Memory/gc_impl.h`'s `FORWARD_MASK`/`FORWARD_PTR_MASK` (nu 32-bit literals, regel 32-39) voorlopig 32-bit kunnen blijven — dit als risico actief checken, niet aannemen.
- **Exit:** timer-IRQ vuurt en keert N keer terug (geteld via een globale variabele) zonder state-corruptie — valideert `iretq`-frame-afhandeling vóór context-switching wordt toegevoegd.

### Fase 4 — ContextDesc/SysV-herontwerp, eerste thread draait (milestone compleet)
- **Aangepast:** `src/Headers/arch/context.h` (`ContextDesc`: R8–R15 toevoegen, RIP/RSP/RFLAGS naar 8 bytes verbreden, alle `PCB_*`-offsets herberekenen — nu 14 slots × 4 bytes = 56 bytes, zie huidige regels 6-39), `src/Assembly/switch.S` (`internal_switch_to`/`destroy_switch_to`), `src/Assembly/schedSWITCH.S` (hetzelfde 14-slot-patroon + `return_from_java0/1/2` herschrijven van cdecl-stack-args naar SysV-register-passing), `src/Assembly/call.S` (`callnative_special`-portal-trampoline: volledig SysV AMD64-herontwerp — RDI/RSI/RDX/RCX/R8/R9 dan pas stack; dit is het mechanisme achter `src/core/portal.c`'s `receive_portalcall`), `src/Assembly/lowlevel.S` (`movsl`→`movsq`, `0x8(%ebp)`-stack-arg-ophalen → SysV-registers), `src/core/main.c` (initiële `ContextDesc`-populatie verifiëren: RIP=entry, RSP=stack-top, RFLAGS.IF gezet, matcht nieuwe layout).
- **Exit:** de entry point van de eerste kernel-thread voert uit in 64-bit long mode en produceert observeerbare serial-output die aantoont dat register/stack-state correct is. **Dit is de definitie van "klaar" voor dit milestone.**
- **Risico's:** SysV vereist `RSP%16==0` bij `CALL`-sites (`RSP%16==8` bij function-entry) — stille bug tot SSE-code het raakt; interrupt-handlers moeten de 128-byte red zone overslaan vóór ze pushen; de selector-duplicatie tussen `segments.h`/`context.h` (weer).

## Buiten scope (vervolgwerk, niet in dit plan)
- SMP AP-bootstrap (`smp_startup.S`, `ipiint.S`)
- VESA/real-mode-trampoline (`src/Assembly/asm.S`'s `prot_to_real`/`real_to_prot` — heeft vandaag al geen long-mode-compatibel ontwerp; UEFI GOP is het waarschijnlijke alternatief)
- Volledige GC-port (`gc_impl.h`-maskers verbreden, 8-byte-referentie heap-walking in `src/Memory/gc_*.c`)
- Volledige objectmodel-migratie voorbij het boot-pad
- `src/Interface/zero_FastMemory.S`/`MEM_*`-offsets voorbij wat het boot-pad raakt

## Verificatie
- Elke fase heeft een eigen QEMU-exitcriterium (zie boven) — niet wachten tot het einde om te testen.
- Bouw-flow zoals al gedocumenteerd in `docs/BUILD-WINDOWS.md` (WSL2 + clang + `grub-mkrescue` + `qemu-system-i386 -cdrom MyOS.iso -nographic -no-reboot`) — vanaf Fase 1 wordt dit `qemu-system-x86_64`, met `-d int,cpu_reset,guest_errors -no-shutdown` toegevoegd (triple-fault-op-foute-pagetable/GDT is het verwachte faalscenario tijdens bring-up; `-no-shutdown` bevriest QEMU bij een triple fault voor inspectie i.p.v. direct af te sluiten).
- Fase 0 is een pure regressietest (bestaande 32-bit boot mag niet breken).
