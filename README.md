# Bioluminescence

I map bioluminescent organism observations by latitude and longitude, colored by phylum and rendered with a faint glow on a near-black ocean. The application is a single HTML file; observation data must be supplied separately.

[Live site](https://dr.eamer.dev/datavis/poems/bioluminescence/)

## What It Shows

The world map is barely there. A dark gray fill for land. The glowing dots form the geography. Clusters and gaps reflect the observations in the supplied dataset, not a complete survey of where organisms occur.

Filter by phylum to isolate different types of glow-makers. Hover any dot to see the scientific name, phylum, depth of observation, and year recorded.

## Phylum Filters

| Phylum | Color | Examples |
|--------|-------|---------|
| Arthropoda | Cyan `#00ffff` | Ostracods, copepods |
| Cnidaria | Blue `#4488ff` | Jellyfish, corals |
| Myzozoa | Green `#00ff88` | Dinoflagellates |
| Ctenophora | Purple `#cc44ff` | Comb jellies |
| Proteobacteria | Yellow `#ffdd00` | Luminescent bacteria |
| Mollusca | Pink `#ff6688` | Squid, clams |
| Annelida | Orange `#ff8844` | Polychaete worms |

## Interaction

- **Hover** any dot: scientific name, phylum, observation depth, and year appear in a tooltip
- **Click a phylum button** (bottom left) to show only that group; click **all** to restore every group
- **Help icon** (top left) shows the loaded observation count and a data provenance notice
- **Fullscreen button** (top right) for a cleaner view
- Touch-friendly, works without a mouse

## Data

The observation dataset is not included. The original page credited GBIF and OBIS, while this README credited OBIS alone. Neither a download reference nor a retrieval/filter script is present, so I cannot verify which sources contributed records, how bioluminescent organisms were selected, or which attribution and license terms apply. The previously reported 43,060 observations and 1872–2025 date range are also unverified.

Before supplying or redistributing data, establish its source download references, retrieval date, selection/filter method, and applicable licenses and attribution requirements. The code's MIT license does not establish rights to observation data.

The loader expects a JSON array of objects with numeric `latitude` (-90 to 90) and `longitude` (-180 to 180). Records with missing, nonnumeric, or out-of-range coordinates are skipped. Tooltip fields are `scientificName`, `phylum`, `depth` (meters, or `null`), and `year`. Phylum names matching the table above use those colors; other names appear white. The displayed count is calculated from records with valid coordinates.

## Running Locally

From the repository directory:

```bash
python3 -m http.server 8000
```

Place a dataset you have permission to use at `bioluminescence.local.json` (ignored by Git), then open:

```text
http://localhost:8000/?data=./bioluminescence.local.json
```

The `data` query parameter can also point to a public JSON URL. URL-encode the value if it includes its own query string or special characters. A remote server must allow cross-origin requests from the page's origin.

Without `data`, the application requests `/datavis/data_trove/data/quirky/bioluminescence.json`, the original deployment path. That file is absent from this repository, so a fresh local server cannot load observations until a dataset is supplied. Loading failures display a message on the map.

## External Dependencies and Limits

There is no build step or dependency manifest. The page loads D3 v7 from `d3js.org`, TopoJSON v3 and the `world-atlas@2` countries file from `cdn.jsdelivr.net`, Inter from Google Fonts, and an analytics script from `stats.dr.eamer.dev`. The favicon path `/assets/images/favicon.ico` belongs to the deployed site and is absent here. These external resources retain their own terms; their license notices and observation attribution are not bundled in this repository.

The map requires access to the library CDNs and world geography file even when observation data is local. This repository contains no automated test suite.

## Technical Notes

Dots are drawn grouped by phylum in a single `beginPath()` call per group to batch drawing operations. D3 quadtree handles hover detection, finding the nearest observation within 10px without looping all records on every mouse move. Land polygons come from TopoJSON world data, rendered at minimal opacity so the dots remain the focus.

Background: `#010408`. Dot radius: 1.2px with 4px shadow blur for the glow.

## Files

```
bioluminescence/
├── index.html       # Complete single-file application
├── social-card.png  # 1200x630 Open Graph image
└── highres.png      # High-resolution version
```

## Tech Stack

Canvas 2D, D3.js v7 (quadtree, projection, data loading), TopoJSON, vanilla JavaScript.

## License

The application code and documentation are available under the [MIT license](LICENSE). Observation datasets and external resources require their own applicable permissions and attribution.

Part of the [data poems collection](https://dr.eamer.dev/datavis/poems/) at dr.eamer.dev.
