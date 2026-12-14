<p align="center">
  <img src="resources/brasa-code.svg" width="120" alt="Brasa Code logo">
</p>

<h1 align="center">Brasa Code</h1>

<p align="center">
  <strong>The free, fast and private code editor.</strong><br>
  No accounts. No paid AI. No tracking. Just you and your code.
</p>

<p align="center">
  <a href="https://github.com/SifG22/brasa-code/releases/latest/download/BrasaCodeSetup.exe"><img alt="Download for Windows" src="https://img.shields.io/badge/download%20for-Windows-FF6B35?style=for-the-badge"></a>
</p>

<p align="center">
  <a href="https://github.com/SifG22/brasa-code/releases/latest"><img alt="Latest version" src="https://img.shields.io/github/v/release/SifG22/brasa-code?label=version&style=flat-square&color=FF6B35"></a>
  <img alt="Windows x64 and ARM64" src="https://img.shields.io/badge/Windows-x64%20%7C%20ARM64-1A1614?style=flat-square">
  <img alt="Price: free" src="https://img.shields.io/badge/price-free-4ADE80?style=flat-square">
  <img alt="Telemetry: off" src="https://img.shields.io/badge/telemetry-off-4ADE80?style=flat-square">
  <a href="https://open-vsx.org"><img alt="Extensions: Open VSX" src="https://img.shields.io/badge/extensions-Open%20VSX-C160EF?style=flat-square"></a>
</p>

<p align="center">
  <b>English</b> · <a href="README.es.md">Español</a>
</p>

<p align="center">
  <img src="docs/screenshots/en/editor-dark.png" alt="Brasa Code editor with the Brasa Dark theme" width="900">
</p>

<p align="center">
  <a href="#download">Download</a> ·
  <a href="#why-brasa-code">Why Brasa Code</a> ·
  <a href="#how-it-compares">Comparison</a> ·
  <a href="#features">Features</a> ·
  <a href="#keyboard-shortcuts">Shortcuts</a> ·
  <a href="#faq">FAQ</a>
</p>

---

## Download

