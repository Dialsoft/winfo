# WinFo - what's new

## Version 1.12.0 - 2026-12-29

- **New Displays page** (Hardware): everything about every screen - laptop panel, monitor or TV - in plain English:
  - What it is: maker, model, the laptop panel's own part number (click to look it up), serial number, product code, and when it was made
  - How it's connected: HDMI, DisplayPort, USB-C / Thunderbolt or built-in; what its HDMI input can do (HDMI 2.1 FRL, 2.0, 1.4); DisplayPort version and lanes; the graphics card driving it
  - Size and sharpness: screen size, native resolution, aspect ratio, pixels per inch, and Windows' scale
  - Speed: the resolution and exact refresh rate in use, the top refresh rate, every refresh rate Windows offers, and the variable refresh range (FreeSync, G-SYNC Compatible, Adaptive-Sync, HDMI VRR)
  - Color: panel bits per color, what is sent right now, color gamut (sRGB, DCI-P3, Adobe RGB and BT.2020 coverage), white point, gamma, LCD or OLED
  - HDR: HDR10, HLG, Dolby Vision, HDR10+, with peak, full-screen and black brightness; whether HDR and wide color are on in Windows, and the SDR content brightness
  - Speakers and sound formats, gaming features (ALLM, DSC), laptop brightness, touch screen and pen, every resolution offered, and the raw EDID data
- **Amber warnings** when a display isn't at its native resolution (blurry text) or runs below its top refresh rate (for example a 144 Hz monitor left at 60 Hz), with how to fix it. Both can be turned off in Settings > Displays
- The Summary's Graphics card now has a line per display (resolution and refresh in use, amber when not at its best); the Graphics page links each display to the Displays page
- **Service tag**: shown as the maker names it - Dell's Service Tag with its Express Service Code, HP's serial number with its product number, Lenovo's serial number with its machine type / model - in the This PC box, on the Summary and on the Computer / BIOS page. Click it to copy it and open the maker's warranty page. Custom-built PCs say so and show the motherboard's serial number

## Version 1.11.2 - 2026-12-25

- **New installer**: WinFo-Setup.exe now uses the Dialsoft installer, the same one as DIALMENU - the animated Dialsoft logo, a folder page that checks as you type (WinFo open, version already installed, free space), a progress bar with details, and "What's new" release notes built in
- Installs **for everyone who uses this computer**, in C:\Program Files\WinFo (Windows asks for administrator rights), with a Dialsoft group in the Start menu, an optional desktop shortcut and an entry in Settings > Apps. Silent install for IT: WinFo-Setup.exe /S (and /D=folder to choose the folder)
- Copies from the old installer (in your own account's AppData folder) are replaced by the new one automatically; your settings and saved snapshots are kept
- **Updates for WinFo in Program Files**: WinFo downloads the new WinFo-Setup.exe, checks it (size, SHA-256 checksum and that it's Dialsoft's), and runs it quietly - Windows asks once for administrator rights, then WinFo restarts on the new version. The portable WinFo.exe keeps updating itself in place, as before
- The uninstaller has the same look, says what goes and what stays, and only deletes your settings and snapshots when you tick the box

## Version 1.11.1 - 2026-12-03

- Graphics driver versions now also show the **graphics maker's own version number**, so they match the NVIDIA app, AMD Software and Intel's driver assistant. Windows numbers drivers differently: for example Windows' 32.0.16.2101 is NVIDIA 621.01 - so if the NVIDIA app offers 621.47, that's a newer driver. Shown on the Graphics page, the Drivers page and the Summary's Graphics card (NVIDIA and Intel worked out from Windows' number; AMD's Adrenalin version read from what AMD's installer recorded)

## Version 1.11.0 - 2026-12-03

