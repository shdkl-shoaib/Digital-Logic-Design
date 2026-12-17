# Digital Logic Design — A-TEK AT-700 Lab Simulator

[![Latest Release](https://img.shields.io/github/v/release/shdkl-shoaib/Digital-Logic-Design?label=Download%20Latest%20Release&color=10b981&style=for-the-badge)](https://github.com/shdkl-shoaib/Digital-Logic-Design/releases/latest)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011-0284c7?style=for-the-badge)](https://github.com/shdkl-shoaib/Digital-Logic-Design/releases/latest)
[![Offline First](https://img.shields.io/badge/Mode-Offline--First%20%2B%20Auto--Update-f59e0b?style=for-the-badge)](https://github.com/shdkl-shoaib/Digital-Logic-Design/releases/latest)

**Digital Logic Design** is an offline-first, hardware-realistic **A-TEK AT-700 Portable Digital Lab Trainer** desktop simulator built for **AUST EEE-2104 Digital Logic Design** (Experiments 1–9) and general Boolean/TTL breadboard prototyping.

Download the latest compiled Windows release from **[Releases](https://github.com/shdkl-shoaib/Digital-Logic-Design/releases/latest)**.

> [!NOTE]
> **Source Code & Repository Policy:** All application source code, internal build logic, tests, and hidden configuration files are kept **private** (`All Rights Reserved`). This public repository hosts **compiled software releases, documentation, and automatic update manifests only** — zero source code files are published here.

---

## Release Download (Windows Desktop)

- **Latest Release:** [`Digital-Logic-Design-v1.0.0-Windows.zip`](https://github.com/shdkl-shoaib/Digital-Logic-Design/releases/latest)
- **Built-in Force Auto-Update:** Whenever the app is launched with an internet connection and a newer tag is published in [GitHub Releases](https://github.com/shdkl-shoaib/Digital-Logic-Design/releases), the app automatically notifies you to download and apply the latest release while staying 100% silent when offline.

---

## What Is This App?

**Digital Logic Design** replicates the physical **A-TEK AT-700** hardware trainer panel directly on your laptop so you can wire, test, debug, and verify digital logic circuits before stepping into the physical lab:

- **Hardware-Realistic AT-700 Trainer:** Fixed 2-strip 64-column breadboard with outer `+5V` / `GND` power rails, `SW0–SW7` data toggle switches, `LVL0–LVL1` switches, `Pulse A/B`, `1Hz / 2Hz / 5Hz` clock generator, 3-state logic probe (`HIGH`, `LOW`, `Z / ERR`), `LED0–LED7` output monitors, and Common-Anode 7-Segment display.
- **Experiments 1–9 Presets (`Exp 1–9`):** Pre-wired, hardware-verified setups covering Basic TTL Gates (`7400`, `7402`, `7404`, `7408`, `7432`, `7486`), NMOS NOT, K-Map Simplification, Half/Full Adders, 4-Bit Binary & BCD Adders (`74283`), `4:1` / `8:1` MUX & `1:4` DEMUX (`74151`, `74153`, `74139`), Priority Encoder & 7-Segment Decoder (`74147`, `7447`), Latches/Flip-Flops (`7474`, `7476`), and Johnson / Ripple Counters (`7490`, `7493`).
- **Formula → Circuit Auto-Builder:** Enter any Boolean expression or minterm specification (e.g., `f = AB + BC' + CA`, `F(A,B,C,D) = Σm(0,1,3,5,8,9,14,15)`) to automatically minimize via Quine–McCluskey + Petrick's method and synthesize a ready-to-run 74xx breadboard + schematic.

---

## How It Works

1. **4-State Hardware Simulation Engine:** Every node on the breadboard is evaluated across four states — `0` (LOW), `1` (HIGH), `X` (Contention / Fault), and `Z` (Floating / High-Z). Unpowered ICs (`VCC` / `GND` missing) will not drive outputs, and `+5V`-to-`GND` shorts immediately trigger fault alerts and blinking red fault wires.
2. **Unit-Delay Timing & Glitch Detection:** Sweeps all Gray-code input transitions to detect static hazards/glitches and renders live timing waveforms underneath the board.
3. **Inter-Hole Alley & Zero-Overlap Routing:** Breadboard wires route exclusively through empty inter-column alleys and row gaps so holes and jacks stay clickable, while **74xx IC Schematic** and **Gate-Level Logic Diagram** views update in live sync.
4. **X-Ray DIP View & Live K-Map / Truth Table Sync:** Toggle **X-Ray** to inspect internal logic gates and pin-to-gate wiring inside each 74xx IC package; toggle switches live on the board and watch Truth Table / K-Map cells highlight in real time.
5. **`.at700` Native File Workflow:** Save, Save As, and Open `.at700` circuit files just like LTspice; double-clicking any saved `.at700` file opens it directly inside **Digital Logic Design**.

---

## How to Use

### 1. First-Time Installation (Windows 10 / 11)
1. Ensure **[Node.js (LTS)](https://nodejs.org/)** and **[Microsoft Edge](https://www.microsoft.com/edge)** (pre-installed on Windows 10/11) are available.
2. Download the latest release zip from **[Releases](https://github.com/shdkl-shoaib/Digital-Logic-Design/releases/latest)** and extract it to a permanent folder.
3. Double-click **`Install-Digital-Logic-Design.cmd`** once — it automatically creates your **Desktop** & **Start Menu** shortcuts and registers the **`.at700`** file association.
4. From then on, launch **Digital Logic Design** anytime from your Desktop icon!

### 2. Building & Testing Circuits
- **Load a Lab Preset:** Open **Presets** from the top bar and pick any **Exp 1–9** circuit.
- **Auto-Build from Formula:** Click **Build from equation**, type a Boolean formula or `Σm(...)`, and generate both the breadboard wiring and minimized SOP/POS + K-Map.
- **Wire Manually:** Click any hole/jack to start a wire and click another hole to connect; right-click any wire or IC to delete (with safety confirmation).
- **Practice vs. Exam Mode:** Use **Practice Mode** with **Blind Mode** toggled off to wire side-by-side against the reference board, or switch to **Exam Mode** and click **Verify Circuit** to run exhaustive truth-table checking.
- **Save & Reopen Anytime:** Use **File → Save / Save As** to save `.at700` circuit projects anywhere on your PC and double-click them later to reopen directly in the app.

---

## Languages & Technologies Used

| Layer | Technology | Official Link |
| :--- | :--- | :--- |
| **Core Language** | TypeScript | [typescriptlang.org](https://www.typescriptlang.org/) |
| **UI Framework** | React 18 | [react.dev](https://react.dev/) |
| **Styling System** | Tailwind CSS v4 | [tailwindcss.com](https://tailwindcss.com/) |
| **Desktop & Local Runtime** | Node.js | [nodejs.org](https://nodejs.org/) |
| **Production Bundler** | esbuild | [esbuild.github.io](https://esbuild.github.io/) |
| **Vector Hardware & Schematics** | HTML5 SVG & DOM | [developer.mozilla.org/SVG](https://developer.mozilla.org/en-US/docs/Web/SVG) |
| **UI Iconography** | Lucide Icons | [lucide.dev](https://lucide.dev/) |
| **Windows Shell & Shortcut Integration** | PowerShell & Windows Script Host | [learn.microsoft.com/powershell](https://learn.microsoft.com/en-us/powershell/) |
| **Auto-Update Distribution** | GitHub Releases API | [docs.github.com/releases](https://docs.github.com/en/rest/releases) |

---

## Developer & Links

- **GitHub:** [@shdkl-shoaib](https://github.com/shdkl-shoaib)
- **LinkedIn:** [linkedin.com/in/shdkl-shoaib](https://www.linkedin.com/in/shdkl-shoaib/)
- **Email:** [shdkl.shoaib@gmail.com](mailto:shdkl.shoaib@gmail.com)