1. Download **[BrasaCodeSetup.exe](https://github.com/SifG22/brasa-code/releases/latest/download/BrasaCodeSetup.exe)** (2 MB).
2. Run it. It finds the latest version, picks the right one for your PC (x64 or ARM64), checks that the download is intact and installs it. No admin rights needed.
3. Start coding.

**It updates itself:** Brasa Code tells you when there is a new version and installs it, keeping your settings and extensions. After an update, a window tells you what is new, once. You can also check for updates in **Help > About**, or run `BrasaCodeSetup.exe` again, which always installs the newest version.

<details>
<summary>Prefer the full installer of a specific version?</summary>

Every version is on the [Releases](https://github.com/SifG22/brasa-code/releases) page:

- `BrasaCodeSetup-x64-<version>.exe` for most PCs (Intel and AMD).
- `BrasaCodeSetup-arm64-<version>.exe` for ARM PCs (for example Snapdragon). You can check yours in **Settings > System > About > System type**.

To verify a download, compare the output of this PowerShell command with `SHA256SUMS.txt`:

```powershell
Get-FileHash .\BrasaCodeSetup-x64-0.15.3.exe -Algorithm SHA256
```
</details>

**Requirements:** Windows 10 or 11, 64-bit (x64 or ARM64).

## Why Brasa Code?

| | |
|---|---|
| 🔥 **Free forever** | Every feature is free. There is no plan, no trial and no "Upgrade to Pro" button. |
| 🔒 **Private by default** | Telemetry, experiments, crash reports and surveys are off. Nothing is sent anywhere unless you ask for it. |
| 🙅 **No account needed** | No sign-in prompts and no account menu. GitHub sign-in is only used when *you* push or clone with Git. |
| ▶️ **Run your code in one click** | C, C++, Python, JavaScript, Java, Go, Rust, C# and more. If a compiler is missing, Brasa offers to install it for free. |
| 🤖 **AI if you want it, and your own** | Brasa Code does not sell AI. It opens the assistant you already use (Claude Code, Codex, Gemini CLI, OpenCode, Qwen Code or Aider) next to your code, and adds completions from a model that runs on your PC, free and offline. |
| 🩺 **Errors explained** | The Errors panel tells you, in plain words, what each error means and how to fix it. No AI, no account. |
| ⚡ **Saves you hours** | Auto save, fix & format on save, organized imports, paired tag renaming and spell checking, ready out of the box. |
| 🏠 **Feels at home** | Import your settings, shortcuts, snippets and extensions from VS Code or Cursor in one click. |
| 🎨 **Make it yours** | 15 themes, your own background image, pill or connected tabs, pixel icons and Brasita, the mascot that lives in the window. Everything can be changed or switched off. |
| 🪶 **Light when it matters** | Light Mode uses less CPU and memory, ideal for laptops on battery and older computers. |
| 🧩 **Huge extension library** | Thousands of free extensions from [Open VSX](https://open-vsx.org). |
| 🌍 **8 languages** | The whole interface in English, Español, Français, Deutsch, Português (Brasil), 简体中文, 日本語 and Русский. |

## How it compares

|  | **Brasa Code** | VS Code | Cursor | Devin Desktop<br><sub>(formerly Windsurf)</sub> |
|---|:---:|:---:|:---:|:---:|
| Price | **Free, everything** | Free editor; Copilot has a limited free plan and paid plans | Limited free plan; Pro from $20/month | Limited free plan; Pro from $20/month |
| Works without an account | ✅ | ✅ (Copilot needs a GitHub account) | Editor yes, AI needs an account | Editor yes, AI needs an account |
| Telemetry off out of the box | ✅ | ❌ | Optional privacy mode | Configurable |
| Run code in one click, compiler installed for you | ✅ | With extensions | With extensions | With extensions |
| Errors explained in plain words, without AI | ✅ | ❌ | ❌ | ❌ |
| One-click import from VS Code **and** Cursor | ✅ | ❌ | From VS Code | From VS Code and Cursor |
| AI assistant | The one you already use, next to your code; free local completions | ✅ Copilot | ✅ Its own | ✅ Its own |
| Extension library | Open VSX | Visual Studio Marketplace | Open VSX | Open VSX |

Brasa Code is for people who want a fast, clean and private editor without subscriptions, and who would rather use the AI they already have than pay for another one. If you prefer an AI of the editor's own included in a subscription, Cursor or Devin Desktop are built around that.

<sub>Prices and plans as of October 2026. Check each product's website for the latest details.</sub>

## Features

### A first run that adapts to you

The first time you open Brasa Code, a short setup asks what you want to do, your language, your style, the editor you come from and what you are going to build. It then installs the right free tools for you: clangd for C/C++, the Astro language tools, Ruff for Python, and more.

<p align="center">
  <img src="docs/screenshots/en/onboarding.png" alt="Brasa Code welcome setup" width="900">
</p>

### Run your code

Press the ▶ button at the top right, or <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>N</kbd>. Brasa compiles when needed and runs the program in the terminal, where you can type input into it. When it ends you see the exit code and how long it took.

- **Languages:** C, C++, Python, JavaScript, TypeScript, Java, Go, Rust, C#, PHP, Ruby, Lua, Perl, R, Dart, PowerShell, Batch and Shell.
- **Multi-file programs:** in C and C++ the files in the same folder are compiled together, and only what changed is compiled again.
- **Missing compiler?** Brasa notices, installs it for free and runs your file as soon as it is done, without pressing again. It also works on PCs without winget.
- **Your project runs the same everywhere:** right-click a file → "Set as Main File to Run". From then on ▶ runs it even with another file open, with your arguments and your input file. It is saved in `.bscode/run.json`, inside the project.
- **Live web pages:** press ▶ on an HTML file and the page opens next to the code and reloads on every change. If you start a server such as `npm run dev` in a terminal, Brasa offers to open it alongside.
- **Your choice of window:** run in the built-in terminal or in a console window of its own (Brasa Settings).

### The Errors panel

Every problem in your project, grouped by file, with filters, a plain-words explanation of what is wrong and how to fix it, and buttons for the quick fix, going to the line or searching the error online. It can open by itself when you run code that has errors.

### AI, the one you choose

Brasa Code has no AI of its own and sells none: it uses the assistant you install, and none of it is required.

- **Your assistant, next to your code:** <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd> opens Claude Code, Codex, Gemini CLI, OpenCode, Qwen Code or Aider beside your file. If you have none, Brasa helps you install one.
- **AI actions:** <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>K</kbd> and you choose: explain it, look for bugs, add comments, write tests, improve it or add something. No need to know what to ask.
- **Teach me or do it for me:** you decide whether the assistant explains and you write the code, or it writes the code for you.
- **Checkpoints:** Brasa saves the project before every request to the assistant. <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>Z</kbd> shows what changed and takes you back in one click, without knowing Git.
- **Did your program fail?** One click sends the error to your assistant so it explains it.
- **A new project from an idea:** describe what you want and your assistant builds it in a new folder. Or start from a small web, Python, JavaScript or C++ project.
- **Local AI completions:** gray suggestions as you type, from a model that runs on your PC with Ollama. Free, private and offline.

### Brasita and a window with character

Brasita, the little flame of Brasa Code, lives in the title bar and in the empty editor: it blinks, cheers when your program works, worries when it fails and takes a nap when you are away. Below it, your streak of days coding in a row, counted only on your computer. It never covers anything and can be switched off.

The editor and the panel are cards with room to breathe, tabs are pills and the icons are drawn as pixel art. In **Brasa Settings → Appearance** you choose a compact or airy layout, pill or connected tabs, where the side bar icons go, and pixel or classic icons.

With no folder open, the window offers to open a folder, clone a repository, open a file or start a new project, with your recent projects one click away.

### Brasa Settings

Everything that matters in one place, with no account section and nothing to buy. Open it with <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>J</kbd> or the flame in the status bar.

<p align="center">
  <img src="docs/screenshots/en/settings.png" alt="Brasa Settings" width="900">
</p>

### Looks great, day and night

Fifteen Brasa themes (Dark, Light, Ash, Midnight, Coal, Forest, Plum, Sand, Mist, Ocean, Aurora, Neon, Glacier, Sakura and Matcha) with their own syntax colors, plus Material file icons. Dialogs and notifications follow your theme too.

- **Your own background image:** add your images in Brasa Settings → Appearance → Window Background and choose which one shows through the window. Brasa keeps a copy of each, so you can have several, switch between them and set how much it shows.
- **Logos, old and new:** choose which version of each logo you see next to your files (Docker, Android, Angular, CSS, Go, Kotlin, PHP and more).

<table>
  <tr>
    <td><img src="docs/screenshots/en/editor-dark.png" alt="Brasa Dark"></td>
    <td><img src="docs/screenshots/en/editor-light.png" alt="Brasa Light"></td>
  </tr>
  <tr>
    <td align="center">Brasa Dark</td>
    <td align="center">Brasa Light</td>
  </tr>
</table>

### Built-in time savers

| Feature | What it does |
|---|---|
| Auto save | Files are saved as you type. |
| Fix & format on save | Runs your formatter, applies safe lint fixes and organizes imports. |
| Rename paired tags | Editing `<div>` also updates `</div>`. |
| Update imports on move | Moving or renaming a file updates every import. |
| Spell checker | Catches typos in code, comments and Markdown, in English and in your language. |
| Sticky scroll | The current function and class stay visible while you scroll. |
| Smart language support | Open an `.astro`, `.vue`, `.svelte`, `.mdx`, `.toml` or `.prisma` file and Brasa offers the right free extension in one click. |

Every one of them can be switched on or off in **Brasa Settings**.

### Fast on modest computers too

- **Light Mode:** uses less CPU and memory. It removes animations, the minimap and background work, and keeps only the latest editors open.
- **Three completion modes:** Learn (you type every character and suggestions only show when you ask), Balanced and Fast.
- **What is using resources:** the memory and CPU of each Brasa Code process, one click away in Brasa Settings.

## Keyboard shortcuts

| Shortcut | Action |
|---|---|
| <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>N</kbd> | Run the current file |
| <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>J</kbd> | Brasa Settings |
| <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd> | Open your AI assistant |
| <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>K</kbd> | AI actions |
| <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>Z</kbd> | Checkpoints: see changes and go back |
| <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>Shift</kbd>+<kbd>N</kbd> | New project |
| <kbd>Ctrl</kbd>+<kbd>P</kbd> | Go to a file |
| <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>P</kbd> | Command palette |
| <kbd>Ctrl</kbd>+<kbd>`</kbd> | Terminal |
| <kbd>Ctrl</kbd>+<kbd>B</kbd> | Show or hide the side bar |
| <kbd>F12</kbd> | Go to definition |
| <kbd>F2</kbd> | Rename everywhere |
| <kbd>Alt</kbd>+<kbd>Click</kbd> | Add a cursor |

Coming from another editor? Pick its keyboard layout (Sublime Text, IntelliJ, Vim, Eclipse or Notepad++) in the first-run setup.

## FAQ

<details>
<summary><b>Windows says "Windows protected your PC". Is it safe?</b></summary>

The installer is not code-signed yet, so SmartScreen shows that warning for new downloads. Click **More info** and then **Run anyway**. The installer only downloads from this repository's releases and checks the SHA256 of every file before installing it.
</details>

<details>
<summary><b>Is it really free? What is the catch?</b></summary>

There is none. Every feature is free, with no account and no ads.
</details>

<details>
<summary><b>Does Brasa Code send any data?</b></summary>

Telemetry, crash reports, experiments and surveys are off. Brasa Code only goes online to look for updates and when you ask for something: installing an extension from Open VSX, downloading a compiler, or using Git with your own remote. If you use an AI assistant, it is that assistant that talks to its service; local completions never leave your computer.
</details>

<details>
<summary><b>Can I use AI with it?</b></summary>

Yes, if you want to. Brasa Code has no AI of its own and sells none: it opens the assistant you already use (Claude Code, Codex, Gemini CLI, OpenCode, Qwen Code or Aider) next to your code, and offers completions from a free local model. You can also install any AI extension from Open VSX. If you do not want AI, you will not see any of it.
</details>

<details>
<summary><b>Do my VS Code extensions work?</b></summary>

Most of them do. Brasa Code uses [Open VSX](https://open-vsx.org), where you will find the popular extensions for every language. The first-run setup can import the ones you already use in VS Code or Cursor.
</details>

<details>
<summary><b>How do I uninstall it?</b></summary>

From **Settings > Apps > Installed apps** in Windows, like any other app.
</details>

## Feedback

Found a bug or have an idea? [Open an issue](https://github.com/SifG22/brasa-code/issues/new) or write to [support@sifg.net](mailto:support@sifg.net). What changed in each version is on the [Releases](https://github.com/SifG22/brasa-code/releases) page.

## About

Brasa Code is made by [SifG22](https://github.com/SifG22). It is free to use; its source code is not public.

Brasa Code includes open source components. Their licenses and notices are included with the app.

Brasa Code is an independent project and is not affiliated with or endorsed by Microsoft, Anysphere or Cognition. "Visual Studio Code" and "VS Code" are trademarks of Microsoft. "Cursor" is a trademark of Anysphere. "Devin" and "Windsurf" are trademarks of Cognition.

<p align="center">Made with 🔥 by <a href="https://github.com/SifG22">SifG22</a> · <a href="https://sifg.net">sifg.net</a></p>
