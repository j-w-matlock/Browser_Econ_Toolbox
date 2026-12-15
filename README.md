# Econ Toolbox

A single-file, offline web app for U.S. Army Corps of Engineers (USACE) water resources economics: expected annual damage, cost annualization, HEC-FDA 2.0 and HEC-FIA post-processing, recreation and water supply analyses, and report-ready charts, tables, and narratives.

> [!WARNING]
> **Not a certified model.** Double check all math and logic, and verify every result before using it in an official report.
>
> This is not an official USACE product and is not endorsed by the U.S. Army Corps of Engineers.

## Quick start

1. Download [Econ-Toolbox.html](Econ-Toolbox.html): open the file on GitHub and click **Download raw file**, or use **Code > Download ZIP**.
2. Double-click the file to open it in Chrome, Edge, Firefox, or Safari.
3. Pick a module in the left sidebar. Many modules open with sample values; replace them with your study's data.

The **User Manual** at the top of the sidebar has step-by-step instructions for every module, data import formats, formulas, and a glossary. Labels with a dotted underline have help text: hover over them, or Tab to the field to see it. Screen readers read the same text.

There is nothing to install: no server, plugins, extensions, or admin rights, and no internet connection once the file is open.

## Checking results

- **User Manual > Overview > Built-in Checks** tests the core formulas (interest factors, IDC, EAD, EqAD, bridge replacement, unity-BCR first cost, supportable first cost, and the statistics tests) against answers worked out independently of the app's code. Run it after downloading a new copy. It checks the formulas, not your inputs.
- The sidebar shows the build date of your copy. Saved projects, Export Report, and Word and Excel exports record it, so a reviewer can tell which build produced a result.

## Modules

### Core economics

| Module | What it does |
| --- | --- |
| Expected Annual Damage | Integrates the AEP-damage curve (trapezoidal rule, ER 1105-2-100) for multiple damage categories, with optional stage and equivalent annual damage (EqAD). |
| Cost Annualizer | Annualizes first costs with the capital recovery factor: multiple scenarios, interest during construction (IDC), future costs, benefits breakdown, cost updates, sunk cost ratio (SCRB), BCR, and the unity-BCR first cost. |
| Traffic Delay Analysis | Expected annual traffic delay cost (EATDC) of flood detours without and with the project: vehicle operating cost plus the opportunity cost of time (ER 1105-2-100, Appendix D, Table D-4, by trip purpose and minutes lost per trip), integrated over flood frequency and duration. The EATDC reduction is the expected annual benefit. |
| Advanced Bridge Replacement | Annual equivalent benefit of replacing a bridge now vs. extending the existing structure. |

### HEC-FDA 2.0 analysis

| Module | What it does |
| --- | --- |
| Structure Inventory Analysis | Descriptive statistics, distribution tests, Cochran sample sizes (CV-based, or from the population size alone), and composition breakdowns for structure inventory `.dbf` files (for example, NSI exports). |
| Stage Damage Organizer | Multi-alternative stage-damage editor that imports HEC-FDA 2.0 StructureStageDamageDetails CSVs (one per alternative, with no set limit; the without-project file is picked out as the baseline) or `.sqlite` stage-damage relationships, with damage category, occupancy type, and asset breakdowns and the reduction of each alternative against the baseline at every event (EAD is shown when every column is a baseline; the Export Report lists EAD for each alternative). Opens the study's structure inventory shapefile to place structures on the Spatial Risk Map by Structure Fid, to edit and save the structure attributes in its `.dbf`, and to delete the structures that are never damaged in the imported results, which shortens the inventory HEC-FDA has to compute. |
| HEC-FDA Economics Helper | Post-processes HEC-FDA 2.0 results (`.sqlite` or CSV): EAD summary, damage disaggregation, performance and assurance metrics, EqAD, NED benefits and BCR comparison of a baseline with 25 or more alternatives, and a structure inventory report built from an FDA study folder. |
| FDA Export Helpers | Browses and visually edits HEC-FDA 2.0 study input functions (frequency, stage-discharge, transforms, levee fragility, occupancy types) and re-exports them as FDA ASCII import text or a new `.sqlite`. Occupancy type structure and content curves can be replaced with the USACE generic depth-damage curves of EGM 01-03 and EGM 04-01, or with the curves of the 40 occupancy types built into HEC-FIA 3.4.2. The ASCII export asks which HEC-FDA version will import it, because 2.0.0 to 2.0.3 read value ratios from swapped columns. The original file is never modified. |
| Depth-Damage Helper | One place to build, import, edit and export HEC-FDA 2.0 occupancy types: structure, content, vehicle and other depth-damage curves with Deterministic, Normal, Triangular, Uniform or LogNormal uncertainty, value and value-ratio uncertainty, and first floor elevation uncertainty. Reads study `.sqlite` files, FDA 1.x `.txt`, HEC-FDA occupancy type `.xml` and curve `.csv`; starts from scratch or from a searchable built-in library of 369 published curve sets with previews (USACE EGM 01-03 / 04-01, HEC-FIA 3.4.2, NACCS 2015, the New Orleans District 1997 and Sacramento District 2007 expert panels, the IWR 92-R-3 catalog of district curves, the FIA 1998 rate review, the JRC global functions, and clean-up and debris removal cost functions from USACE study appendices). Library values are transcribed from the published tables; check a curve against its source before relying on it. An uncertainty builder (standard deviation, coefficient of variation, ± bands) and curve tools (depth grid, shift, scale, paste from Excel) work on one curve or a whole group, and checks flag what HEC-FDA rejects. Saves into a copy of the study under the same IDs, or exports `.sqlite`, FDA 1.x `.txt`, `.xml` and `.csv`. |

