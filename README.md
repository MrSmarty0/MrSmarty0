<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&height=200&color=0:090d16,50:0f172a,100:1e293b&text=MrSmarty0&fontColor=e2e8f0&fontSize=52&fontAlignY=38&desc=Game%20Reverse%20Engineering%20%20%E2%80%A2%20%20C%2B%2B%20%26%20Learning%20Rust%20%20%E2%80%A2%20%20Internals%20Explorer&descAlignY=62&descSize=15" width="100%" />

<img src="https://readme-typing-svg.herokuapp.com?font=JetBrains+Mono&weight=600&size=18&pause=1400&color=38BDF8&center=true&vCenter=true&width=720&height=38&lines=Reverse+Engineering+Games+%26+Emulator+Internals;Building+Memory+Tooling+in+C%2B%2B+(20-40%25);Learning+Rust+from+Scratch+by+Porting+Real+Tools;Always+Curious+%E2%80%A2+Always+Building+Something+New" alt="Typing SVG" />

<p>
  <a href="#about-me"><img src="https://img.shields.io/badge/About-0d1117?style=flat-square&logo=github&logoColor=38bdf8" /></a>
  <a href="#selected-projects"><img src="https://img.shields.io/badge/Projects-0d1117?style=flat-square&logo=rust&logoColor=dea584" /></a>
  <a href="#skills--tooling"><img src="https://img.shields.io/badge/Skills%20%26%20Stack-0d1117?style=flat-square&logo=cplusplus&logoColor=38bdf8" /></a>
  <a href="#github-analytics"><img src="https://img.shields.io/badge/Analytics-0d1117?style=flat-square&logo=googleanalytics&logoColor=38bdf8" /></a>
  <img src="https://komarev.com/ghpvc/?username=MrSmarty0&label=Views&color=0f172a&style=flat-square&abbreviated=true" />
</p>

</div>

---

### About Me

I'm a self-driven **game reverse engineering enthusiast** who loves taking apart binaries, understanding how Android emulators and game engines manage memory, and turning what I learn into working native utilities.

- **Main Comfort Zone:** `C++` (`~20–40%`) — Win32 memory tooling, input/aim utilities, and `ImGui` overlays
- **Currently Learning:** `Rust` — brand new to Rust, learning fast by porting real `C++` memory bridges & `egui`/`Direct2D` overlays
- **Other Basics:** `C#` & `JavaScript` — basic familiarity for lightweight companion tools and web utilities
- **Core Passion:** Reverse engineering games, inspecting `IL2CPP` / `PE` / `ELF` structures, and learning something new every day

---

### Selected Projects

<table>
<tr>
<td width="50%" valign="top">

#### 🦀 [External-RPM-WPM-for-Bluestacks-5-Android-Emulator-Rust](https://github.com/MrSmarty0/External-RPM-WPM-for-Bluestacks-5-Android-Emulator-Rust)
[![Release](https://img.shields.io/github/v/release/MrSmarty0/External-RPM-WPM-for-Bluestacks-5-Android-Emulator-Rust?style=flat-square&color=38bdf8)](https://github.com/MrSmarty0/External-RPM-WPM-for-Bluestacks-5-Android-Emulator-Rust/releases/latest)
![Rust](https://img.shields.io/badge/Rust-Learning-dea584?style=flat-square&logo=rust&logoColor=white)

- **Goal:** Read/write Android guest memory inside **BlueStacks 5 (`HD-Player.exe`)** purely from Rust without C++ runtime dependencies.
- **How it works:** Resolves guest `task_struct`/`mm_struct` → `CR3` and performs cached `GVA → GPA → HVA` page-table translation via Win32 APIs.
- **Output:** Reusable Rust crate + `basic_rpm_wpm.exe` release package.

</td>
<td width="50%" valign="top">

#### 🎯 [WinRar-AimOptimizer](https://github.com/MrSmarty0/WinRar-AimOptimizer)
![C++](https://img.shields.io/badge/C%2B%2B-Win32-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![Emulator](https://img.shields.io/badge/Target-MuMu%20%2F%20HD--Player-0f172a?style=flat-square)

- **Goal:** Minimize unwanted vertical mouse drift during ADS in Android emulators (`MuMu` & `HD-Player`).
- **How it works:** Lightweight native `C++` Win32 utility tuned for low overhead and clean execution.
- **Output:** Standalone Windows desktop utility.

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### ⚙️ [BypassAPI](https://github.com/MrSmarty0/BypassAPI)
![Backend](https://img.shields.io/badge/Scope-API%20%26%20Backend-0f172a?style=flat-square)

- **Goal:** Experimental service endpoints and backend helper utilities for tooling integration.

</td>
<td width="50%" valign="top">

#### 🧩 [UIDManager](https://github.com/MrSmarty0/UIDManager)
![Tooling](https://img.shields.io/badge/Scope-UID%20Management-0f172a?style=flat-square)

- **Goal:** Lightweight UID lookup, organization, and management utility.

</td>
</tr>
</table>

---

### Skills & Tooling

<table>
<tr>
<th align="left" width="33%">Languages</th>
<th align="left" width="34%">Reversing & Internals</th>
<th align="left" width="33%">Graphics & Environment</th>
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
- `Frida` (`Il2Cpp` runtime hooks)
- `PE` / `ELF` / `IL2CPP` structures
- `GVA → GPA → HVA` emulator memory

</td>
<td valign="top">

- `Win32 API` · `Direct3D 11` · `Direct2D`
- `Dear ImGui` · `egui`
- `Visual Studio` · `VS Code` · `Cargo`
- `Git` · `GitHub`

</td>
</tr>
</table>

---

### Learning Roadmap

- [x] Build & release a standalone `Rust` external `RPM/WPM` bridge for BlueStacks 5
- [ ] Deepen `Rust` ownership, concurrency, and safe FFI patterns for Win32 tooling
- [ ] Practice `ARM64` / `IL2CPP` static slicing and `Direct2D` hardware-paced rendering

---

### GitHub Analytics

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
