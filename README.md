<p align="center">
  <img src="assets/profile-hero.svg" alt="Zeidex — Offline-first systems software, local AI &amp; bilingual tools" width="100%" />
</p>

<p align="center">
  <a href="#featured-projects"><strong>Featured Projects</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="#architecture"><strong>Architecture</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="#technology-stack"><strong>Stack</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="#more-projects"><strong>More Work</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="#connect"><strong>Connect</strong></a>
</p>

---

### About

I build **offline-first, privacy-respecting software** under the **ZeidexSoft** banner — desktop apps, mobile companions, compilers, diagnostics toolkits, and domain-specific suites that run on the user's own hardware with zero telemetry.

My work centers on three recurring commitments:

- **Local by default** — core processing, OCR, speech, and LLM inference happen on-device with explicit network boundaries when optional cloud providers are configured.
- **Honest engineering** — pre-1.0 prototypes are labeled pre-1.0, unverified platforms are noted plainly, and SHA-256 checksums are treated as integrity checks rather than publisher signatures.
- **First-class Arabic & English (RTL/LTR)** — proper BiDi text handling, Arabic shaping, and bilingual interfaces are designed in from the start rather than bolted on afterward.

<p align="center">
  <img src="assets/stats-snapshot.svg" alt="Verified snapshot: 20 public repositories (17 original, 3 forks), primary language Rust, 7+ released apps, GitHub since 2019, 0 external widgets" width="100%" />
</p>

<sub>Snapshot verified directly from the GitHub API on 2026-12-29. All visuals on this profile are repository-hosted SVGs — no external badge or stats trackers.</sub>

---

<a id="featured-projects"></a>
### Featured Projects

Six original repositories selected for technical substance, architectural originality, and verifiable implementation evidence.

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/zeiad6/zeidexfileconventer">
        <img src="assets/project-zeidex-convert.svg" alt="Zeidex Convert — Offline file converter and media processor" width="100%" />
      </a>
      <br />
      <sub>
        <a href="https://github.com/zeiad6/zeidexfileconventer">Desktop &amp; CLI</a> &middot;
        <a href="https://github.com/zeiad6/zeidex-convert-android">Android (v1.3.0)</a> &middot;
        <a href="https://github.com/zeiad6/zeidexfileconventer/releases/latest">Release v0.3.5</a> &middot;
        <a href="https://zeidexsoft.com">Website</a>
      </sub>
      <p>Cross-platform converter bundling FFmpeg, libvips, qpdf, Pandoc, Ghostscript, and Tesseract in a Rust + Tauri 2 shell with a React 19 UI, a radial drop wheel, and a Kotlin/Jetpack Compose Android companion connected via <strong>LocalDrop</strong> over LAN.</p>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/zeiad6/zeidex-search">
        <img src="assets/project-zeidex-search.svg" alt="Zeidex Search — Offline file search, OCR and document AI" width="100%" />
      </a>
      <br />
      <sub>
        <a href="https://github.com/zeiad6/zeidex-search">Repository</a> &middot;
        <a href="https://github.com/zeiad6/zeidex-search/releases/latest">Release v0.6.3</a> &middot;
        <a href="https://zeidexsoft.com">Website</a>
      </sub>
      <p>A native desktop launcher and offline document AI in one binary. Uses SQLite indexing and local ONNX Runtime / PaddleOCR to turn scanned PDFs and images into editable Word and Excel files with full Arabic RTL/BiDi layout.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/zeiad6/vantyx">
        <img src="assets/project-vantyx.svg" alt="Vantyx — Gradual-typing programming language" width="100%" />
      </a>
      <br />
      <sub>
        <a href="https://github.com/zeiad6/vantyx">Repository</a> &middot;
        <span>Pre-1.0 functional prototype</span> &middot;
        <span>MIT</span>
      </sub>
      <p>A programming language with Python-like indentation, optional static typing, a tree-walking interpreter oracle, a GNU C11 backend for the statically typed subset, and a zero-dependency AI host — built with <strong>0 third-party Rust crates</strong>.</p>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/zeiad6/DeviceLab">
        <img src="assets/project-devicelab.svg" alt="DeviceLab — Hardware inspection and diagnostics toolkit" width="100%" />
      </a>
      <br />
      <sub>
        <a href="https://github.com/zeiad6/DeviceLab">Repository</a> &middot;
        <span>v0.3.0 (Linux supported)</span> &middot;
        <span>Apache-2.0</span>
      </sub>
      <p>Deterministic hardware inspection toolkit built on one rule: <em>not finding a problem is not proof a component is healthy.</em> Produces SHA-256 hash-linked evidence chains, 16 Fluent locales, a deterministic simulator, and JSON/HTML/CSV/PDF/XLSX reports.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/zeiad6/subtitleedit-rust">
        <img src="assets/project-subtitleedit-rust.svg" alt="Subtitle Edit Rust Edition" width="100%" />
      </a>
      <br />
      <sub>
        <a href="https://github.com/zeiad6/subtitleedit-rust">Rust Edition</a> &middot;
        <a href="https://github.com/zeiad6/subtitleedit">C# / Avalonia Tree</a> &middot;
        <span>Pre-1.0 preview</span>
      </sub>
      <p>A from-scratch Rust reengineering of Subtitle Edit covering <strong>418 subtitle formats</strong> (394 text, 24 binary), round-trip writer tests, timing/text validation checks, a bilingual AR/EN desktop shell, and hooks for local speech/OCR/LLM tools.</p>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/zeiad6/yusr">
        <img src="assets/project-yusr.svg" alt="Yusr — Offline fund accounting suite for charities and Awqaf" width="100%" />
      </a>
      <br />
      <sub>
        <a href="https://github.com/zeiad6/yusr">Repository</a> &middot;
        <a href="https://github.com/zeiad6/yusr/releases/latest">Release v0.2.1</a> &middot;
        <span>PolyForm Noncommercial</span>
      </sub>
      <p>Autonomous offline fund accounting and back-office suite for charities, Zakat committees, and Awqaf. Self-contained Windows MSI bundling PostgreSQL 18, an embedded <code>llama-server</code> advisor, and a tamper-evident SHA-256 audit trail.</p>
    </td>
  </tr>
