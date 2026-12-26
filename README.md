# Resale Scan

**Turn a photo of your clutter into a practical selling plan.**

Resale Scan is a ChatGPT skill that identifies potentially valuable secondhand items in photos of rooms, offices, basements, garages, and storage units. It combines AI-powered image analysis, web research, and an interactive resale report to help you decide what to sell, how much to ask, and where to list it.

Originally developed as a proof of concept using GPT-6.3 Astra and ChatGPT's image tools, Resale Scan demonstrates how multimodal AI can turn everyday photographs into actionable information.

## Features

- **Photo-based item identification:** Find furniture, electronics, tools, instruments, appliances, and other potentially resellable belongings.
- **Visual annotations:** Highlight identified items using numbered, labelled bounding boxes.
- **Resale price research:** Research comparable secondhand listings and completed sales when available.
- **Selling recommendations:** Suggest a suitable marketplace, likely sale-price range, and initial asking price for each item.
- **Interactive report:** Select items directly in the photograph or from the accompanying item list.
- **Keep or sell:** Mark items you want to keep and automatically update the estimated total resale value.
- **Multiple photos:** Account for multiple views of the same belongings without counting the same item twice.
- **Customizable estimates:** Specify your location, currency, minimum item value, and known condition details.
- **Export:** Download the annotated image and export the item inventory as a CSV file.
- **Portable results:** Open the generated, self-contained HTML report in a web browser.

## Installation

The packaged Resale Scan skill is distributed as a ZIP archive in the root of this GitHub repository.

### Option 1 — ChatGPT

1. Locate the skill ZIP archive in the root of this repository.
2. Open the ZIP file's GitHub page and download the raw file. You do not need to download the entire repository.
3. In a ChatGPT environment that supports custom skills, import the ZIP using the available skill installation interface. If importing through chat is supported, attach the ZIP and ask: 

   > Install the Resale Scan skill from this ZIP.
4. Start a conversation, upload a photo, and invoke **Resale Scan** by name (or select it from the skill picker, if available).

