# Third-party data notice

`PolicyRadar`'s shipped `data/settings.json` is derived from the following inputs. This
file records provenance and licensing for each; it is not legal advice.

| Input | Source | Licence | What's in `settings.json` |
|---|---|---|---|
| ADMX / ADML templates | Bundled `build/sources/Policy_Defs_25H2` (Microsoft Group Policy definitions) | Microsoft Software License Terms | Policy names, category paths, and full explain-text descriptions |
| Office Administrative Templates | Bundled `build/sources/admx-office` — [download](https://www.microsoft.com/en-us/download/details.aspx?id=49030) (see that folder's own `README.md` for the exact template version to match) | Microsoft Software License Terms | Policy names/descriptions for every Microsoft 365 Apps for Enterprise policy (`office16.admx` + one per app) |
| Microsoft Edge Administrative Templates | Bundled `build/sources/admx-msedge` — [download](https://aka.ms/EdgeEnterprise) | Microsoft Software License Terms | Policy names/descriptions for Edge (`msedge`/`msedgeupdate`/`msedgewebview2.admx`) |
| `SecGuide.admx` / `MSS-legacy.admx` | Bundled `build/sources/admx-extra` — the custom ADMX templates shipped inside Microsoft's own Windows 11 Security Baseline package (Security Compliance Toolkit), not a separate download | Microsoft Software License Terms | Policy names/descriptions for the Security Options/legacy-MSS policies the Windows 11 baseline recommends beyond stock Windows ADMX |
| DDF v2 XML | [Microsoft CSP DDF files](https://learn.microsoft.com/en-us/windows/client-management/mdm/configuration-service-provider-ddf) | Microsoft download terms | CSP paths, GP-to-CSP mappings, allowed values, descriptions |
| IntunePMFiles/DeviceConfig | [github.com/IntunePMFiles/DeviceConfig](https://github.com/IntunePMFiles/DeviceConfig) — "Settings Definitions Export" XLSX, published by the Microsoft Intune PM team | MIT | Intune/Settings Catalog friendly names |
| Security baseline packages | Bundled `build/sources/baseline/{win11,m365,edge}` — Microsoft's published Windows 11 v25H2, Microsoft 365 Apps for Enterprise 2512, and Microsoft Edge v139 Security Baseline Documentation spreadsheets | Microsoft download terms | The `data/baseline-<slug>.json` recommended-value lists behind the app's three Security Baselines sub-tabs |

Each record in `settings.json` carries an `IntuneNameSource` field (`Xlsx` | `Derived`)
recording where its Intune display name came from. `Derived` means the XLSX had no entry for
that setting's CSP path, so the name is de-camel-cased from the setting's own identifier —
its ADMX policy name for records that came from a Group Policy template, or its CSP node name
for Intune-only ones (e.g. `ActiveHoursEnd` → `Active Hours End`). Not verbatim Settings
Catalog text, but accurate and searchable, and free of any external licensing question.

A second, community-maintained source
(`snodecoder/Intune-Settings-Catalog-Documentation`) was evaluated during development as a
possible gap-filler alongside the XLSX, but its dataset turned out not to carry any CSP path
field to join against — it mirrors the legacy Device Configuration profile API, not the
Settings Catalog API its description describes. It was dropped entirely rather than joined by
fuzzy name-matching.

## Microsoft-authored description text

`settings.json` ships full policy descriptions/explain-text sourced from Microsoft's ADMX/ADML
templates and DDF XML. This is a deliberate choice, made and recorded during planning, favoring
a complete offline dataset and fast startup over a smaller shipped file. If this ever needs to
change, the descriptions can instead be read at runtime from the ADML files already present on
a user's machine (`C:\Windows\PolicyDefinitions`), which they are independently licensed for —
this is a contained change to `SettingsIndex.cs` and the `Merger`, not a redesign.
