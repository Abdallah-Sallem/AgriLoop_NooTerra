# AgriLoop

**From the sea to the soil.**
An autonomous, browser-based educational demonstration by **NooTerra · IEEE ENIS Student Branch**.

AgriLoop illustrates a circular value chain that begins with municipal leaves and marine residues, moves through separate laboratory routes, and returns intended agricultural products to orchard trees.

## Run the demonstration

Open [`index.html`](./index.html) directly in a modern browser. No server, installation, build step, framework, or external runtime dependency is required.

The page is a self-contained HTML file containing its CSS, inline SVG scenes, and JavaScript. External research links in **The project** tab require an internet connection; the simulation itself works offline.

## Main tabs

- **The value chain** — Play, pause, restart, seek, or step through the 3-minute demonstration.
- **The laboratory** — Inspect the separate leaf-processing and marine-residue routes and animate individual operations.
- **Traceability** — Follow the fictional FE leaf stream and selected marine batch, inspect the event log, and export a JSON batch record.
- **The project** — Read the concept, proposed partners, source-document link, scientific context, and project extensions.

## Demonstration controls

- Select one marine material:
  - **CR** — Crabs
  - **CV** — Shrimp
  - **PS** — Fish
- Track a fictional marine mass from **20 kg to 200 kg**.
- Play the complete film at **1×** or change the playback speed to **2×**.
- Use the five chapter buttons or the fifteen sequence buttons to jump through the film.
- Enable **Presentation mode** for a focused demonstration view.
- Test two fictional incidents:
  - **Sorting error** blocks the route until the scenario is resolved.
  - **Cold-chain failure · 9 °C** stops marine transport at the transport checkpoint.

Film time is accelerated presentation time, not actual processing time. Reloading the page resets the batch and event log.

## The two tracked streams

The demonstration keeps the input routes distinct:

| Stream | Identifier | Route |
| --- | --- | --- |
| Municipal leaves | **FE** | Collection, transport, extraction, filtration, and candidate cleaning liquid |
| Marine residues | **CR / CV / PS** | Collection, sorting, refrigerated transport, reception, cleaning, grinding, and material-specific processing |

Leaf solids remain in the FE route. Only the candidate leaf extract reaches the marine cleaning line. The selected marine bin remains identified through cleaning, transfer to the grinder, and later processing.

## Fifteen sequences

| Time | Sequence |
| --- | --- |
| 00:00–00:10 | Municipal leaf collection |
| 00:10–00:18 | Municipal transport of leaves |
| 00:18–00:28 | Marine-residue collection and sorting |
| 00:28–00:36 | Loading the solar-assisted mobile unit |
| 00:36–00:46 | Marine-residue transport to the laboratory |
| 00:46–00:56 | Arrival and reception of both streams |
| 00:56–01:12 | Extraction of the candidate cleaning liquid |
| 01:12–01:26 | Initial cleaning of marine residues |
| 01:26–01:40 | Preparation and grinding |
| 01:40–02:00 | Processing adapted to each material |
| 02:00–02:12 | Separation and characterisation |
| 02:12–02:27 | Formulation and product showcase |
| 02:27–02:37 | Product analyses and trials |
| 02:37–02:54 | Returning the products to trees |
| 02:54–03:00 | The complete AgriLoop cycle |

The five chapters are **Trees & leaves**, **Marine residues**, **Laboratory**, **Back to trees**, and **AgriLoop**.

## Intended outputs

The page presents three candidate agricultural products:

1. **Fish residues → candidate liquid product** for tree and crop nutrition.
2. **Fish residues → candidate solid product** for characterisation as a soil amendment or nutrient formulation.
3. **Shrimp and crab residues → candidate liquid biopesticide** through a separate research route for tree protection.

The FE leaf extract is an internal candidate cleaning liquid in this scenario, not one of the three agricultural outputs.

## Scientific and project scope

This is an illustrative demonstration. It does not report measured yields, concentrations, industrial extraction rates, doses, sensor data, or validated agricultural effects.

- Unspecified municipal leaves are not a validated cleaning agent.
- Leaf species, quality, compatibility, safety, and cleaning efficacy require testing.
- Fish and crustacean residues require different processing routes; the page does not define a universal recipe.
- The four passing checks shown in the film are fictional demonstration events.
- Nutrition and crop-protection effects are intended uses that require specialist validation.
- Solar panels illustrate proposed energy assistance, not proven refrigeration autonomy.
- Potential partners and the source-document budget are presented as project context; no partnership or updated cost is confirmed.

The project tab links to the supplied [`AOTN_Phase__2_1.pdf`](./AOTN_Phase__2_1.pdf), an FAO fish-by-product resource, and scientific context on plant saponins and chitosan. Those sources provide context and do not validate an AgriLoop formulation.

## Data and accessibility

All state stays in browser memory. The traceability tab can export a JSON record containing:

- The fictional lot and selected marine material
- Tracked marine mass and current position
- The fifteen-sequence timeline
- The FE leaf route and intended products
- Incident state and event history

The interface uses English labels, semantic tabs, form labels, keyboard-focus styles, SVG titles/descriptions, status notifications, and a reduced-motion media query.

## Project structure

The project intentionally contains only:

```text
AgriLoop/
├── index.html
├── README.md
└── AOTN_Phase__2_1.pdf
```

Important implementation data and functions inside [`index.html`](./index.html) include:

- `MATERIALS` — CR, CV, and PS material definitions.
- `STAGES` — sequence names, timings, locations, equipment, and scene descriptions.
- `CHAPTERS` — the five navigation chapters.
- `cleaningScene()` — the separate FE and marine laboratory streams.
- `labScene()` — cleaning, grinding, processing, separation, and formulation equipment.
- `LAB_CAMERAS` — laboratory station framing.
- `animate()` and `advance()` — time-synchronised scene animation and playback.
- `seek()` — state reconstruction when exploring the timeline.
- `exportLot()` — JSON batch-record export.

## Credits

AgriLoop · NooTerra / IEEE ENIS Student Branch
**From trees, back to trees.**
