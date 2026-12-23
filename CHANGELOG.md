# Changelog

All notable changes to CC Spec Checker. Versions follow the build order:
build 1 is 0.1, build 2 is 0.2, and so on; build 18 ships as 1.8 — the
0.x series ends here, the app is stable, so the next release moves to
1.x. The version number is shown in the window title and the header.

## 2.4.4 — 2026-12-23

- A CPU temperature reading of 0 is no longer shown as a real temperature. On AMD Ryzen, the sensor exists even when it cannot be read — no PawnIO driver, or not running as administrator — and reports 0, so the card showed "0C package" and hid the Install PawnIO driver button that fixes it. Zero readings are now treated as unavailable, so the card shows the install or restart-as-admin guidance instead. The same rule applies to board and RAM temperatures, and every CPU temperature sensor is now written to the log.

## 2.4.3 — 2026-12-17

- The Memory card now shows the speed the RAM is actually running at. It read the module's rated SPD speed, which many boards report as the JEDEC base (2133 on DDR4) even with XMP running 3600 — so a 3600 kit read as 2133MHz while Task Manager showed 3600. The card, the per-stick lines and the text report now use the configured clock speed, falling back to the rated speed only when a board reports no configured value.

## 2.4.2 — 2026-12-05

- The Processor card headline no longer shows the base clock Intel writes into the Windows name: "Intel Core i5-10400F CPU @ 2.90GHz" now reads "Intel Core i5-10400F CPU". The clock was the base clock, not the boost, and the model number already says which chip it is. AMD, Core Ultra and ARM names never carried a clock tail, so they are unchanged.

## 2.4.1 — 2026-11-30

- The Graphics card headline no longer reads "VRAM unknown VRAM" when
  memory cannot be determined: the fallback is "Unknown", so the
  headline reads "Unknown VRAM".
- Integrated graphics never shows a board-partner brand, even when VRAM
  is unknown: integrated-ness is decided from the GPU name (Intel UHD /
  HD / Iris, AMD APU), not from the VRAM lookup succeeding.
- The GPU name no longer trusts WMI alone: when WMI reports "Microsoft
  Basic Display Adapter" but DXGI reports the real name for the same
  card, the DXGI name is shown. When DXGI agrees there is no driver,
  the name stays as reported.

## 2.4 — 2026-11-26

- AMD Ryzen temperature now reads: LibreHardwareMonitor reports the
  Ryzen temp as "Core (Tctl/Tdie)" with no "Package" sensor, so the
  card used to say "not available" even with the driver installed.
  That reading now stands in for the package temp.
- The Graphics card lists every GPU, discrete first: on laptops and
  Ryzen desktops with integrated graphics the integrated GPU used to
  be the only one shown. The discrete card now leads, and the
  integrated one gets its own line.
- A thin line separates the GPU entries on multi-GPU machines, so the
  second card never reads like it belongs to the first. Single-GPU
  machines look exactly as before.
- Integrated graphics memory is labelled honestly: "128 MB Dedicated
  + 8 GB Shared" instead of a bare "0 GB".
- Integrated graphics shows no board-partner brand: the name already
  says Intel or AMD, and the subsystem vendor would only name the
  board maker. Discrete cards still show theirs.
- GPU temperature is matched to its exact card by PCI key (vendor,
  device and subsystem), with NVIDIA order as the fallback: WMI lists
  the integrated GPU first, so a plain adapter index would land the
  temperature on the wrong card. (VRAM size was tried as the key
  first — NVAPI's memory query returns 0, and DXGI reports less than
  the full VRAM, so it can never match exactly.)
- CPU temperature always shows both numbers: the package temp and the
  hottest core, even when they are equal. The hottest core used to be
  hidden when it matched the package temp, which looked like the
  reading was missing.

## 2.3 — 2026-11-26

- The PawnIO driver (v2.2.0, signed, by namazso) is bundled now, so
  CPU temperature works without a separate install. The driver is
  installed only if you agree — one prompt in the app, then one
  administrator approval — and never silently. Remove it in
  Settings › Apps › PawnIO.
- The status line no longer says the tool changes nothing: it reads
  only, and installs the PawnIO driver only with your permission.

## 2.2 — 2026-11-25

- MEMORY type labels follow the SMBIOS table now: DDR5 is code 34,
  LPDDR5 is 35. The old table used the WMI MemoryType numbering, so
  every DDR5 machine read as "LPDDR5" and DDR3 read as "FBD2".

