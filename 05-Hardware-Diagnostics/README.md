# 05 — Hardware Fault Isolation and Workstation Recovery

**Status:** Dell Latitude 3410 power-on fault unresolved; separate Sony VAIO restoration completed.

## Dell Latitude 3410 — diagnostic case

### Symptoms
- Keyboard backlight cycles repeatedly, including on adapter insertion without pressing power.
- No successful POST, BIOS access, or sustained fan operation.
- Adapter indicator behavior changes while connected to the laptop.
- Similar startup failure was reported on battery-only power.

### Isolation tests performed
- Substitute known-good memory and test both memory slots.
- Test no-memory behavior.
- Remove SSD and repeat startup test.
- Isolate internal battery versus adapter-only operation.
- Remove/reinstall Wi-Fi card to test peripheral contribution.
- Attempt residual-power and RTC reset procedures.

### Assessment
Persistent power-sequencing failure makes a motherboard-level electrical or controller fault plausible. The exact defect is **not diagnosed**. No circuit-level measurements have confirmed a defective component, and no successful repair is claimed.

### Safe next step
Avoid repeated unstable power-on cycles. Consider qualified board-level diagnostics and compare repair cost against replacement value before buying components.

## Sony VAIO — Windows workstation restoration

A separate Sony VAIO laptop was prepared for an end user with a Windows installation and required office-oriented applications. The machine was delivered to its owner, who confirmed receipt. Windows activation was unresolved and must not be represented as licensed/activated.

## Evidence to collect
Sanitized hardware inspection photographs, a chronological fault-isolation matrix, appropriate service records, and permitted client acceptance evidence. Exclude ownership details and confidential identifiers.
