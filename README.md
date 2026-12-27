# MCode

A minimalist, geeky app for your own coding agents, for Windows and macOS: Claude Code, Codex (ChatGPT), a model
on your own computer, or an API key.

MCode puts the agent you already use into a calm, black, monospaced window with three panes: your projects and
sessions, the chat (or up to three side by side), and an inspector with every change as a diff. Your usage limits
are always in view, and model, effort and permission mode are one key away. When it asks you something, wants
permission or has a plan, a banner slides up with the answers. No agent yet? MCode can download a model and run it on
your computer, free and private.

**[Download the latest release](https://github.com/Matyas0007/MCode-releases/releases/latest)**

## Download

| File | System | What it is |
| --- | --- | --- |
| `MCode-Setup-X.Y.Z.exe` | Windows 10 or 11, 64-bit | The installer. **Download this on Windows.** |
| `MCode-X.Y.Z-universal.dmg` | macOS 13 or later, Apple silicon and Intel | The installer. **Download this on a Mac.** |
| `latest.yml`, `MCode-Setup-X.Y.Z.exe.blockmap` | Windows | Update files that installed copies read |
| `latest-mac.yml`, `MCode-X.Y.Z-universal.zip`, `.zip.blockmap` | macOS | Update files that installed copies read |

You never need to download the update files yourself.

## Requirements

- Windows 10 or 11 (64-bit), or macOS 13 (Ventura) or later on Apple silicon or Intel.
- One of these, whichever you have. At the first start MCode looks for them and asks only when it has to:
  - **Claude**: Claude Code, on your Claude plan or an Anthropic key. MCode helps you install it and sign in.
  - **ChatGPT**: Codex, on your ChatGPT plan or an OpenAI key. MCode helps you install it (it needs Node.js) and
    sign in.
  - **A model on your computer**: LM Studio, Ollama or llama.cpp, or one MCode downloads and runs itself (a Mac with
    Apple silicon, or Windows; the small model is 3 GB, the bigger one 14 GB and needs 24 GB of memory).
  - **An API key**: OpenAI, Google Gemini or OpenRouter, paid per use.

## Install

**Windows.** Run `MCode-Setup-X.Y.Z.exe`. It installs for your user only, with no admin rights and no questions,
makes a Start-menu and a desktop shortcut, and starts MCode. The installer is not code-signed yet, so Windows
SmartScreen warns the first time: click "More info", then "Run anyway". Running a newer installer over an old one
updates it.

**macOS.** Open the `.dmg`, drag MCode to Applications, and start it from Applications. The app is signed with a
Developer ID and notarized by Apple, so it opens without a warning. Started from the `.dmg` or the Downloads folder
it can't update itself, and Settings > About says to move it to Applications.

## Updates

MCode updates itself from this page. Settings > About has "Check for updates" and "Check automatically" (on by
default): a few seconds after launch and then every 4 hours, MCode reads the update file of the newest release
(`latest.yml` on Windows, `latest-mac.yml` on the Mac). When there is a newer version, a pop-up offers Download;
nothing downloads by itself. Then "Restart to update" installs it, and so does quitting MCode, unless chats keep running.

- **Windows:** the download is checked against the SHA-512 in `latest.yml` before it is installed.
- **macOS:** the update is the `.zip`, and the system installs it only if it is signed by the same developer.

If the newest release has no files for your system yet, MCode simply says it is up to date. Updates replace only
the app: your settings and chats, and Claude Code's and Codex's data, stay as they are.

## Uninstall

- **Windows:** uninstall MCode in Windows Settings > Apps. It removes the app only.
- **macOS:** drag MCode from Applications to the Trash.

What stays: MCode's own data (`%APPDATA%\MCode` on Windows, `~/Library/Application Support/MCode` on the Mac),
which you can delete yourself (downloaded models are in it), and everything in `~/.claude` and `~/.codex`, which belongs
to Claude Code and Codex (their chats are there).

## Privacy

- No telemetry, no analytics, no crash reporter, no server or account of MCode's own.
- A chat goes only to the service it runs on: Claude Code talks to Anthropic and Codex to OpenAI, as they do in a
  terminal. For a chat on an API key MCode sends your messages, and the files and results the chat reads, to that
  service (OpenAI, Google Gemini or OpenRouter) and to no other. A chat on a model on your computer stays there, or
  goes to the server on your own network that you added.
- To look for updates MCode contacts this repository's releases and npm's public registry (for the newest Claude Code
  version). When you look up or download a model it contacts Hugging Face, and GitHub for llama.cpp, which runs the
  model. Nothing is downloaded without your click. The built-in browser loads the pages you or the AI open.
- At its first start, only for someone new, MCode looks by itself for Claude Code, Codex, and LM Studio, Ollama and
  llama.cpp on this computer. It sends no key.
- MCode never reads Claude Code's or Codex's logins, never handles a password, and never stores your account's e-mail.
- The keys you paste are stored only encrypted by your system (DPAPI on Windows, the Keychain on the Mac), never shown
  again but for their last 4 characters, and sent only to their own service (an Anthropic key only through your
  Claude Code).
- The optional Discord status ("Playing MCode") goes only to the Discord app on the same computer, never over the
  network, and never names a chat, a message or a file. Settings > General > Discord turns it off.
- The error log stays on your computer, with personal details taken out.

## About this page

This repository holds only MCode's installers and update files. The source code is private.

1.0.35 is a fresh start for this page: earlier releases were removed.

## License

MCode is © 2026 Matyas Kucera. **All rights reserved.** It is not open source.

It bundles the Roboto Mono font, © 2015 The Roboto Mono Project Authors, under the SIL Open Font License 1.1 (the
full text ships in the app and is shown in Settings > About).

## Not affiliated

MCode is an independent app. It is not made by or affiliated with Anthropic, OpenAI or Google. Claude, Claude Code,
ChatGPT, Codex and Gemini are their owners' names. Claude Code, Codex and the models are not part of MCode and are not
shipped with it: they come from their own makers, under their own terms.
