# Policy view update — 9 December 2026

Base: uploaded SOE-pilot2-main ZIP, archived revision c56e34f80747cdc2c0edeb5dc33c5afd1b3c4294 (18 Nov 2026). Existing analyst UI, JavaScript engine, Python calculations, data and model configuration remain unchanged. The standalone HTML and source templates are synchronized. Home.py automatically loads the revised standalone HTML.

## Policy changes
- Three policy tabs within the existing Simple view route (renamed Policy view in the mode switch). Same header, styles, file upload, examples, GDP controls, state and Analyst mode. Inputs appear on the right on desktop; below the results at narrow widths.
- Tab 1: no-shock horizon expected fiscal cost, priority table (current distress zone, baseline horizon cost, main driver), annual snapshots, portable portfolio brief (top 10).
- Tab 2: SOE selection, weakest weighted Altman component as a screening signal, up to five relevant available KPIs, existing early-warning actions with proposed owners, optional manual uncompensated tariff-gap screening, portable SOE brief (top seven action rows), Analyst KPI link.
- Tab 3: existing six shock channels, no shock and combined scenario; baseline vs shock horizon ranking/cost, existing scenario path chart, selected-SOE funding-response bridge and independent comparison brief (top 10 and selected SOE). Advanced custom shock settings remain in Analyst view.

## Scope and limitations
- Original three-year horizon and EFC definition retained: horizon expected loss, not cumulative cash expenditure, not a payment calendar. No new PD calibration. Existing standard-stress settings/exposure defaults are unchanged. Policy view does not add hidden subsidies to EFC. The tariff-gap screen is a manual, limited estimate; not a comprehensive hidden-subsidy or PSO valuation. Proposed owners are not legally verified. Risk driver is an accounting signal, not a causal identification. Bridge decomposes financing responses under the existing generic exposure-sensitive model; it is not a complete sector-specific cash-flow forecast. Reports are compact printable HTML, not guaranteed to fit exactly one page. Existing legacy One-SOE route remains in source for compatibility; new policy navigation uses the new diagnosis tab. No actual country calibration or validation.
- Existing tests targeting old Simple view DOM are not updated; the full legacy suite has not been run. Browser smoke tests on embedded demo: all three tabs, SOE link, mode round trip, no-shock equality, fuel and combined shocks, bridge SVG, manual tariff example (0.20, 0.14, 1bn units, 10m compensation => 50m net), all three brief downloads; no JS page errors in tested flows. Browser test loaded standalone HTML via set_content due sandbox navigation restriction. Upload workflow and new country data not end-to-end tested.


### v3 — shared top navigation
Policy tabs now use the same sticky global tab bar as Analyst View. Removed the duplicated page header, large question heading, and kicker. Retained one-line policy messages and all existing calculations. Tab navigation supports mouse and arrow keys.


### v4 - full-width page introductions
Each Policy tab now uses the existing Analyst pageHead component above the results and data sidebar. All shared page headers use the available width; header actions wrap onto a separate row. No model or navigation changes.
