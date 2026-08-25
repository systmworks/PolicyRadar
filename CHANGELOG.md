<p align="center"><a href="https://buymeacoffee.com/systmworks"><img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" height="45" alt="Buy me a coffee"></a></p>

# Changelog

## [1.1] - 2026-08-26

Fixed Favorites sometimes showing duplicate-titled settings identically, and a misleading "no
favorites" message when a search just didn't match any of them.

## [1.0] - 2026-08-25

Initial public release.

## [0.36] - 2026-08-25

- Search and Favorites gained sortable column headers (click Setting, Registry path, Category,
  Hive, or Source), matching Security Baselines and This Device.
- 29 settings that used to show up as disconnected duplicates (e.g. "SSL Cipher Suite Order"
  and "TLS Cipher Suites") now show as one setting with two ways to reach it.
- The category tag is wider and wraps instead of clipping mid-word.

## [0.35] - 2026-08-24

- Every list (Search, Favorites, Browse, This Device) now disambiguates duplicate-titled
  settings by showing both ends of the category path, not just the top-level product name.

## [0.34] - 2026-08-24

- Duplicate-titled Security Baseline rows (e.g. nine "Java permissions" entries for different
  Internet Explorer zones) are now distinguishable by their full category path.

## [0.33] - 2026-08-24

- Element labels now read as Group Policy Editor's own wording instead of an internal id
  (covers 82% of elements).
- A derived (guessed) Intune name is now marked `(derived name)` so it isn't mistaken for a
  real Microsoft-published one.
- A multi-line baseline recommendation no longer reads as one run-on paragraph.

## [0.32] - 2026-08-23

- 117 settings that write several registry values at once (rather than one) now show what they
  actually write, and their baseline compliance can be checked instead of showing "Not
  verifiable".
- A list-type baseline recommendation (e.g. Edge's blocked-extensions list) can now be
  confirmed as compliant instead of always reporting "Not verifiable".
- Registry values holding an environment variable (e.g. `%SystemRoot%`) are no longer silently
  expanded to this machine's literal path — including in exported `.reg` files.

## [0.31] - 2026-08-23

- List-policy entries now render as a proper name/value table instead of repeating the full
  path on every row.
- The Security Baselines search box now also searches registry keys and value names, not just
  the setting name/category/recommendation.
- A baseline recommendation about list contents can no longer be checked against an unrelated
  registry value and report a wrong compliant/non-compliant verdict.

## [0.30] - 2026-08-23

- List policies (Edge's blocked-extensions list, Hardened UNC Paths, and others) now show
  what's actually in the list — previously "On this machine" was blank for 231 such settings.
  These also now appear in This Device, exported reports, and snapshots.
- 11 security-baseline recommendations that were silently dropped now reach the Baselines tabs.

## [0.29] - 2026-08-23

- Several `.reg` remediation/rollback export edge cases fixed: an incomplete rollback for
  newly-created key chains, a type-safety gap for values with no baseline current value, and a
  composite recommendation spanning more than one registry key showing only the first.

## [0.28] - 2026-08-23

- A registry value with its top bit set (e.g. `0xFFFFFFFF`) no longer displays as `-1` —
  affected about 10 settings including "Infinite"/"Never"/"No protection" style options.

## [0.27] - 2026-08-23

- Clicking a TLS Hardening row now opens its detail pane.
- TLS Hardening tab moved to sit after Security Baselines; SCHANNEL masks now display as hex to
  match Microsoft's own documentation.

## [0.26] - 2026-08-23

- The HTML compliance report is now sortable and filterable in the browser.
- This Device gained the same CSV/HTML/JSON export dropdown the Baselines tabs have.
- New **TLS Hardening** tab: checks this machine against a TLS 1.3 / Perfect Forward Secrecy
  standard (67 values).
- Every remediation `.reg` file is now paired with a rollback `.reg` capturing what those exact
  locations held before the change.
- Fixed five Windows 11 baseline settings that were reported non-compliant on a compliant
  machine, and would have written the wrong registry value type if remediated.

## [0.25] and earlier (2026-08-21 – 2026-08-22)

The first three weeks of releases, condensed:

- **Core app**: keyword search across Group Policy/Intune/CSP settings, Browse-by-category,
  Favorites, a detail pane with registry/CSP paths and a Copy menu, File → Export/Import of
  settings, six colour themes, native dark-mode title bar.
- **Security Baselines tab** added (Windows 11, then Microsoft 365 Apps and Microsoft Edge),
  with sortable/filterable columns, compliance verdicts against this machine's live registry,
  and exportable CSV/HTML compliance reports plus reviewable `.reg` remediation files.
- **This Device tab** added: sweep every known setting and see what's actually configured on
  this machine, with snapshot save/diff.
- **Single-file packaging**: the app became one self-contained EXE (no install, no admin
  rights), with an optional portable mode that keeps its data beside the EXE instead of under
  the Windows profile.
- Numerous accuracy fixes to the compliance checker (enum-option matching, list-policy
  handling, signed/unsigned registry value display) found by testing against a real
  baseline-applied machine — see the full development changelog in the private repo for the
  forensic detail behind each one.

---

**Sharing & responsibility** - Built for the community, shared with good intentions. Use at your own risk. The author accepts no responsibility for any outcomes resulting from the use of these files. Always verify registry paths and values, and test in a safe environment first. If you find an issue or have a suggestion, contributions are welcome.