</table>

---

<a id="architecture"></a>
### Engineering Architecture

Across desktop utilities, mobile companions, compilers, and enterprise tools, the repositories share a consistent four-stage design pattern:

<p align="center">
  <img src="assets/engineering-diagram.svg" alt="Four-stage engineering pattern: 01 Native Core, 02 Local AI &amp; Engines, 03 Integrity &amp; Audits, 04 Bilingual Delivery" width="100%" />
</p>

---

<a id="technology-stack"></a>
### Technology Stack

Verified directly from repository language breakdowns and build manifests.

| Domain | Technologies |
| :--- | :--- |
| **Systems &amp; Core** | Rust (incl. Rust 2024 edition), C / C11, C# (.NET 10 / Avalonia 12) |
| **Desktop &amp; Mobile** | Tauri v2, Electron, Kotlin, Jetpack Compose (Material 3), Slint |
| **Web &amp; UI** | TypeScript, JavaScript, React 18 / 19, Vite, Next.js 16, HTML, CSS, Tailwind |
| **Data &amp; Storage** | PostgreSQL 18 (embedded), PL/pgSQL, SQLite / libsql, IndexedDB |
| **Local AI &amp; Media** | ONNX Runtime, PaddleOCR, whisper.cpp, llama.cpp, MediaPipe, LiteRT-LM, WebLLM / WebGPU, FFmpeg, libvips, Tesseract, Pandoc, qpdf |
| **Tooling &amp; Delivery** | Python, Shell, PowerShell, Fluent (i18n), NSIS, AppImage, Docker, RouterOS Script, Jupyter |

---

<a id="more-projects"></a>
### Additional Public Repositories

Selected original repositories beyond the featured six:

| Repository | Primary Focus | Stack | Status / Links |
| :--- | :--- | :--- | :--- |
| [**zeidex-lexi-local**](https://github.com/zeiad6/zeidex-lexi-local) | Private in-browser summarizer, quiz maker &amp; document Q&amp;A with WebGPU models and optional cloud providers | TypeScript, WebGPU, Kotlin | PolyForm NC &middot; [Website](https://zeidexsoft.com) |
| [**PromptForge**](https://github.com/zeiad6/PromptForge) | On-device Android LLM assistant &amp; prompt-engineering studio with dual MediaPipe + LiteRT-LM engines | Kotlin, Jetpack Compose | [Release v2.2.1](https://github.com/zeiad6/PromptForge/releases/latest) &middot; Personal-use |
| [**Edms-archive**](https://github.com/zeiad6/Edms-archive) | Bilingual (AR/EN) electronic document archiving system for web &amp; desktop with scanner access | TypeScript, Next.js 16, Electron, SQLite | [Release v1.1.0](https://github.com/zeiad6/Edms-archive/releases/latest) &middot; Apache-2.0 |
| [**Edms-archive-Android**](https://github.com/zeiad6/Edms-archive-Android) | Native Android client for EDMS Archive with local mode &amp; certificate-pinned remote desktop | Kotlin | [Release v1.0.4](https://github.com/zeiad6/Edms-archive-Android/releases/latest) |
| [**login-wifi-page**](https://github.com/zeiad6/login-wifi-page) | El Basha Net — 13 Arabic RTL MikroTik RouterOS v7 hotspot themes, CHAP/QR login &amp; Voucher Studio | HTML, JS, RouterOS Script | [Live Demo](https://zeiad6.github.io/login-wifi-page/) |
| [**craft-of-selfteaching**](https://github.com/zeiad6/craft-of-selfteaching) | Bilingual (AR/EN) modernized edition of *The Craft of Self-Teaching* with Python 3.12+ notebooks | Python, Jupyter Notebook | MIT |

<sub>Other public repositories include <a href="https://github.com/zeiad6/subtitleedit">subtitleedit</a> (C# / Avalonia Arabic &amp; offline derivative), <a href="https://github.com/zeiad6/zidex">zidex</a>, <a href="https://github.com/zeiad6/Skills">Skills</a>, and <a href="https://github.com/zeiad6/advanced-social-media-platform">advanced-social-media-platform</a>. Forks tracked for reference: <a href="https://github.com/zeiad6/rusty-teams">rusty-teams</a>, <a href="https://github.com/zeiad6/tailremote">tailremote</a>, and <a href="https://github.com/zeiad6/misterdownloadmanager">misterdownloadmanager</a>.</sub>

---

<a id="connect"></a>
### Connect &amp; Explore

<p align="center">
  <img src="assets/profile-logo.svg" alt="Zeidex emblem" width="52" height="52" />
</p>

<p align="center">
  <strong>Zeidex</strong> &middot; ZeidexSoft &middot; KSA<br />
  <sub>
    <a href="https://zeidexlink.zeidexsoft.com/zeidex">ZeidexLink</a>
    &nbsp;&middot;&nbsp;
    <a href="https://zeidexsoft.com">zeidexsoft.com</a>
    &nbsp;&middot;&nbsp;
    <a href="https://github.com/zeiad6?tab=repositories">All Repositories</a>
    &nbsp;&middot;&nbsp;
    <a href="https://zeiad6.github.io/login-wifi-page/">Live Demo (El Basha Net)</a>
  </sub>
</p>
