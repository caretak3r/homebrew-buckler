# Buckler

Buckler is a menu bar app for macOS. It finds the software that is installed on your Mac and compares it with supply-chain threat intelligence. When a package that you have is compromised or vulnerable, Buckler tells you which copy it is, where it is, and what to do.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/findings-dark.png">
    <img src="images/findings-light.png" alt="The Findings window. A compromised npm package is selected, and the detail pane shows its evidence and remediation." width="760">
  </picture>
</p>

## Install

Buckler needs macOS 15 (Sequoia) or later.

```bash
brew tap caretak3r/buckler
brew trust caretak3r/buckler
brew install --cask caretak3r/buckler/buckler
xattr -dr com.apple.quarantine /Applications/Buckler.app
```

The cask installs `Buckler.app` in `/Applications` and links the `buckler` command line tool.

Homebrew loads casks from a third-party tap only after you trust the tap. The app is not notarized yet, so Gatekeeper refuses it while it has the quarantine attribute. The `xattr` command removes this attribute.

To update, run `brew upgrade --cask caretak3r/buckler/buckler`, then run the `xattr` command again.

## What Buckler does

- It makes one inventory of Homebrew, npm (npm, pnpm, yarn, bun), pip, uv and pipx, Cargo, Go, RubyGems, VS Code and Cursor extensions, Docker images, and host artifacts: LaunchAgents, `.pth` files, `authorized_keys` and shell rc files.
- It pulls threat intelligence from OSV, GitHub Advisories, CISA KEV, the Aikido malware lists, SOFA, `brew vulns`, the VS Code and Open VSX extension blocklists, RSS feeds and local indicator files. Providers are plain TOML.
- It matches deterministically. The LLM extracts indicators from news and writes summaries. It never decides a finding and never sees your inventory.
- It puts each finding in one of five tiers: compromised, exploited, vulnerable, host change and advisory. A compromised finding gives a notification immediately.
- For each finding, you can quarantine (reversible), delete, update, snooze, or dispatch a task to a coding agent.
- Your inventory stays on your Mac. API keys stay in the Keychain.

## How it works

```mermaid
flowchart LR
  L["Locators<br/>Homebrew, npm, pip, Cargo,<br/>Go, gems, extensions,<br/>Docker, host files"] --> I[("Inventory")]
  P["Providers<br/>OSV, GitHub, CISA KEV,<br/>Aikido, SOFA, RSS ..."] --> T[("Intel")]
  I --> M{"Matcher"}
  T --> M
  M --> F["Findings<br/>in five tiers"]
  F --> S["Status menu and<br/>notifications"]
  F --> A["Actions<br/>quarantine, delete,<br/>update, snooze, dispatch"]
```

1. **Scan.** Locators read package folders, manifests and lock files on your Mac. Buckler scans every 6 hours, and again when files in your home folder change.
2. **Pull.** Providers download feeds on their own interval. A provider that must send package names to a service is off by default.
3. **Match.** The matcher compares package names and versions with the intel. The same input always gives the same findings.
4. **Tell.** The status menu shows a count for each tier. A new finding of tier vulnerable or higher gives a notification. You can change this level in Settings.
5. **Act.** The Findings window shows the evidence, the path and the fix for each finding. When the package is updated or removed, the next scan closes the finding.

## Screenshots

<table>
  <tr>
    <td width="33%">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="images/status-menu-dark.png">
        <img src="images/status-menu-light.png" alt="The status menu with one row for each tier that has findings.">
      </picture>
    </td>
    <td width="33%">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="images/providers-dark.png">
        <img src="images/providers-light.png" alt="The Providers window with the intelligence sources.">
      </picture>
    </td>
    <td width="33%">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="images/settings-general-dark.png">
        <img src="images/settings-general-light.png" alt="The General pane of Settings.">
      </picture>
    </td>
  </tr>
  <tr>
    <td>Status menu</td>
    <td>Providers</td>
    <td>Settings</td>
  </tr>
</table>

## Documentation

The documentation is at [silent.engineer/buckler](https://silent.engineer/buckler/):

- [Get started](https://silent.engineer/buckler/guide/)
- [Menu bar](https://silent.engineer/buckler/guide/menu-bar/) and [Findings window](https://silent.engineer/buckler/guide/findings/)
- [Actions](https://silent.engineer/buckler/guide/actions/) and [tiers](https://silent.engineer/buckler/concepts/tiers/)
- [Command line](https://silent.engineer/buckler/guide/cli/)
- [config.toml](https://silent.engineer/buckler/reference/config-toml/)

## Releases

The [Releases](https://github.com/caretak3r/homebrew-buckler/releases) page has a zip file for each version. This repository holds the Homebrew cask and the release files. The source code is not public.
