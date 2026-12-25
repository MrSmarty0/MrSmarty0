<div align="center">

<img src="./assets/banner.svg" width="100%" alt="MrSmarty0 Banner" />

<br />

<img src="https://readme-typing-svg.herokuapp.com?font=JetBrains+Mono&weight=600&size=18&pause=1400&color=38BDF8&center=true&vCenter=true&width=720&height=36&lines=Game+Reverse+Engineering+%26+Emulator+Internals;Building+Native+Memory+Tooling+in+C%2B%2B+(20-40%25);Learning+Rust+by+Porting+Real+Win32+Projects;Always+Curious+%E2%80%A2+Always+Building+Something+New" alt="Typing SVG" />

<p>
  <a href="#about"><img src="https://img.shields.io/badge/About-0d1117?style=flat-square&logo=github&logoColor=38bdf8" /></a>
  <a href="#featured-work"><img src="https://img.shields.io/badge/Featured%20Work-0d1117?style=flat-square&logo=rust&logoColor=dea584" /></a>
  <a href="#stack--tools"><img src="https://img.shields.io/badge/Stack%20%26%20Tools-0d1117?style=flat-square&logo=cplusplus&logoColor=38bdf8" /></a>
  <a href="#analytics"><img src="https://img.shields.io/badge/Analytics-0d1117?style=flat-square&logo=googleanalytics&logoColor=38bdf8" /></a>
  <img src="https://komarev.com/ghpvc/?username=MrSmarty0&label=Views&color=0f172a&style=flat-square&abbreviated=true" />
</p>

</div>

---

### About

I'm a **game reverse engineering enthusiast** focused on how games and Android emulators work at the memory and binary level — turning what I learn into clean, practical Windows utilities.

- **C++ (`~20–40%`):** My primary comfort zone for Win32 memory tools, driver/DLL patchers, and `ImGui` overlays.
- **Rust (`Learning`):** Brand new to Rust and actively learning by porting real `C++` emulator bridges & `egui` / `Direct2D` tools.
- **C# & JavaScript (`Basics`):** Basic familiarity for lightweight companion utilities and web tools.
- **Mindset:** Curious, hands-on, and always learning something new through real builds.

---

### Featured Work

<table>
<tr>
<td width="50%" valign="top">