- New **Processor Health** page (Hardware): the Intel 13th / 14th Gen "Vmin Shift" check. Many Core i5 / i7 / i9 desktop processors of those generations (for example the i9-13900K and i9-14900K) can be permanently damaged by too much voltage unless the motherboard BIOS has Intel's fix. WinFo tells you whether this processor is affected (using its model and CPUID signature, so the unaffected Alder Lake-based chips and laptop chips are recognized), which microcode the BIOS provides, and which of Intel's fixes (0x125, 0x129, 0x12B, 0x12F) are included or missing
- **Signs of damage**: processor hardware errors (WHEA), WHEA blue screens (0x124) and program crashes - especially illegal-instruction and access-violation crashes - from the last 90 days
- Motherboard, BIOS version and date, a direct link to the board's BIOS download page (MSI boards go straight to their own BIOS page), the BIOS settings Intel recommends (Intel Default Settings; PL1 / PL2 253 W and 307 A for the i9-13900K / 14900K), how to test the processor (Intel Processor Diagnostic Tool, OCCT) and the 5-year warranty
- A **Summary notification** with an "Open Processor Health" link when an affected processor isn't protected or shows signs of damage, and the status on the Summary's Processor card
- The fleet spreadsheet (/fleet) has a new **Intel 13/14th Gen protection** column, added at the end so existing spreadsheets stay lined up
- **Settings > Processor health check**: switch the notification on or off, choose the microcode needed (Intel's current advice, 0x12F, by default - pick a newer one if Intel releases it) and how many days of event logs to search

## Version 1.10.0 - 2026-11-24

- New **.NET Readiness** page (Software): can this PC or server run programs built with **.NET 11**, and **.NET 12** as planned? .NET 11 requires a processor with the x86-64-v2 instruction sets (CX16, POPCNT, SSE3, SSSE3, SSE4.1, SSE4.2) - without them .NET 11 programs won't start. Green or red verdict, every instruction set checked, start-up speed (x86-64-v3), and the .NET versions already installed
- Reads the processor directly (CPUID, like Sysinternals Coreinfo), so older servers (Windows Server 2012 R2 / 2016) are checked correctly too; the System Summary instruction-set tags use it as well
- **Virtual machines**: shows what the VM passes through and the Hyper-V, VMware EVC and Proxmox/KVM settings that can hide the needed instruction sets
- The Summary's **Processor** card shows the .NET 11 / 12 verdict, and the fleet spreadsheet (/fleet) has a new **.NET 11 ready** column (added at the end, so existing spreadsheets stay lined up)
- Fixed: in fleet spreadsheets the "Age (years, from BIOS)" column title split into two, shifting the titles after it by one. WinFo now repairs the title line of an existing spreadsheet by itself the next time it adds a PC

## Version 1.9.9 - 2026-11-17

- New **TPM (Security Chip)** page under Hardware: whether the TPM is there and switched on, version 1.2 or 2.0, who made it (INTC = Intel PTT built into the processor, AMD fTPM, or a separate chip), its firmware and whether Windows can use it - with links to tpm.msc and Windows Security
- **Works without Run as Admin**: the TPM version is now read for normal users too, so the Windows 11 checks no longer say "run as Administrator" for the TPM
- **Turned off in the BIOS?** When no TPM is visible, WinFo says so and names the setting for this PC's maker (Dell, HP, Lenovo, MSI, ASUS, Gigabyte, ASRock, Acer, Surface)
- **Virtual machines**: step-by-step instructions to give a VM its own virtual TPM in Hyper-V, VMware Workstation and VirtualBox (the PC's own TPM is never used by a VM - the usual reason Windows 11 setup in a VM says "This PC must support TPM 2.0")

## Version 1.9.8 - 2026-11-12

- Help > About now lists the trademarks WinFo mentions (Intel, AMD, NVIDIA, Qualcomm, Microsoft and others) and their owners, and states that WinFo isn't affiliated with or endorsed by them. The user manual's Credits section has the same notice
- Spelling: "license" (American) everywhere

## Version 1.9.7 - 2026-11-11

- **One Summary**: the separate System Summary page is gone - its pictures now sit right in the Summary cards: the processor chip (with codename and P + E cores), one memory stick per slot (empty slots outlined), a graphics card or built-in graphics chip, a picture of each drive, the motherboard with its chipset, and Windows security tags (UEFI, Secure Boot, TPM, VBS, HVCI). Hover over a picture for the full details; click it for the card's page
- **Core meter on the right edge** of the window, on every page: overall load, average clock and one moving bar per core with its MHz. Pop out (or double-click it) for its own window; View > Core meter hides it. It takes no readings while hidden or minimized
- Manual and explainer video updated to match

## Version 1.9.6 - 2026-11-11

- New **installer**: WinFo-Setup.exe installs WinFo just for you (no administrator password needed), with Start menu shortcuts for WinFo and its user manual, an optional desktop shortcut, and an uninstaller in Settings > Apps. The portable WinFo.exe is still there for USB sticks and customer PCs. Both keep themselves up to date
- New web page with the explainer video, downloads and manual: **dialsoft.com/winfo**. The Help tab's Explainer video button opens it, so the video plays right in the browser
- Updated explainer video, now including the Thermal card and the System Summary with its live core meter

## Version 1.9.5 - 2026-11-11

- New **System Summary** page (first under Hardware, and **System summary** on the Home tab): the whole PC at a glance with pictures - the processor chip, the motherboard, one memory stick per slot (empty slots outlined, so you can see where memory can be added), a graphics card or built-in graphics chip, and each drive (NVMe, SSD, hard drive or USB)
- Processor details: codename (e.g. Raptor Lake Refresh), performance + efficiency cores, caches, microcode, and instruction sets as green (supported) / gray tags
- **Core meter**: one bar per processor core that moves with how busy it is, with its current speed in MHz (P-cores and E-cores labeled). **Pop out** - or Tools > Core meter - opens it in its own small window that can stay on top
- Live overall processor load, average clock and memory in use; Windows security tags (UEFI, Secure Boot, TPM, VBS, HVCI, Hypervisor)
- The user manual has a new System Summary section

## Version 1.9.4 - 2026-11-10

- New **Thermal** card on the Summary, updating every second: overall Normal / Warm / Hot, processor, graphics and each drive's temperature, fan speed, whether the PC is **slowing itself down to cool off** (thermal throttling), and the **last 30 days** of overheating Windows recorded (overheating shutdowns and slow-downs) - so a heat problem shows up even if the PC is cool right now
- A heat problem is impossible to miss: the whole Thermal card turns amber or red, and while anything is hot or throttling a red **Overheating right now** notification sits at the top of the Summary, with Diagnose with AI
- Event Log Problems and notifications now recognize overheating shutdowns (Windows shut the PC down or hibernated it to protect it from heat)
- Processor temperature: Windows has no driver-free way to read it. WinFo picks it up automatically while the free LibreHardwareMonitor is running; many laptops also show a firmware (motherboard) reading without it. Hover the line for details
- Spelling: American spelling throughout (color, gray, center...)

## Version 1.9.3 - 2026-11-09

- This PC box (bottom of the left panel): new **Domain** line under the computer name - the Active Directory domain the PC is joined to, "Workgroup: <name>" if it isn't, and Entra ID (Azure AD) joins. The Local IP line now says **(DHCP)** or **(static)**, and a new **DNS** line shows the DNS servers in use (tooltip: whether they came from DHCP or were typed in by hand)
- New **User manual** (PDF, 27 pages) and a 2-minute narrated **Explainer video** - open them from the new buttons on the ribbon's Help tab, or from WinFo's web page
- Command line: /report, /safeguards or /fleet without a file name after it now stops with an error (exit code 1) instead of silently doing nothing

## Version 1.9.2 - 2026-11-09

- The QUIC check now explains itself: what QUIC (HTTP/3) is and who uses it, why it sometimes breaks (ERR_QUIC_PROTOCOL_ERROR), how WinFo tests it, and the common causes - firewalls/UTMs that filter web traffic (SonicWall, FortiGate, Sophos, WatchGuard, Meraki...), VPNs and tunnels that drop full-size packets, security software that inspects web traffic on the PC, and ISP equipment - with what to do about each. Shown on the Network Speed Test page even before a test is run; hover any line for the full text

## Version 1.9.1 - 2026-11-09

- Much faster Summary at startup: the dashboard now appears straight away and each card fills in the moment its information is ready, instead of everything waiting for the slowest check. The 13 Summary checks (computer, storage, network, security, users, file sharing, activation, Windows 11, Safeguards, changes, printers, battery, health) now run at the same time, and slow lookups that several cards need (installed programs, user accounts, security software, BitLocker, file-sharing checks) are done once and shared
- The time each Summary check takes is written to startup.log, to pinpoint anything still slow on a particular PC

## Version 1.9.0 - 2026-11-09

- New Tools > Memory Test: tests the computer's memory (RAM) for faults while Windows keeps running. It takes 50%, 75% or 90% of the memory that's free, locks it in RAM and runs six tests on every byte (address in address, solid zeros and ones, checkerboard, walking ones, random data, moving inversions) on all processor threads - for 1, 3 or 10 passes, or until you stop it. Live tiles show memory tested, pass, errors, speed and time; any error is listed with the test, position, expected and actual value and which bits flipped, plus a plain-English list of likely causes. Results are saved to MemTests.csv
- One click schedules Windows Memory Diagnostic for a full test of all memory at the next restart, and the page shows its last result from the event log
- Memory Test button on the ribbon's Tools tab

## Version 1.8.1 - 2026-11-09

- The "This PC" box (computer name, user, connection, IP and MAC addresses, public IP) now sits at the bottom of the left panel, under the list of pages

## Version 1.8.0 - 2026-11-09

- New ribbon toolbar in the style of MAC Scout: File menu plus Home, View, Tools and Help tabs with Microsoft Fluent icons that follow the light/dark theme. Home has Back, Summary, Refresh, the Find box, reports and settings; View jumps to any page and toggles the navigation pane, dark theme, text size, notifications, tooltips, serial numbers and units; Tools opens every WinFo tool and 15 Windows tools (Event Viewer, Device Manager, Task Manager, Services, Disks, Computer Management, Network Connections, Programs, Printers, Windows Update, System Info, Control Panel, Registry, Command Prompt, PowerShell); Help has About, Check for updates, What's new and Share. Double-click a tab to collapse the ribbon - WinFo remembers
- New "This PC" box at the top of the left panel: computer name, signed-in user, connection type (Wired Ethernet or Wi-Fi with network name and link speed), local IP address, MAC address and the public (outside) IP address - the one sites like ipchicken.com show. Click a line to copy it; updates by itself when the network changes
- New QUIC (HTTP/3) check (Tools > QUIC check, and part of the speed test): tests whether the fast connection type Edge and Chrome use works on this network - blocked, large packets dropped, or fine - and can turn QUIC off in Edge and Chrome with one click (the cure for ERR_QUIC_PROTOCOL_ERROR), with Undo
- "Diagnose with AI" can open in a different browser: pick one per click from the arrow menu, or set your usual one in Settings > Notifications and AI (lists the browsers installed on the PC)

## Version 1.7.1 - 2026-11-09

- Fixed "Diagnose with AI" failing to open in Edge/Chrome (ERR_QUIC_PROTOCOL_ERROR): the link to the AI site is now much shorter. The complete question, with the full event message, is always on the clipboard - the status bar says so, and if a page doesn't load you can open the site and press Ctrl+V

## Version 1.7.0 - 2026-11-09

- Event-log notifications on the Summary dashboard: recent critical events (and serious errors like blue screens, bad disk blocks and hardware errors) appear in a strip at the top, newest first, with when they happened and how many times. New ones appear by themselves within seconds while WinFo is open. Dismiss one and it stays hidden until it happens again
- "Diagnose with AI" on every notification, in Event Log Problems (right-click) and in the event details window: opens Claude, ChatGPT, Copilot, Perplexity or Gemini with a ready-made question - the PC's model, Windows version, processor and memory, the event and its message - asking what it means and how to fix it. The question is also copied to the clipboard. Computer name, user name and serial number are never included
- New Settings section "Notifications and AI": turn notifications on or off, choose critical only / critical + serious errors / every error, how many days back, and your preferred AI assistant - all apply immediately

## Version 1.6.0 - 2026-11-01

- New section - FTC Safeguards Check: checks this PC against the technical requirements of the FTC Safeguards Rule (which applies to car dealers and other businesses that arrange financing) - BitLocker encryption, administrator accounts, unused accounts, blank passwords, password length and lockout, screen lock, UAC, Remote Desktop, remote-access tools, file sharing, supported Windows version, recent updates, antivirus/EDR, firewall, SMB1, end-of-life software (old Office, Flash, Java...), Secure Boot/TPM, sign-in auditing and log size. Each result explains why it matters and how to fix it, with a score and grade
- Printable, client-ready Safeguards report with your company name and a sign-off line for the dealership's compliance file (set the company name in Settings > Reports and snapshots); new FTC Safeguards card on the Summary
- New section - Changes Since Last Visit: WinFo saves a snapshot every time it runs and shows exactly what changed since the last visit - programs installed or removed, new administrators and accounts, startup items, scheduled tasks, services, drivers, hardware swaps, DNS/proxy changes and security settings, with risky changes flagged. Run WinFo from a USB stick and the stick remembers every PC. Compare with any earlier visit; new Changes card on the Summary
- Command-line mode for RMM tools (ConnectWise RMM, N-able, NinjaOne) and scheduled tasks - runs with no window: /report, /safeguards, /snapshot, /changes, and /fleet, which adds one line per PC to a shared spreadsheet so a whole dealer group lands in one list (model, serial, age, Windows support, Windows 11 readiness, BitLocker, antivirus, last update, drive health, Safeguards score). Run WinFo.exe /help for details

## Version 1.5.0 - 2026-11-01

- New Tools section - Network Speed Test: download and upload speed, ping, jitter and packet loss to the router, DNS server and three internet servers, DNS lookup time, speed while the line is busy (bufferbloat), public IP and internet provider, Wi-Fi signal and band - with a plain-English diagnosis of whether a problem is inside the building or at the provider. Every test is saved to SpeedTests.csv
- New section - Updates Available: Windows updates waiting to be installed (security updates flagged), plus Microsoft Store apps and programs with newer versions (via winget), with links to the Store and Windows Update to install them
- Shares & Mapped Drives is now a full security review: who can reach each shared folder and what they can do, anonymous and guest access, firewall, saved passwords on mapped drives - with a fix for every problem found
- Which SMB (file sharing) version is in use, explained in plain English, including a warning if the old, insecure SMB1 is still turned on
- New section - Users & Sign-ins: every account with its last sign-in, creation date and whether it's an administrator; new Users card on the Summary
- Event Log Problems: open Windows Event Viewer from the page, or right-click a problem to open Event Viewer straight at that log. Device Problems: open Device Manager from the page
- Fixed "&" showing as an underscore in some page titles

## Version 1.4.0 - 2026-11-01

- Printers: the IP address and host name of every network printer, on the Summary's Printers card and the Printers page (click the IP to open the printer's own web page); USB, shared and virtual printers are labeled
- New section - Activation & Licenses: whether Windows and Microsoft Office are activated, license type (OEM, retail, volume KMS/MAK, Microsoft 365 subscription), product keys, KMS expiry and activation errors explained; new Activation card on the Summary
- New section - Windows 11 Readiness: every Microsoft requirement checked (supported processor generation, TPM 2.0, Secure Boot, UEFI, memory, storage, graphics, display) with a clear verdict and how to fix what fails; new Windows 11 card on the Summary

## Version 1.3.1 - 2026-11-01

- Printers: every printer now shows its real brand and model (worked out from the device and its driver) - not just the name someone gave it
- Summary dashboard: the default printer shows its brand and model too, e.g. "Front Desk - HP LaserJet Pro M404n"
- Virtual printers (Print to PDF, XPS, OneNote, Fax) are labeled as such

## Version 1.3.0 - 2026-11-01

- Printers: shows the last document printed (name, printer, pages, who printed it and when), the last printer used, a "last used" date for every printer, and the 25 most recent print jobs
- Windows keeps print history turned off by default - WinFo offers a one-click switch to turn it on (Administrator; history starts from then)
- Printers: documents stuck in the print queue are listed with their status
- Summary dashboard: new Printers card with the default printer (flagged if offline), the last document printed and any stuck print jobs

## Version 1.2.2 - 2026-11-01

- Processor links to cpubenchmark.net (PassMark): click the processor name on the Summary dashboard or the Processor page to see its CPU Mark score and ranking; a new "CPU Mark (PassMark)" line on the Processor page does the same

## Version 1.2.1 - 2026-11-01

- Summary dashboard: the Security card now shows BitLocker drive encryption for every drive (On, Suspended, Encrypting with progress, Paused, Off), and warns when the Windows drive isn't protected or has no recovery key
- Security page: one BitLocker line per drive, including whether a recovery password exists
- Storage page: clearer BitLocker states on each drive letter

## Version 1.2.0 - 2026-11-01

- BIOS age check: a BIOS older than 6 months is flagged as possibly outdated, with a link straight to the PC or motherboard maker's download site (Dell links open that exact PC's downloads using its service tag)
- The BIOS warning also appears on the Summary dashboard's Motherboard & BIOS card
- Links to web sites in saved web-page reports are clickable

## Version 1.1.0 - 2026-11-01

First public release of WinFo - System Information for Windows.

- Summary dashboard of drag-to-rearrange cards; anything needing attention is yellow or red; click any line to jump to its details
- Hardware: computer & BIOS, motherboard, processor (P/E cores), every memory stick, graphics & monitors, drives with health / temperature / wear, network & Wi-Fi, USB, printers, battery health, Device Manager problems, drivers
- Software: Windows version, activation & product key, Windows 11 readiness, security software in use (antivirus, EDR/MDR, DNS filtering - about 60 products recognized), user accounts with creation / sign-in / password dates, programs, updates, startup items, services, processes
- Event Log Problems: blue screens, sudden shutdowns, hardware & disk errors, driver crashes, failed updates, program crashes, malware detections and failed sign-ins - explained in plain English with what to do
- Live Sensors with history graphs, Benchmarks (CPU, memory, disk) that compare every PC you test, and Reports (web page, text, print/PDF)
- Light/dark theme, standard or metric units, detailed tooltips, animations, settings that apply instantly
- Automatic updates, verified before installing
- Share button: send WinFo to someone by email, Gmail, Outlook, Facebook Messenger, WhatsApp, text message, Teams, LinkedIn, X or Telegram
