[한국어](README.ko.md) | **English** — **Jamotong v0.76.10** — [Pages](https://rubidus-api.github.io/jamotong_ime/) — [MSI](https://github.com/rubidus-api/jamotong_ime/releases/download/v0.76.10/jamotong-0.76.10.msi) · [ZIP](https://github.com/rubidus-api/jamotong_ime/releases/download/v0.76.10/jamotong-0.76.10.zip) · [Cleanup tool](https://github.com/rubidus-api/jamotong_ime/releases/download/v0.76.10/jamotong-cleanup-0.76.10.exe) · [Manual(en)](https://github.com/rubidus-api/jamotong_ime/releases/download/v0.76.10/jamotong-manual-0.76.10-en.pdf) · [Manual(ko)](https://github.com/rubidus-api/jamotong_ime/releases/download/v0.76.10/jamotong-manual-0.76.10-ko.pdf)

# Jamotong (자모통)

> [!IMPORTANT]
> **Archived & Rebranded — Move to [RubraKey](https://github.com/rubidus-api/rubrakey)**
>
> Jamotong (developed up to v0.76.10) has been rebranded as **RubraKey** (Rubra series), and this repository is archived (read-only).
>
> | Destination | Link |
> |---|---|
> | **RubraKey Homepage (GitHub Pages)** | **[→ Open RubraKey Homepage (Pages)](https://rubidus-api.github.io/rubrakey/)** (`https://rubidus-api.github.io/rubrakey/`) |
> | **RubraKey GitHub Repository** | **[→ Open RubraKey on GitHub](https://github.com/rubidus-api/rubrakey)** · **[Latest Releases](https://github.com/rubidus-api/rubrakey/releases)** |
> | **Jamotong Complete Auto-Removal Tool (v0.76.10)** | **[⬇ Download jamotong-cleanup-0.76.10.exe (Homepage)](https://rubidus-api.github.io/jamotong_ime/downloads/jamotong-cleanup-0.76.10.exe)** · **[⬇ GitHub Releases Mirror](https://github.com/rubidus-api/jamotong_ime/releases/download/v0.76.10/jamotong-cleanup-0.76.10.exe)** |
>
> RubraKey uses an independent Windows registration and settings folder (`%APPDATA%\RubraKey`). Existing Jamotong users should uninstall Jamotong (via Installed apps or **[jamotong-cleanup-0.76.10.exe](https://rubidus-api.github.io/jamotong_ime/downloads/jamotong-cleanup-0.76.10.exe)**) and switch to **[RubraKey Homepage (Pages)](https://rubidus-api.github.io/rubrakey/)** or **[RubraKey GitHub](https://github.com/rubidus-api/rubrakey)**.

**A Korean (Hangul) input method for Windows 10 and 11 in pure C23 + WinAPI** — a TSF (Text
Services Framework) text service with no frameworks and no external libraries, for anyone who types
Korean on Windows and wants a small, offline IME whose keyboard layouts are plain text files.

## Why this IME

- No dependencies. C and the Win32 API only — no framework, no runtime, no external
  libraries. The product is two statically linked DLLs (64/32-bit) plus data files.
  Runs on Windows 10 and later.
- It picks the input path per host at runtime. Standard TSF documents get inline
  underlined composition; legacy (CUAS) documents get commit-only insertion with a
  floating preview. The decision key is the document-status flag the host itself
  declares, not the application name. Verified on device against Notepad, AkelPad,
  PuTTY, and KakaoTalk.
- A pass-through (direct input) mode. When enabled, no key is intercepted at all, so
  you can type Korean with the remote machine's IME across a remote-desktop session.
  Toggled from the tray menu or a shortcut.
- Layouts are data. Besides the built-in Dubeolsik and Sebeolsik, plain-text `.jmt`
  files define static remaps, Hangul automata layouts, and chorded keyboards; a single
  settings export carries them to another machine.
- Practical hanja data, fully offline: 9,525 unique characters (100% of standard
  personal-name hanja), ~2,200 compound words, 6,832 meaning-reading entries.
- Install, uninstall, and upgrade without signing out.
- MIT licensed, with the entire implementation documented in a public field manual
  (`winapi-c-ime-manual.md`).

## Download

> [!WARNING]
> **New installs & updates have moved to RubraKey:** visit **[RubraKey Homepage (Pages)](https://rubidus-api.github.io/rubrakey/)**, **[RubraKey GitHub](https://github.com/rubidus-api/rubrakey)**, or **[RubraKey Releases](https://github.com/rubidus-api/rubrakey/releases)**.
> Existing Jamotong users can remove every old version automatically first with **[⬇ jamotong-cleanup-0.76.10.exe (Homepage direct)](https://rubidus-api.github.io/jamotong_ime/downloads/jamotong-cleanup-0.76.10.exe)** (mirror: **[GitHub Releases](https://github.com/rubidus-api/jamotong_ime/releases/download/v0.76.10/jamotong-cleanup-0.76.10.exe)**). The Jamotong packages below are the final archived v0.76.10 release.

| | Archived v0.76.10 release & removal tool |
|---|---|
| **⬇ Complete automatic removal tool (recommended for existing Jamotong users)** | **[jamotong-cleanup-0.76.10.exe (Homepage)](https://rubidus-api.github.io/jamotong_ime/downloads/jamotong-cleanup-0.76.10.exe)** · **[GitHub Releases](https://github.com/rubidus-api/jamotong_ime/releases/download/v0.76.10/jamotong-cleanup-0.76.10.exe)** — removes **every version** of Jamotong from this PC: the installer, the old language packs, a registration without an installer (zip), the old IMM32 input method and what they left; your settings only if you tick the box. In a folder you unpacked the zip into it removes the `jamotong*` files, and common names such as README or LICENSE only if the folder is named `Jamotong` or `jamotong-<version>` and the program is in it (anything else, such as a source folder `jamotong_ime`, is left in place and logged). Run it, approve the administrator prompt, Remove all; if it asks for a restart, restart and run it again |
| Jamotong installer package (archived) | [jamotong-0.76.10.msi](https://github.com/rubidus-api/jamotong_ime/releases/download/v0.76.10/jamotong-0.76.10.msi) — double-click to install (English or Korean, you choose the folder). **One file**: tick Chinese Simplified, Chinese Traditional or Japanese on the features page to install them too (about 21 MB with all three); remove it from Installed apps |
| Jamotong zip (no installer) | [jamotong-0.76.10.zip](https://github.com/rubidus-api/jamotong_ime/releases/download/v0.76.10/jamotong-0.76.10.zip) — the same files, to place and register by hand (see [Installing and removing](https://rubidus-api.github.io/jamotong_ime/en/manual/manual-01-install.html)) |
| Input-list repair tool | [jamotong-ime-list-repair-0.18.0.zip](https://github.com/rubidus-api/jamotong_ime/releases/download/v0.18.0/jamotong-ime-list-repair-0.18.0.zip) — when Win+Space shows IMEs you never installed (README inside) |

All versions and release notes: [Releases](https://github.com/rubidus-api/jamotong_ime/releases)

Double-click the MSI: it asks for administrator rights once (an input method is registered machine-wide),
installs into `C:\Program Files\Jamotong` or a folder you choose, and never forces a restart. Then press
`Win+Space` and pick **Jamotong IME**. Silent install, the zip, upgrades, the install-folder rule and removal:
[Installing and removing](https://rubidus-api.github.io/jamotong_ime/en/manual/manual-01-install.html).
Without the installer (the zip): copy the files to an admin-only folder such as `C:\Program Files\Jamotong` and run
`jamotong.exe --register` there from an administrator prompt; `jamotong.exe --unregister` removes it again.

## Quick start

1. `Win+Space` → **Jamotong IME**. The first layout is English QWERTY; the **Hangul key** (also Right Alt
   or Shift+Space) switches to Korean Dubeolsik.
2. Type `gks` and you get `한`: the syllable being composed is underlined in the text, or shown in a small
   chip at the caret in apps that need it. Backspace removes one jamo at a time.
3. Press the **Hanja key** on a composed syllable (or on selected text) for hanja candidates.

| Function | Default binding(s) |
|---|---|
| Switch layout (Korean/English) | Hangul key, Right Alt, Shift+Space |
| Hanja / special characters | Hanja key |
| Unicode codepoint input | Ctrl+Alt+U |
| Open settings window | Ctrl+Alt+K |
| Pass-through (direct input) mode toggle | Ctrl+Alt+P (the tray icon's right-click menu toggles it too) |

Everyday use, remote desktop, the settings file and every option: [Everyday use](https://rubidus-api.github.io/jamotong_ime/en/manual/manual-02-everyday-use.html).

## Features

- **Two input paths, chosen per document**: standard TSF documents get underlined composition
  in the text; legacy (CUAS / IMM32-bridged) and short-lived documents, Chrome and Edge among them,
  get commit-only insertion with the syllable being composed in a floating chip at the caret (font
  face and size configurable). Clicking elsewhere commits the chip's syllable where it was typed.
- **Keyboard layouts**: built-in Dubeolsik (2-beolsik) and Sebeolsik (final), plus user
  layouts via `.jmt` files (static remap / hangul automata / chord keyboard with layers,
  tap-hold and mouse actions — see [Custom keyboard layouts](https://rubidus-api.github.io/jamotong_ime/en/manual/manual-03-layouts.html)).
- **Hanja conversion**: compose a syllable and press the Hanja key — or **select text
  first, then press Hanja** (works in legacy apps too). The candidate window shows the
  meaning+reading (hunum), or the reading alone when a character has no hunum entry (never a
  bare `U+XXXX`). Reading data: ~9,525 unique characters (Unicode Unihan plus
  the Supreme Court personal-name hanja set — 100% coverage of standard name hanja,
  educational-basic-hanja first ordering) + ~2,200 words + 1,784 hunum entries.
- **Special characters**: consonant + Hanja key (Mieum = symbols, Siot = Greek,
  Jieut = Roman numerals, etc. — the familiar Korean IME convention).
- **Unicode codepoint input**: `Ctrl+Alt+U` → type hex (live glyph preview and character
  name — hunum/reading for hanja, otherwise the Unicode block) → Enter.
- **Configurable shortcuts**: every trigger (layout switch, Hanja, Unicode input,
  settings, pass-through mode) accepts **multiple bindings** (up to 8 per function).
- **Pass-through (direct input) mode**: a toggle (`Ctrl+Alt+P`, or the tray icon's right-click menu) that makes
  Jamotong stop intercepting keys entirely — for remote-desktop clients and similar.
  While on, the tray icon shows a grey dash and even the layout-switch key passes through, so
  you type Korean with the remote machine's IME.
- **Manager app** (`jamotong.exe`): a normal desktop app (appears in the taskbar and Task
  Manager) that opens/edits/validates `.jmt` layout files, tests input without TSF, and
  opens the settings window. Not a tray/background process.
- Both 64-bit and 32-bit applications are supported (separate DLLs).
  Windows 11 input-indicator branding icon included.

## Background

It started with the right Shift key not working properly with the Korean input method in Chrome Remote Desktop. Instead
of working around it, the plan became an IME built the current way, on TSF; but the legacy IMM32 IMEs and their
compatibility layer, TSF, and apps of the newer UI system cross each other, and an IME that works correctly in every app
proved far harder than expected. The goal is still in progress. The longer story is on the
[user manual site](https://rubidus-api.github.io/jamotong_ime/en/).

## Status

- **Archived at v0.76.10**; active development continues at **[RubraKey](https://github.com/rubidus-api/rubrakey)**. Every Jamotong version is listed under [Releases](https://github.com/rubidus-api/jamotong_ime/releases)
  and in [CHANGELOG.md](CHANGELOG.md).
- Checked on Windows 11 (x64) in Notepad, Edge, AkelPad, Notepad++, PuTTY, the console, KakaoTalk, WinForms
  text boxes, Settings and the taskbar search. Chrome uses the same engine as Edge and was not run separately.
- Not checked: screen readers, the tray at 125/150 % scaling, Windows 10 hardware, and a code-signed build
  (the release files are **not code-signed yet**, so SmartScreen may warn on first run).

## Documentation

- **[User manual](https://rubidus-api.github.io/jamotong_ime/en/)** — install and remove, everyday use, settings, and writing your own `.jmt`
  layouts ([한국어](https://rubidus-api.github.io/jamotong_ime/ko/)). A PDF of each edition is attached to the release.
- **[`jmt-format.md`](jmt-format.md)** — the complete `.jmt` layout format reference ([한국어](jmt-format.ko.md)).
- **[`winapi-c-ime-manual.md`](winapi-c-ime-manual.md)** — building a Windows IME with nothing but WinAPI and
  C, starting from COM, with the trial-and-error record ([한국어](winapi-c-ime-manual.ko.md)).
- **`examples/minimal-tip/`** — a minimal working TSF IME (~200 lines) for people writing their first IME;
  the developer manual §0.5 walks through it.
- [CHANGELOG.md](CHANGELOG.md) — version history.

**Extensibility policy**: user keyboards are defined by the code-free `.jmt` data format — no native code
runs from a layout. The DLL-plugin interface in `src/jamotong_plugin.h` is **experimental and disabled**
(never auto-loaded): a TIP loads into every host process, so injecting third-party code there is unsafe.

## Build

Cross-compiled with MinGW-w64 (on Linux):

```sh
make            # dist/jamotong.dll (x64)
make win32      # dist/jamotong32.dll (x86)
make configapp  # dist/jamotong.exe (manager: .jmt editor / settings / input test)
make stage      # build everything + copy redist/ into dist/
                #  -> dist/ holds the files to install (see Install: --register)
```

`redist/` contains the redistributable data required at runtime: the hanja reading
table (`hanja.txt`), the meaning/reading table (`hanja_hunum.txt`), a copy of the
Unicode License, and the sample and shipped `.jmt` layouts.

## License

Code: [MIT License](LICENSE). Hanja reading data is derived from the Unicode Unihan
Database (Unicode License v3; notice bundled in the distribution), the Supreme Court
personal-name hanja public data (rutopio/Korean-Name-Hanja-Charset, MIT), and word
mappings from jemdiggity/hanja-wordlist (MIT; Korean↔hanja mappings only, no
definitions). The letters of the tray, language-bar and profile icons are a hand-drawn dot font of this project (MIT, `src/icon_font8.h`); the glyph file `src/icon_font.h` (no icon uses it since 0.76.1) is derived from the
[Spleen 5x8](https://github.com/fcambus/spleen) bitmap font
(Copyright (c) 2018-2026, Frederic Cambus; **BSD 2-Clause License**); the notice ships
in `src/icon_font.h` and in [COPYRIGHT.md](COPYRIGHT.md) (also shipped in the zip). No GPL/LGPL/CC BY-SA
material is used.