## 2.1 — 2026-11-25

- Tool strip: Event Viewer, Command Prompt, Programs and Features and
  Services added; Recycle Bin removed. Twelve shortcuts, two rows of six.
- Refresh, Copy and Save snapshot move to the header, next to "Restart
  as administrator" (top-right). The tool strip holds Windows tools only.
- Header shows the contact email: "Contact - ccpcbuilding@gmail.com".
- "Reliability Monitor" button label shortened to "Reliability" — it was
  clipped at the right edge at 880 wide. "Programs and Features" is shown
  as "Programs" for the same reason.

## 2.0 — 2026-11-25

- The CPU-on-motherboard icon is in the app now: the exe icon (Explorer
  + taskbar) and the window's title-bar icon. It replaces the
  binary-digits icon.
- The window is taller and narrower: 880 x 840 (was 1000 x 720).

## 1.9 — 2026-11-25

- The MEMORY channel is by stick count now: 2 or more sticks is
  "Dual Channel", 1 stick shows nothing. The 1.8 WMI-depth rule is
  dropped — it reported Single from a depth of 1 on some boards.

## 1.8 — 2026-11-25

- Icons on every card and every tool-strip button: vector icons
  from Material Design Icons (Apache 2.0) — a chip for the processor, a
  card for the graphics, a stick for the memory, a board for the
  motherboard, a drive for storage, the Windows logo for the OS — and
  matching icons on Refresh, Copy, Save snapshot and the Windows tools,
  plus a shield on the "Restart as administrator" button. They take the
  theme colour, so they stay green in both themes.
- The MEMORY line no longer says "Single Channel": a Single
  reading is not trustworthy — some boards report InterleaveDataDepth 1
  even when the memory controller runs dual — and a 2-stick count is a
  guess, not a measurement. The channel is shown only when WMI
  positively reports a multi-way interleave (Dual / Quad); otherwise
  the line shows nothing.
- Version 1.8: the 0.x series ends here — the app is stable, so build 18
  ships as 1.8.

## 0.17 — 2026-11-25

- Fixed: RAM detection was broken in 0.16 — the MEMORY card showed "0 GB /
  No RAM sticks found" even though RAM was installed. The 0.16 query
  asked WMI for CASLatency, which is not a Win32_PhysicalMemory property
  (Microsoft's class definition lists 36 properties; CASLatency is not
  one), so the whole query failed and the app saw zero sticks. The query
  no longer asks for it.
- The CL is gone from the MEMORY line: there is no WMI field for the
  running CAS latency — it lives in the SPD chip on the stick and is
  readable only via the SMBus with a driver. No CL is shown rather than
  a guessed one. The channel mode stays ("Dual Channel").

## 0.16 — 2026-11-25

- MEMORY card: the summary line now shows the negotiated CAS latency and
  the channel mode — "2 sticks · DDR4 @ 3200MHz · CL16 · Dual Channel".
  The CL is the running value WMI reports per stick, not the kit's rated
  CL; when the sticks disagree, the loosest one is shown, because the
  memory controller runs them all at that timing. The channel comes from
  WMI's interleave depth when the BIOS reports it, otherwise from the
  stick count.
- GRAPHICS card: the board-partner brand next to the model. Read from the
  PCI subsystem vendor ID in the device's PNPDeviceID; unknown vendors
  show no brand rather than a guess.
- Fixed: the drive-letter lines (0.15) never appeared — the volume
  mapping joined on a DeviceID that WMI object paths escape with doubled
  backslashes, so no drive ever matched its volumes. Unescaped now.

## 0.15 — 2026-11-25

- Dark / Light / System theme toggle (button under the shop credit, cycles
  Dark → Light → System; the choice is saved, System follows Windows live).
  The light theme keeps the green identity on white.
- Storage card shows drive letters with used and free space, e.g.
  "C: 123 GB used · 342 GB free".
- Quick-launch tool strip under the header, two rows of six: Refresh, Copy,
  Save snapshot, Device Manager, Disk Management, Task Manager, Settings,
  File Explorer, Recycle Bin, Disk Cleanup, Resource Monitor, Reliability
  Monitor.
- The shop name in the header credit is a button to the CC Facebook page.
- CPU temperature message reworded: "Restart as Admin to check CPU
  temperature".
- Window 1000×600 → 1000×720 so all six cards stay visible with the strip.

## 0.14 — 2026-11-25

