<div align="center">

# MERIDIAN FAMILY
### Five Android apps. One mind. Built from a phone.
**An offline-first, model-agnostic Android environment for local AI, Termux engineering, device operations and shared knowledge that learns from its own verified work.**

[![Android 11+](https://img.shields.io/badge/Android-11%2B-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://www.android.com/) [![Termux](https://img.shields.io/badge/Termux-native-111111?style=for-the-badge&logo=gnubash&logoColor=white)](https://termux.dev/) [![Local AI](https://img.shields.io/badge/AI-local_first-6046D8?style=for-the-badge)](https://github.com/kukirin-ui/meridian-releases) [![Current](https://img.shields.io/badge/release-4.0.0-blue?style=for-the-badge)](https://github.com/kukirin-ui/meridian-releases/releases/latest)

[Get the apps](https://github.com/kukirin-ui/meridian-releases) · [Website](https://kukirin-ui.github.io/meridian-site/) · [How it fits together](docs/ARCHITECTURE.md) · [Complete feature catalog](docs/FEATURE-CATALOG.md) · [Benchmarks](docs/BENCHMARKS.md) · [Install](docs/INSTALL-AND-RELEASE.md)
</div>

---

## Inside the apps — real interface captures

Real captures from the apps, not mockups. Open an image to see it at full size.

| Meridian Chat | Meridian Core |
|---|---|
| ![Chat home](https://raw.githubusercontent.com/kukirin-ui/meridian-site/main/img/explore/chat-home.webp) | ![Core connected](https://raw.githubusercontent.com/kukirin-ui/meridian-site/main/img/explore/core-connected.webp) |
| [Chat home](https://raw.githubusercontent.com/kukirin-ui/meridian-site/main/img/explore/chat-home.webp) · [Model and tools](https://raw.githubusercontent.com/kukirin-ui/meridian-site/main/img/explore/chat-menu.webp) · [Device controls](https://raw.githubusercontent.com/kukirin-ui/meridian-site/main/img/explore/chat-tweaks.webp) | [Core connected](https://raw.githubusercontent.com/kukirin-ui/meridian-site/main/img/explore/core-connected.webp) · [Wireless debugging](https://raw.githubusercontent.com/kukirin-ui/meridian-site/main/img/explore/core-wireless.webp) · [Pairing](https://raw.githubusercontent.com/kukirin-ui/meridian-site/main/img/explore/core-pair.webp) · [Paired](https://raw.githubusercontent.com/kukirin-ui/meridian-site/main/img/explore/core-paired.webp) · [Shell bridge](https://raw.githubusercontent.com/kukirin-ui/meridian-site/main/img/explore/core-code.webp) |

| Meridian Gaming | Meridian Parallel |
|---|---|
| ![Gaming dashboard](https://raw.githubusercontent.com/kukirin-ui/meridian-site/main/img/explore/gaming-dashboard.webp) | ![Parallel findings](https://raw.githubusercontent.com/kukirin-ui/meridian-site/main/img/explore/parallel-findings.webp) |
| [Dashboard](https://raw.githubusercontent.com/kukirin-ui/meridian-site/main/img/explore/gaming-dashboard.webp) · [Advanced tuning](https://raw.githubusercontent.com/kukirin-ui/meridian-site/main/img/explore/gaming-advanced.webp) · [Task isolation](https://raw.githubusercontent.com/kukirin-ui/meridian-site/main/img/explore/gaming-isolate.webp) | [Findings](https://raw.githubusercontent.com/kukirin-ui/meridian-site/main/img/explore/parallel-findings.webp) · [Diagnose input](https://raw.githubusercontent.com/kukirin-ui/meridian-site/main/img/explore/parallel-paste.webp) · [Fix workflow](https://raw.githubusercontent.com/kukirin-ui/meridian-site/main/img/explore/parallel-fix.webp) · [Pattern match](https://raw.githubusercontent.com/kukirin-ui/meridian-site/main/img/explore/parallel-pattern.webp) · [Verified result](https://raw.githubusercontent.com/kukirin-ui/meridian-site/main/img/explore/parallel-verified.webp) |

| NullCloud |
|---|
| ![NullCloud source reading](https://raw.githubusercontent.com/kukirin-ui/meridian-site/main/img/explore/nullcloud-source.webp) |
| [Source](https://raw.githubusercontent.com/kukirin-ui/meridian-site/main/img/explore/nullcloud-source.webp) · [Summary](https://raw.githubusercontent.com/kukirin-ui/meridian-site/main/img/explore/nullcloud-summary.webp) · [Extracted facts](https://raw.githubusercontent.com/kukirin-ui/meridian-site/main/img/explore/nullcloud-facts.webp) · [Ask source](https://raw.githubusercontent.com/kukirin-ui/meridian-site/main/img/explore/nullcloud-ask.webp) · [Presets](https://raw.githubusercontent.com/kukirin-ui/meridian-site/main/img/explore/nullcloud-presets.webp) |

[Open the full website](https://kukirin-ui.github.io/meridian-site/) for the complete gallery and product walkthroughs.

---

## What Meridian is

Five Android apps that turn a phone into an AI workstation, and that I build and run entirely on a phone. Each app does one job and works on its own. Installed together they share one mind: **Core** keeps the family's knowledge and memory, opens each app when there is work for it, and every model learns from what was verified on the phone.

| App | What it does for you |
|---|---|
| **Meridian Core** | The hub: one memory and library for all five apps, Health with one-tap repairs, Aurora (the family's voice), and a helper that changes system settings without root |
| **Meridian Chat** | AI on the phone: your own models through llama.cpp in Termux, or a provider you choose; Tweaks, Auto-tweak, Model Lab and the Meridian Index |
| **Meridian Gaming** | Live CPU and GPU clocks, temperatures and memory; clock profiles, a heat guard, and Smart gaming: the least power that still holds the game |
| **Meridian Parallel** | Termux with a co-pilot: the Fixer (Fix, Reproduce, Recipes), Code on request (programs written with their tests), Labs for the phone itself with an Android VM, files and plans |
| **NullCloud** | Reads links, PDFs and text: summaries, steps and answers; Studio learns a topic, scrapes with robots.txt respected and writes from sources only |

## New in 4.0.0

- **Android VM lab:** Parallel checks whether your phone can run a virtual machine through Android's own Virtualization Framework and boots a small checked Linux with its console in the app. No root.
- **The Fixer in three tabs:** Fix, Reproduce and Recipes on one page.
- **Share to Meridian from any app,** and every answer shows its speed.
- **Termux in one tap:** Core installs Termux and Termux:API for you and checks each file.
- **Long work keeps going** in a notification with Stop when you leave the app.
- **Core checks everything at start** and fixes what it can with one tap.

Every release is in the [release notes](https://github.com/kukirin-ui/meridian-releases/releases) and on the website's [What's new](https://kukirin-ui.github.io/meridian-site/whatsnew.html).

## How to use it

1. **[Download the latest release](https://github.com/kukirin-ui/meridian-releases/releases/latest)** and install **Meridian Core** first, then the apps you want.
2. Open Core. It sets up Termux for you: it installs what is missing and keeps what you already have.
3. For settings that need more than an app may change, pair Core once through Wireless debugging. No root.
4. In Chat, pick a model (or let the Store download one). Auto-tweak finds the fastest setup for your phone.
5. Ask anything, paste an error into Parallel's Fixer, or tap the Deck orb in any app to find every action on the screen.

Android 11 or newer. Check each APK against the `SHA256SUMS.txt` in its release. What a phone allows differs by maker; the apps say when a setting is locked.

## What makes it different

- **Local first.** Models run on the phone; nothing goes online unless you switch it on. An internet switch in every app, and a master switch in Core.
- **It learns from its own work.** Every command that ran, every fix that was proven and every program whose tests passed is kept in Core, and the next answer starts from it.
- **It looks after itself.** Health shows everything that went wrong anywhere, in plain words, with Repair or Leave it; the Caretaker does upkeep while the phone charges.
- **It works without a model too.** The Fixer, Health, Aurora's guidance and NullCloud's reading all work with no model running.
- **One look for the family.** Theme Studio sets one theme for all five apps, part by part.

## Built on a phone

I design and build Meridian on a Galaxy S26, in Termux, with no PC: every build is signed and tested on the phone itself. Measurements: [Benchmarks](docs/BENCHMARKS.md). Everything the apps do: [feature catalog](docs/FEATURE-CATALOG.md).

## Author

**Alen Požun** · Meridian Family
[X / @termuxSolutions](https://x.com/termuxSolutions) · [XDA](https://xdaforums.com/m/termuxsolutions.13482532/) · [Website](https://kukirin-ui.github.io/meridian-site/)

---
*Meridian Family © 2026 Alen Požun. Free software under the GNU GPL v3 ([LICENSE](LICENSE)); source: [Meridian-Code](https://github.com/kukirin-ui/Meridian-Code). Third-party notices ship with the apps.*
