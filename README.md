<p align="center"><a href="https://buymeacoffee.com/systmworks"><img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" height="45" alt="Buy me a coffee"></a></p>

<img src="icon.png" width="64" height="64" align="left" alt="" />

# PolicyRadar

A Windows desktop tool for IT admins to look up a setting by keyword and get back, in one
place: its Group Policy (ADMX/GPO) name, its Intune/Settings Catalog name, the registry
key(s) it controls, and what the local machine is currently configured to.

<br clear="left" />

## Quick Links

| ![Page](https://img.shields.io/badge/Page-316dca?style=flat-square) | ![Description](https://img.shields.io/badge/Description-316dca?style=flat-square) |
|------|-------------|
| [Changelog](CHANGELOG.md) | Release history |
| [Screenshots](SCREENSHOTS.md) | App screenshots, tab by tab |

## Download

Grab the latest `PolicyRadar.exe` from [Releases](../../releases/latest). It's a single
self-contained file — no installer, no admin rights, nothing to extract. Copy it anywhere
and run it.

Requires the Microsoft Edge WebView2 Runtime, which ships in-box with Windows 11 and
Windows 10 1803+. If it's genuinely missing, the app says so on startup rather than
failing silently.

## What it does

> [!NOTE]
> Entirely read-only — the app never writes to the registry and never needs admin rights.

Six tabs:

- **Search** by keyword across Group Policy, Intune (Settings Catalog), and CSP settings, with
  filters for title/description/registry, facet chips (source, scope, baseline recommendation,
  configured-on-this-device), and full detail on each result. A query containing `\` is treated
  as a registry path instead of keywords.
- **Browse** every setting by category — the same grouping Group Policy Editor and Intune use.
- **Favorites** — star a setting to pin it to its own tab.
- **Security Baselines** — three sub-tabs (Win11, Office, Edge) checking this machine's live
  registry against Microsoft's published security baselines, with expected-vs-actual detail on
  every non-compliant row.
- **TLS Hardening** — check this machine against a TLS 1.3 / Perfect Forward Secrecy hardening
  standard: 67 machine-wide values covering SCHANNEL protocols, cipher suites, hashes and key
  exchange, plus the .NET, WinHTTP and WinINet clients.
- **This Device** — sweep every setting the app knows about and list what's actually configured
  on this machine right now, without `gpresult` or admin rights. Save a JSON snapshot and diff
  two snapshots to see what changed.

Every Security Baselines / TLS Hardening / This Device scan can be exported as a CSV or a
self-contained HTML report. Security Baselines and TLS Hardening can also generate reviewable
`.reg` remediation files you apply yourself — each paired with a rollback file that restores
exactly what those locations held beforehand.

Plus a Copy menu on the detail pane (registry path, PowerShell, `reg query`, Markdown), File →
Export/Import to move your favorites/theme/layout to another machine, a View menu for
Top/Bottom vs. Side-by-Side panes, six colour themes, and an About dialog with the app version,
baseline data versions, and this device's Intune enrollment status.

## What it indexes

- **6,992 Group Policy (ADMX) settings**
- **4,591 configurable CSP settings**, mapped back to the equivalent Group Policy setting where
  one exists
- **Intune/Settings Catalog friendly names**, for the settings that have one
- **Three security baselines** (Windows 11, Microsoft 365 Apps for Enterprise, Microsoft Edge)
  plus a TLS 1.3 / Perfect Forward Secrecy hardening profile

Merged and deduplicated into **8,505 unique settings**, with 2,457 of them successfully linked
across both Group Policy and Intune sources.

## Licensing

The app's own code is proprietary — see [LICENSE](LICENSE). It bundles and derives data from
several Microsoft-published sources; full attribution and license details for each are in
[NOTICE.md](NOTICE.md).

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for what's changed release to release.

---

**Sharing & responsibility** - Built for the community, shared with good intentions. Use at your own risk. The author accepts no responsibility for any outcomes resulting from the use of these files. Always verify registry paths and values, and test in a safe environment first. If you find an issue or have a suggestion, contributions are welcome.