### Recreation

| Module | What it does |
| --- | --- |
| Unit Day Value | Six recreation valuation methods: Unit Day Value, Travel Cost, Hedonic Pricing, Contingent Valuation, Choice Modeling, and Benefit Transfer. |
| Recreation Capacity | Seasonal capacity (persons at one time, daily capacity, user-days) for camping, fishing, and boating. |

### Water management

| Module | What it does |
| --- | --- |
| Updated Cost of Storage | Escalates original joint-use costs with ENR/CWCCIS indices, allocates them by storage share, adds RR&R, and annualizes two scenarios. |
| Water Demand Forecast | Projects municipal, industrial, and agricultural water demand from population and per-capita trends, sector shares, and system adjustments for a baseline and two alternatives. |
| FIA/WCM Analysis | Generates ER 1110-2-8156 Section 4-12 socioeconomic narratives for Water Control Manual updates from HEC-FIA results, Headwaters Economics EPS workbooks, and USDA Cropland Data Layer rasters, and exports the section as a Word report. |

### Diagramming

| Module | What it does |
| --- | --- |
| Diagram Builder | Excalidraw-style whiteboard for flow charts, conceptual models, and report figures: shapes, arrows, text, images, symbols, and emoji. Opens and saves `.excalidraw` files. |
| Brackets | Double-elimination or round-robin tournament brackets with seeding and scores, plus a Monte Carlo simulation of the outcomes (title, top-2/3/4, average wins and finish) from team ratings and per-matchup win chances. |

## Saving your work

The toolbox does not auto-save, and closing or refreshing the tab erases unsaved work. An **Unsaved changes** badge appears in the toolbar after edits, and the browser asks before you leave the page.

- **Save Project** (Ctrl+S) downloads a `.json` file with every module's inputs. **Load Project** restores it. Project files are human-readable JSON.
- **Save to Browser** keeps a copy in this browser's local storage and restores it the next time the page opens. If browser storage runs short, datasets read from files are left out, so use Save Project to keep everything.

## Importing data

| Data | File types | Modules |
| --- | --- | --- |
| Tables (AEP-damage, AEP-duration, stage-damage, and similar) | `.csv`, `.txt`, `.json` through the toolbar **Import Data** button | Most calculation modules, such as EAD, Traffic Delay, Cost Annualizer, and Stage Damage Organizer |
| HEC-FDA 2.0 results tables | `.csv` through each tab's **Import CSV** button | HEC-FDA Economics Helper |
| HEC-FDA 2.0 study or results database | `.sqlite` | HEC-FDA Economics Helper, Stage Damage Organizer, FDA Export Helpers, Depth-Damage Helper |
| Occupancy types (depth-damage functions) | FDA 1.x `.txt`, HEC-FDA occupancy type `.xml`, curve `.csv` | Depth-Damage Helper |
| HEC-FDA 2.0 structure stage-damage details | StructureStageDamageDetails `.csv` | Stage Damage Organizer, HEC-FDA Economics Helper |
| Structure inventory attributes | Shapefile `.dbf` | Structure Inventory Analysis, HEC-FDA Economics Helper |
| HEC-FDA 2.0 structure inventory shapefile | The study folder (the shapefile is found in its `Structure Inventories` folder), or the `.shp` and `.dbf` selected by hand (`.prj` and `.cpg` if present) | Stage Damage Organizer |
| HEC-FIA results | `runs` folder (`EconResults.dbf`) or Results Summary `.xlsx` | FIA/WCM Analysis |
| Headwaters Economics EPS profiles | Demographics and Key Indicators `.xlsx` | FIA/WCM Analysis |
| USDA Cropland Data Layer | Watershed-clipped GeoTIFF (`.tif`) | FIA/WCM Analysis |
| Drawings and shape libraries | `.excalidraw`, `.excalidrawlib` | Diagram Builder |
| Team lists | `.txt`, `.csv` | Brackets |

See **User Manual > Data Import** for column names and step-by-step instructions.

## Exporting results