#### 🦀 [External-RPM-WPM-for-Bluestacks-5-Android-Emulator-Rust](https://github.com/MrSmarty0/External-RPM-WPM-for-Bluestacks-5-Android-Emulator-Rust)
[![Release](https://img.shields.io/github/v/release/MrSmarty0/External-RPM-WPM-for-Bluestacks-5-Android-Emulator-Rust?style=flat-square&color=38bdf8)](https://github.com/MrSmarty0/External-RPM-WPM-for-Bluestacks-5-Android-Emulator-Rust/releases/latest)
![Rust](https://img.shields.io/badge/Rust-Learning-dea584?style=flat-square&logo=rust&logoColor=black)

Pure Rust external `RPM/WPM` bridge for **BlueStacks 5 (`HD-Player.exe`)** resolving guest `CR3` and translating `GVA → GPA → HVA` with zero C++ runtime dependencies.

[Releases](https://github.com/MrSmarty0/External-RPM-WPM-for-Bluestacks-5-Android-Emulator-Rust/releases/latest) · [Source](https://github.com/MrSmarty0/External-RPM-WPM-for-Bluestacks-5-Android-Emulator-Rust)

</td>
<td width="50%" valign="top">

#### 🔧 [BlueStack-MSI5-Driver-Patch](https://github.com/MrSmarty0/BlueStack-MSI5-Driver-Patch)
[![Release](https://img.shields.io/github/v/release/MrSmarty0/BlueStack-MSI5-Driver-Patch?style=flat-square&color=38bdf8)](https://github.com/MrSmarty0/BlueStack-MSI5-Driver-Patch/releases/latest)
![C++](https://img.shields.io/badge/C%2B%2B-Win32-00599C?style=flat-square&logo=cplusplus&logoColor=white)

Standalone `C++` Win32 patcher replacing `BstkDrv_msi5.sys` & `BstkVMM.dll` on latest **MSI App Player 5** (e.g. `5.22.75.6322`) to unlock full external memory region access.

[Releases](https://github.com/MrSmarty0/BlueStack-MSI5-Driver-Patch/releases/latest) · [Packages](https://github.com/users/MrSmarty0/packages?repo_name=BlueStack-MSI5-Driver-Patch)

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### 🎯 [WinRar-AimOptimizer](https://github.com/MrSmarty0/WinRar-AimOptimizer)
![C++](https://img.shields.io/badge/C%2B%2B-Win32-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![Target](https://img.shields.io/badge/MuMu%20%2F%20HD--Player-0f172a?style=flat-square)

Lightweight `C++` utility that reduces vertical mouse drift during ADS in Android emulators (`MuMu` and `HD-Player`).

[View Repository](https://github.com/MrSmarty0/WinRar-AimOptimizer)

</td>
<td width="50%" valign="top">

#### ⚙️ [BypassAPI](https://github.com/MrSmarty0/BypassAPI) & 🧩 [UIDManager](https://github.com/MrSmarty0/UIDManager)
![Tooling](https://img.shields.io/badge/Scope-API%20%26%20Utilities-0f172a?style=flat-square)

Companion backend API endpoints and lightweight UID management/lookup utilities.

[BypassAPI](https://github.com/MrSmarty0/BypassAPI) · [UIDManager](https://github.com/MrSmarty0/UIDManager)

</td>
</tr>
</table>

---

### Stack & Tools

<table>
<tr>
<th align="left" width="33%">Languages</th>
<th align="left" width="34%">Reversing & Internals</th>
<th align="left" width="33%">Graphics & Build</th>
</tr>
<tr>
<td valign="top">

- ![C++](https://img.shields.io/badge/C%2B%2B-20--40%25-00599C?style=flat-square&logo=cplusplus&logoColor=white)
- ![Rust](https://img.shields.io/badge/Rust-Learning-dea584?style=flat-square&logo=rust&logoColor=black)
- ![C#](https://img.shields.io/badge/C%23-Basics-239120?style=flat-square&logo=csharp&logoColor=white)
- ![JavaScript](https://img.shields.io/badge/JavaScript-Basics-F7DF1E?style=flat-square&logo=javascript&logoColor=black)

</td>
<td valign="top">

- `IDA Pro` · `x64dbg` · `Cheat Engine`
- `Frida` (`IL2CPP` runtime hooks)
- `PE` / `ELF` / `IL2CPP` analysis
- `GVA → GPA → HVA` emulator memory

</td>
<td valign="top">

- `Win32 API` · `Direct3D 11` · `Direct2D`
- `Dear ImGui` · `egui`
- `Visual Studio` · `VS Code` · `Cargo`
- `Git` · `GitHub Actions` · `NuGet`

</td>
</tr>
</table>

---

### Analytics

<div align="center">
  <img height="160" src="https://github-readme-stats.vercel.app/api?username=MrSmarty0&show_icons=true&theme=tokyonight&hide_border=true&bg_color=0d1117&title_color=38bdf8&icon_color=38bdf8&text_color=cbd5e1" />
  <img height="160" src="https://github-readme-stats.vercel.app/api/top-langs/?username=MrSmarty0&layout=compact&theme=tokyonight&hide_border=true&bg_color=0d1117&title_color=38bdf8&text_color=cbd5e1" />
</div>

<div align="center">
  <img src="https://streak-stats.demolab.com?user=MrSmarty0&theme=tokyonight&hide_border=true&background=0d1117&ring=38bdf8&fire=38bdf8&currStreakLabel=38bdf8&sideLabels=cbd5e1&dates=64748b" />
</div>

<div align="center">
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=MrSmarty0&bg_color=0d1117&color=94a3b8&line=38bdf8&point=e2e8f0&area=true&hide_border=true" width="100%" />
</div>
