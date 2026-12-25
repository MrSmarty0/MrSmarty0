<div align="center">

<img src="https://capsule-render.vercel.app/api?type=rect&height=160&color=0:090d16,50:0f172a,100:090d16&text=MrSmarty0&fontColor=e2e8f0&fontSize=46&fontAlignY=42&desc=Systems%20Engineer%20%20%E2%80%A2%20%20Rust%20%26%20C%2B%2B20%20%20%E2%80%A2%20%20Windows%20Internals%20%26%20Graphics&descAlignY=68&descSize=15" width="100%" />

<p>
  <a href="https://www.rust-lang.org/"><img src="https://img.shields.io/badge/Rust-1.75%2B-0d1117?style=flat-square&logo=rust&logoColor=dea584" /></a>
  <a href="https://isocpp.org/"><img src="https://img.shields.io/badge/C%2B%2B-20-0d1117?style=flat-square&logo=cplusplus&logoColor=38bdf8" /></a>
  <a href="https://learn.microsoft.com/en-us/windows/win32/"><img src="https://img.shields.io/badge/Win32-x64-0d1117?style=flat-square&logo=windows&logoColor=38bdf8" /></a>
  <a href="https://learn.microsoft.com/en-us/windows/win32/direct3d11/atoc-dx-graphics-direct3d-11"><img src="https://img.shields.io/badge/Graphics-D3D11%20%7C%20Direct2D-0d1117?style=flat-square" /></a>
  <img src="https://komarev.com/ghpvc/?username=MrSmarty0&label=Profile%20Views&color=0f172a&style=flat-square&abbreviated=true" />
</p>

</div>

---

### Engineering Overview

Building low-overhead native tooling in **Rust** and **C++20** for Windows internals, emulator guest-memory translation, and hardware-accelerated overlays.

<table>
<tr>
<td width="50%" valign="top">

#### Systems & Memory
- Usermode `Win32` / `NT` process & module enumeration
- `GVA → GPA → HVA` guest page-table translation for Android emulators (`HD-Player.exe`)
- High-speed multi-threaded AoB scanning & RAII handle/patch lifecycle management

</td>
<td width="50%" valign="top">

#### Graphics & Tooling
- Transparent hardware-vsynced `D3D11` / `DXGI` / `Direct2D` / `DirectWrite` overlays
- Event-driven desktop UIs in `egui` and `Dear ImGui` with zero-idle overhead
- Static/dynamic binary analysis (`IDA Pro`, `x64dbg`, `Frida`) & IL2CPP inspection

</td>
</tr>
</table>

---

### Featured Projects

<table>
<tr>
<td width="50%" valign="top">

#### [External-RPM-WPM-for-Bluestacks-5-Android-Emulator-Rust](https://github.com/MrSmarty0/External-RPM-WPM-for-Bluestacks-5-Android-Emulator-Rust)
`Rust` · `Win32` · `MIT`

Pure Rust external `RPM/WPM` bridge for **BlueStacks 5** resolving guest `task_struct`/`mm_struct` → `CR3` and translating `GVA → GPA → HVA` with zero C++ dependencies.

[Latest Release (`v0.1.0`)](https://github.com/MrSmarty0/External-RPM-WPM-for-Bluestacks-5-Android-Emulator-Rust/releases/latest) · [API Reference](https://github.com/MrSmarty0/External-RPM-WPM-for-Bluestacks-5-Android-Emulator-Rust#api-reference)

</td>
<td width="50%" valign="top">

#### [WinRar-AimOptimizer](https://github.com/MrSmarty0/WinRar-AimOptimizer)
`C++` · `Win32` · `Emulator`

Lightweight C++ utility designed to minimize vertical mouse drift during ADS in Android emulators (`MuMu` and `HD-Player`).

[View Repository](https://github.com/MrSmarty0/WinRar-AimOptimizer)

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### [BypassAPI](https://github.com/MrSmarty0/BypassAPI)
`API` · `Backend`

Backend service API and endpoint integration utilities.

[View Repository](https://github.com/MrSmarty0/BypassAPI)

</td>
<td width="50%" valign="top">

#### [UIDManager](https://github.com/MrSmarty0/UIDManager)
`Tooling` · `Automation`

UID management, validation, and lookup tooling.

[View Repository](https://github.com/MrSmarty0/UIDManager)

</td>
</tr>
</table>

---

### Core Stack

```text
Languages   : Rust, C++20, C#, Python, JavaScript / TypeScript
Windows/GFX : Win32 API, Direct3D 11, DXGI, Direct2D, DirectWrite, egui, Dear ImGui
Analysis    : IDA Pro, x64dbg, Frida, IL2CPP / ELF / PE Internals
Tooling     : Cargo, CMake, MSVC, Git, GitHub Actions, Node.js
```

---

### Activity & Metrics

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