- Header shows the version ("CC SPEC CHECKER v0.14") and the shop credit:
  "Presented to you by CC Computer Corner (Yangon, Myanmar)" with both
  phone numbers.
- Window 1280×800 → 1000×600, compact.

## 0.13 — 2026-11-25

- Cards only: the detail sections under the cards are gone. Each card
  carries all its info, one glance is enough.
- Drive types really fixed: "SSD (NVMe)", "HDD (SATA)", "Removable (USB)"
  — the same labels Task Manager shows. (The previous build read the
  Storage class values with the wrong integer width, so every drive fell
  back to "Fixed hard disk media".)

## 0.12 — 2026-11-25

- CPU temperature is back on the Processor card, on its own line under the
  specs.
- "(via DXGI)" removed from the VRAM line — the provenance belongs in the
  log.
- Real drive type from MSFT_PhysicalDisk (first attempt; see 0.13 for the
  fix).
- Version numbering adopted from here on: build 12 is 0.12. The 0.12 exe
  itself was never released — superseded by 0.13 the same day.

## 0.11 — 2026-11-25

- One scrolling page: cards on top, all sections below, no separate tabs.
- CPU card shows cores / threads / cache only. Max clock removed — WMI's
  MaxClockSpeed is the base clock, not the boost.
- Drive Health removed (the WMI SMART class is not exposed by these
  drives).
- Drive temperature removed — the sensor read 94°C for a drive that reads
  39°C in HD Sentinel.
- DDR type fixed: some BIOSes report code 26 for DDR4 DIMMs; the
  mapping now uses the correct WMI codes (25 = DDR4, 33 = DDR5) with a
  speed cross-check.

## 0.10 — 2026-11-25

- CPU card shows cores, threads, cache; temperature colour bands (≤70°C
  green, ≤80°C yellow, ≤97°C orange, above red) on CPU, GPU, board and
  RAM temperatures.
- GPU hotspot temperature when a third sensor exists.
- RAM card shows DDR4/DDR5 and per-stick vendor; motherboard and SSD
  temperatures when available.
- OS card shows Windows activation.

## 0.9 — 2026-11-25

- Full modern redesign: six-card dashboard (Processor, Graphics, Memory,
  Motherboard, Storage, Operating System), VRAM as the Graphics headline.
- Engine rebuilt to a structured model; the plain-text report is rendered
  from the same model, so snapshots and clipboard are unchanged.

## 0.8 — 2026-11-25

- "Restart as administrator" button in the header (visible only when
  unelevated). Cancelling the UAC prompt keeps the app running unelevated.
- SMART read now reports the honest reason when it cannot read (not
  exposed / needs administrator rights / other).

## 0.7 — 2026-11-25

- AMD GPU temperature (ADL) removed entirely — the ADL builds crashed on
  real AMD hardware at launch (0xc0000005), twice, and the heap fix did
  not resolve it. AMD cards show no temperature rather than crashing.
- Verified clean on real hardware.

## 0.6 — 2026-11-25

- ADL memory allocation fixed to use the CRT malloc/free (the first crash
  was suspected to be a heap mismatch). Still crashed the same way — the
  diagnosis was wrong; see 0.7.

## 0.5 — 2026-11-25

- AMD GPU temperature via ADL (first attempt). Crashed at launch on real
  AMD hardware (0xc0000005).

## 0.4 — 2026-11-25

- VRAM shown as whole gigabytes ("8 GB", "12 GB") instead of raw
  megabytes. DXGI reports available dedicated memory, slightly under the
  rated size, so the display rounds to the nearest whole GB.

## 0.3 — 2026-11-25

- SMART drive health reading added (WMI MSStorageDriver_FailurePredictStatus).

## 0.2 — 2026-11-25

- GPU temperature via NVAPI (NVIDIA driver, no kernel driver needed).
- CPU and board temperatures via LibreHardwareMonitor (PawnIO driver,
  opt-in).
- CPU temperature honestly reports "not available (PawnIO driver not
  installed)" when the driver is absent — never a fake number.

## 0.1 — 2026-11-25

- First build: portable single exe, read-only, unelevated by default.
- VRAM via DXGI: an 8 GB card reads "8192MB", where Speccy showed
  "4095MB" (WMI's 32-bit AdapterRAM cap).
- Dashboard cards for processor, graphics, memory, motherboard, storage
  and operating system; snapshot (save the report as text, copy to
  clipboard).
