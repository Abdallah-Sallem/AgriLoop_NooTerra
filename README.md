# AgriLoop — From trees, back to trees

NooTerra · IEEE ENIS Student Branch · Three-minute interactive demonstration.

## Open and present

Open `dist/index.html` in a recent browser. In the downloadable archive, open `AgriLoop/index.html` directly. The simulation needs no server, installation or external dependencies. External research links require an internet connection.

The interface, scene labels, instructions, accessibility labels, notifications and exported record descriptions are in English. The original source PDF is included unchanged.

Choose the marine material and tracked mass, enable **Presentation mode**, then select **Play the demo · 3 min**. Active playback at 1× takes 180 seconds. Pausing, opening another site tab or moving the page into the background stops the demonstration clock. Use the timeline, chapter buttons or fifteen sequence buttons to explore. Escape exits Presentation mode.

The Laboratory tab opens an operation directly. **Animate the products** starts the formulation/packaging sequence and then the three-product showcase. Permanent product cards also appear beneath the player.

## The laboratory distinction

The laboratory scene keeps both streams visible:

| Stream | Visible identification | Route |
|---|---|---|
| Municipal leaves | Green FE bin and green leaf-processing lane | Selected leaves, extraction, filtration, candidate cleaning liquid |
| Marine residues | Ochre CR, coral CV or violet PS bins and a matching marine-processing lane | Received marine bin, initial cleaning, cleaned-batch bin, conveyor and grinder |

The raw marine bin remains visible while leaves are extracted. During cleaning, this bin tips towards the cleaning belt. A matching labelled bin receives the cleaned marine residues. In the next scene, the cleaned marine bin remains visible and tips its contents towards the grinder feed. The wider grinding camera deliberately retains this bin in the picture.

The leaf solids stay in the leaf-processing route. Only the candidate leaf extract crosses to the marine cleaning manifold. The scene therefore distinguishes an internal cleaning input from the marine material that continues to grinding and subsequent processing.

The FE, CR, CV and PS batch codes are retained for continuity with earlier versions and the project materials. Their names and meanings are shown in English.

## The 180-second sequence

| Start | End | Sequence |
|---|---|---|
| 00:00 | 00:10 | Municipal leaf collection beneath the trees |
| 00:10 | 00:18 | Municipal transport of leaves |
| 00:18 | 00:28 | Separate marine-residue collection and sorting |
| 00:28 | 00:36 | Loading the solar-assisted refrigerated unit |
| 00:36 | 00:46 | Marine-residue transport to the laboratory |
| 00:46 | 00:56 | Arrival and reception of both streams |
| 00:56 | 01:12 | Leaf extraction and filtration, marine bin waiting in view |
| 01:12 | 01:26 | Initial marine cleaning, visible input and cleaned-batch bins |
| 01:26 | 01:40 | Cleaned marine bin feeding the conveyor and grinder |
| 01:40 | 02:00 | Material-specific processing |
| 02:00 | 02:12 | Separation and characterisation |
| 02:12 | 02:27 | Formulation, packaging and intended-product showcase |
| 02:27 | 02:37 | Fictional product analyses and trials |
| 02:37 | 02:54 | Intended products returning to orchard trees |
| 02:54 | 03:00 | The complete AgriLoop value cycle |

The first six seconds of the product sequence show the mixer, filling line and bottles in operation. The camera then switches to the three product outputs.

## Intended products

| Origin | Output | Intended use |
|---|---|---|
| Fish residues | Candidate liquid product, PS bottle | Tree and crop nutrition |
| Fish residues | Candidate solid product, PS bag | Soil amendment or nutrient formulation after characterisation |
| Shrimp and crab residues | Candidate liquid biopesticide, CR/CV bottle | Tree protection, through a specific R&D route |
| Selected municipal leaves | Internal candidate cleaning extract, FE stream | Initial marine-residue cleaning in the demonstration scenario |

The three agricultural products are showcased as intended outputs. No yield, concentration, industrial extraction rate or dose is calculated. Solar panels are visible above the stationary unit and the transporting vehicles; they illustrate energy assistance, not proven refrigeration autonomy.

## Scientific scope

The supplied PDF describes mobile collection, refrigeration, laboratory valorisation, intended agricultural inputs, potential partners and a preliminary budget. Leaf-based cleaning and the highlighted liquid-biopesticide route are proposed presentation extensions, not experimentally validated results from that document.

Unspecified municipal leaves are not a validated cleaning agent. Species selection, leaf quality, safety, compatibility and cleaning efficacy require testing. Fish and crustacean materials need different processing routes. Research on chitin/chitosan does not validate an arbitrary shell-derived liquid as an effective pesticide. The interface therefore retains candidate and R&D wording.

The four passing analysis results are fictional demonstration events. Orchard nutrients and shields illustrate intended nutrition and protection, not measured biological effects. The 180 seconds describe a presentation, not actual processing time. The original 55,138 TND budget is reproduced without updating its prices or fully costing the new functions.

## Controls and data

Changing material, mass or incident scenario resets the fictional batch. A sorting incident blocks the start of the route. The cold-chain incident stops marine transport at 00:36. Resolving an incident is a fictional assessment event; playback can then resume.

Data stays in browser memory. Reloading resets the batch. The JSON export contains English descriptions, marine-batch identification, the FE leaf stream, intended products, sequence timings and events. Seeking reconstructs the chosen demonstration state and records that action in the log.

## Code structure

Everything is contained in one HTML file: CSS, inline SVG and commented JavaScript.

- `STAGES`: English sequence descriptions, durations and scene identifiers.
- `CHAPTERS`: the five English chapter buttons.
- `MATERIALS`: material names, colours and retained batch codes.
- `cleaningScene()`: separate leaf and marine lanes, extract flow, cleaning manifold and visible input/output bins.
- `labScene()`: cleaned marine bin, grinder, reactor, separator and formulation line.
- `LAB_CAMERAS`: station views, including the wider bin-to-grinder framing.
- `animate()`: time-synchronised equipment and material movements.
- `advance()`: elapsed-time progression with sequence-boundary processing.
- `seek()`: reconstruction of a selected point in the film.
- `exportLot()`: download of the fictional batch record.

## Verification

Verified: JavaScript syntax; 180-second duration; all fifteen sequences; stopping at the end; pause; 2× playback; incident handling; extraction-before-cleaning-before-grinding order; solar panels; formulation/product-showcase transition; marine-bin visibility across the three laboratory steps; all three marine material options; unique HTML identifiers; English static text, accessibility labels and SVG captions. The SVG illustrations were rendered and inspected locally. A complete interactive browser check was unavailable for this update.

## Sources

- `AOTN_Phase__2_1.pdf`, supplied by the user: initial concept, potential partners, intended equipment and budget.
- Fink & Filip, *Surface-active natural saponins. Properties, safety, and efficacy*, DOI [10.1080/09603123.2022.2043252](https://doi.org/10.1080/09603123.2022.2043252): scientific context, not validation of the proposed municipal leaves.
- Stasińska-Jakubas & Hawrylak-Nowak, *Protective, Biostimulating, and Eliciting Effects of Chitosan and Its Derivatives on Crop Plants*, [Molecules 27(9), 2801](https://www.mdpi.com/1420-3049/27/9/2801): research context, not validation of an AgriLoop formulation.