Skill installation and supported tools vary by ChatGPT client, account, and workspace. See the [official guide to building skills](https://learn.chatgpt.com/docs/build-skills) for the supported installation workflow.

### Option 2 — Codex

1. Download and extract the skill ZIP archive.
2. Locate the extracted directory containing `SKILL.md`.
3. Copy that directory, with its supporting files, into one of the following locations:

   - Project-specific: `.agents/skills/resale-scan/`
   - User-wide: `~/.agents/skills/resale-scan/`

4. Select or invoke the skill with `$resale-scan` and provide your photographs.

The full workflow requires an AI environment with image understanding, web search, and the ability to execute local scripts. ChatGPT image editing is used when available. See the [skill documentation](https://learn.chatgpt.com/docs/build-skills) for details.

## How to use

1. Take a clear photograph of the room or storage space you want to assess.
2. Upload the photograph to ChatGPT and invoke Resale Scan.
3. Optionally provide your city, preferred currency, minimum resale value, and details about item condition.
4. Allow the skill to identify items, research prices, and generate the annotated photograph and interactive report.
5. Click individual items to review their estimates and selling recommendations. Mark anything you intend to keep.
6. Download the report, annotated image, or CSV inventory as needed.

### Example prompts

**Basic room scan**

> Use Resale Scan to identify everything worth selling in this photo. Draw labelled boxes around those items and tell me how much I could sell them for and where.

**Moving sale**

> Scan these three photos of my office in Toronto. Estimate resale values in CAD, exclude items worth less than $25, and avoid counting the same object twice.

**Garage cleanout**

> Identify the tools and equipment in my garage that could have meaningful resale value. Prioritize items likely to sell for at least $50 and recommend suitable local marketplaces.

**Storage inventory**

> Create a resale inventory from these photographs of my storage unit. Be conservative about unknown brands and condition, and indicate which items need closer photographs before they can be priced accurately.

## What the report contains

| Field | Description |
| --- | --- |
| Item | An identifiable object or useful bundle visible in the photo |
| Estimated sale range | A conservative estimate of what it may actually sell for |
| Suggested asking price | A starting price for a listing |
| Where to sell | A suitable marketplace or selling venue |
| Research evidence | Links to relevant comparable sales or listings, when available |
| Verification | Condition, model, completeness, or other details worth checking |
| Estimated total | Combined gross resale range for selected items, before fees and expenses |

The report links visual item annotations to the inventory. Selecting **Keep item** excludes the item from the running total without deleting its information.

## How it works

1. **Analyze:** The AI examines the original photograph and identifies visible belongings with meaningful potential resale value.
2. **Filter:** Consumables, ordinary packaging, negligible clutter, built-in fixtures, private documents, and other unsuitable items are excluded.
3. **Research:** Web search finds relevant secondhand comparables for the selected market. Completed sales and asking prices are distinguished where possible.
4. **Estimate:** The skill produces approximate selling ranges and recommended venues, accounting for uncertainty about condition and model.
5. **Annotate:** Identified objects are mapped to numbered bounding boxes. The image-editing tool can produce a labelled copy, while coordinate-based overlays preserve the original photograph in the interactive report.
6. **Present:** A report generator combines the photo, annotations, research, and inventory into an interactive HTML file.

If a location and currency cannot be determined, the skill defaults to Toronto, Ontario, Canada and CAD. The default minimum resale value is approximately CAD $15 per item or useful bundle, unless you specify another threshold.

## Skill structure

The ZIP archive contains the following skill files:

```text
resale-scan/
├── SKILL.md
├── agents/
│   └── openai.yaml
├── assets/
│   ├── icon.svg
│   └── report.html
└── scripts/
    └── report.mjs
```

- `SKILL.md` — Main AI workflow, instructions, research requirements, and report data format.
- `agents/openai.yaml` — Skill display and configuration metadata.
- `assets/report.html` — Interactive report template.
- `assets/icon.svg` — Skill icon.
- `scripts/report.mjs` — Node.js report generator.

### Developer notes

The skill relies on its host AI environment for image understanding, image editing, and web research. It does not bundle an AI model or call an AI API independently.

To generate a report manually from prepared scan data, use Node.js and ImageMagick:

```sh
node scripts/report.mjs scan.json Resale-Scan.html
```

Run this command from the extracted skill directory. The input JSON structure is documented in `SKILL.md`, and its photo paths must point to accessible original images.

The generated report embeds copies of the photographs and can be viewed offline. Opening external marketplace or research links still requires internet access.

## Important limitations

- Resale Scan is a proof of concept, not a professional appraisal service.
- AI may miss items, misidentify objects, or produce imperfect bounding boxes.
- A photograph alone cannot establish authenticity, exact model, mechanical condition, ownership, or what is inside a closed box.
- Prices vary with location, demand, condition, completeness, and time. Asking prices are not necessarily completed sale prices.
- Where reliable pricing evidence is unavailable, the skill should leave the estimate unspecified rather than invent a value.
- The estimated total is gross potential resale value, not guaranteed earnings.
- The skill does not publish listings, contact buyers, or complete transactions.

## Privacy

Room photographs may reveal personal possessions, addresses, documents, or other sensitive details. Review images before uploading and avoid including unnecessary private information.

The skill is designed to research items using descriptions and verified model information rather than submitting your private room photographs to web search services. Generated reports contain embedded photographs, so keep them private unless you intend to share them. Review your AI platform's data handling policies before uploading sensitive material.

## Contributing

Feedback, bug reports, and suggestions for improving item recognition, pricing research, annotations, or the report interface are welcome through GitHub Issues.

If submitting a change, please explain the problem it solves and how it was tested. Avoid including private room photographs or personal information in public contributions.

## License

Refer to the repository's `LICENSE` file, if provided, for the terms governing use, modification, and redistribution.