- **Export Charts & Tables** (top of each module): every chart and table on the page as one Word document (editable native charts and Word tables), one Excel workbook (native charts with their data), or PNG images. In FDA Export Helpers it exports the chart and coordinate table of every selected element, with one Excel sheet per category (frequency functions, stage-discharge functions, occupancy types, and so on).
- **Copy Chart** (above each chart): an editable Excel or Word chart file, or a picture on the clipboard. **Copy Table** (above results tables): paste the table into Word or Excel.
- **Chart Tools** (next to Copy Chart): series colors, line style and thickness, point markers, and log scale on the value (Y) axis or the X axis for that chart. The settings are saved with the project and carry into copied and exported charts.
- **Export Report** (toolbar): an HTML report of all modules with results, tables, and charts, ready to print or save as PDF. It opens with the discount rate each module used and flags a study that mixes rates.
- **FIA/WCM Analysis > Export Report**: a Word document laid out as a finished Section 4-12, with numbered captions and editable charts.
- **FDA Export Helpers**: FDA 2.0 ASCII import text, or a new `.sqlite` holding the selected elements.
- **Depth-Damage Helper**: occupancy types saved into a copy of the study `.sqlite` (same group and occupancy type IDs), a new `.sqlite`, FDA 1.x ASCII import text, HEC-FDA occupancy type `.xml`, or a curve `.csv`.
- **Stage Damage Organizer > Edit Attributes**: saves edited structure attributes into the inventory shapefile's `.dbf` (Chrome and Edge, with a backup download), or downloads the edited `.dbf`. **Delete Undamaged Structures** rewrites the shapefile (`.shp`, `.shx`, `.dbf`) without the structures that have $0 damage in every event of the imported results, after a warning and with a backup copy in a subfolder; other browsers download the three new files.
- **Diagram Builder** and **Brackets**: PNG or SVG files, or a PNG on the clipboard. Diagram Builder also saves `.excalidraw` scenes. The Brackets **Simulate** table copies to Excel or Word or saves as `.csv`.

## Requirements

- A current version of Chrome, Edge, Firefox, or Safari on Windows, macOS, or Linux.
- Excel (`.xlsx`) imports use the browser's built-in decompression: Chrome or Edge 103+, Firefox 113+, or Safari 16.4+.
- Saving edits straight into a structure inventory `.dbf`, or deleting undamaged structures from the shapefile in its folder (Stage Damage Organizer), needs Chrome or Edge. Other browsers download the changed files instead.

## Privacy

Everything runs locally in your browser. Files you open are read in place and never uploaded, and the app makes no network requests. The only files the toolbox can change are those of a structure inventory shapefile open in the Stage Damage Organizer: its `.dbf` when you save edited attributes, and its `.shp`, `.shx`, `.dbf` and index files when you delete undamaged structures. Either happens only when you click the button, confirm, and give the browser permission. In Chrome and Edge, the Stage Damage Organizer keeps a reference to the last HEC-FDA study folder you chose in this browser's own storage, so it can offer that folder again; the browser still asks before the folder is read.

## Guidance references

Methods follow the USACE guidance cited in the User Manual, including ER 1105-2-100 (Planning Guidance Notebook), ER 1105-2-101 and EM 1110-2-1619 (flood risk analysis), ER 1110-2-8156 (water control manuals), and ER 1110-2-1302 (Civil Works cost engineering). Discount rates, price levels, and analysis periods are inputs: set them for your study. The federal discount rate changes each fiscal year; take it from the current USACE Economic Guidance Memorandum (EGM), Federal Interest Rates for Corps of Engineers Projects. The module defaults (3.25%) are the FY2026 rate.

## Repository contents

| File | Description |
| --- | --- |
| `Econ-Toolbox.html` | The complete app: HTML, CSS, JavaScript, and bundled libraries in one file. |
| `index.html` | Identical copy of `Econ-Toolbox.html`. |
| `README.md` | This file. |

## Development

There is no build step and nothing to install. Edit `Econ-Toolbox.html` in a code editor such as VS Code and reload it in the browser. If you keep `index.html`, copy the edited file over it so the two stay identical.

When you change the file:

- Update the build date in `<meta name="econ-build" content="YYYY-MM-DD" />` near the top, so saved projects and exports show which build made them.
- Run **User Manual > Overview > Built-in Checks**. To add a check, add a `check(...)` line to `runSelfTest()` with an expected value that comes from outside the app's code (a published table, a hand calculation, or a reference workbook).
- VS Code keeps local file history only for files up to `workbench.localHistory.maxFileSize` (256 KB by default). This file is over 3 MB, so raise that setting (for example to `10240`) to get saved versions in the Timeline view.

## Acknowledgements

- [sql.js](https://github.com/sql-js/sql.js) (MIT License) is bundled to read and write HEC-FDA `.sqlite` files.
- The Diagram Builder adapts the drawing approaches of [Rough.js](https://github.com/rough-stuff/rough) and [perfect-freehand](https://github.com/steveruizok/perfect-freehand) and uses the [Excalidraw](https://github.com/excalidraw/excalidraw) file format (all MIT License).
- Emoji and symbol names come from [unicode-emoji-json](https://github.com/muan/unicode-emoji-json) (MIT License), [Unicode CLDR](https://github.com/unicode-org/cldr-json), and the Unicode Character Database (Unicode License v3).

The copyright and license notices for these projects are kept in `Econ-Toolbox.html`, in comments at the start of the bundled sql.js and Diagram Builder scripts. Keep them in any copy you share.
