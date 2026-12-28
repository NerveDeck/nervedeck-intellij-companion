# NerveDeck Companion for JetBrains IDEs

[![CI](https://github.com/NerveDeck/nervedeck-intellij-companion/actions/workflows/ci.yml/badge.svg)](https://github.com/NerveDeck/nervedeck-intellij-companion/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/NerveDeck/nervedeck-intellij-companion?display_name=tag)](https://github.com/NerveDeck/nervedeck-intellij-companion/releases)
[![Downloads](https://img.shields.io/github/downloads/NerveDeck/nervedeck-intellij-companion/total)](https://github.com/NerveDeck/nervedeck-intellij-companion/releases)
[![License](https://img.shields.io/badge/license-AGPL--3.0-blue)](LICENSE)
[![Stars](https://img.shields.io/github/stars/NerveDeck/nervedeck-intellij-companion?style=flat)](https://github.com/NerveDeck/nervedeck-intellij-companion/stargazers)
[![Ko-fi](https://img.shields.io/badge/Ko--fi-buy_me_a_coffee-FF5E5B?logo=ko-fi&logoColor=white)](https://ko-fi.com/codewrath)
[![GitHub Sponsors](https://img.shields.io/badge/GitHub_Sponsors-sponsor-EA4AAA?logo=githubsponsors&logoColor=white)](https://github.com/sponsors/HarshalKudale)

Lets the [NerveDeck](https://github.com/NerveDeck/nervedeck) dial and deck control IntelliJ IDEA, Android
Studio, PyCharm, WebStorm, GoLand, Rider, CLion and the other IntelliJ-based IDEs (2024.3 and newer).

NerveDeck's **IntelliJ IDE** plugin calls this plugin's local action server instead of sending
keyboard shortcuts, so its buttons work whatever your keymap is.

## Setup

1. Install **NerveDeck Companion** from the JetBrains Marketplace (or **Install Plugin from Disk…**
   with the zip from a [GitHub release](https://github.com/NerveDeck/nervedeck-intellij-companion/releases)). The action server starts right away on `127.0.0.1:21420`.
2. Optional: open **Settings → Tools → NerveDeck** to set a password or change the port.
3. In NerveDeck, install the **IntelliJ IDE** plugin and enter the same port and password in its setup.

Only one IDE can use a port. If you run two IDEs at once, give the second one another port, and
set that port on its NerveDeck buttons (each button has an optional **Action Port**).

## What NerveDeck can do with it

Run and Debug (optionally a named run configuration), Step Over / Into / Out, Resume, Pause, Stop,
Reset Frame, Search Everywhere, Terminal, Project Structure, Update Project, New Project, and any IDE
action by its ID (**Customized Action**). To find an ID, use **Tools → NerveDeck: Copy an Action ID…**.

## Settings

| Setting | Default | |
|---|---|---|
| Let NerveDeck control this IDE | on | Runs the action server. |
| Port | `21420` | |
| Password | empty | NerveDeck must send this password. |
| Only run actions while an IDE window is focused | off | Turn on to ignore NerveDeck while you're in another app. |

## Privacy and security

The plugin sends nothing anywhere and collects no data. Its server listens only on `127.0.0.1` and
refuses requests from web pages. See [PRIVACY.md](PRIVACY.md) and the
[NerveDeck privacy policy](https://github.com/NerveDeck/nervedeck/blob/master/app/src/legal/privacy.md).

## Development

See [CONTRIBUTING.md](CONTRIBUTING.md). This is one of the
[NerveDeck companions](https://github.com/NerveDeck/nervedeck-companion).

## License

GNU AGPL 3.0 or later, see [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md) (versions released before were MIT).
Contributions go under the [CLA](https://github.com/NerveDeck/.github/blob/master/CLA.md). "NerveDeck" is a
trademark, see [TRADEMARKS](https://github.com/NerveDeck/.github/blob/master/TRADEMARKS.md).
