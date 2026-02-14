# BIOLUMINESCENCE

43,060 glowing organisms mapped across the world's oceans, 1872-2025. Pan and zoom through ocean regions to see where glowing plankton, jellyfish, and other light-emitting marine life have been spotted over 150+ years.

## Features

- **43,060 observations**: OBIS (Ocean Biodiversity Information System) data
- **Historical range**: 1872-2025
- **Interactive map**: Pan, zoom with mouse/touch
- **Particle glow effect**: Organisms pulse with bioluminescent light
- **Geographic clustering**: Reveals biodiversity hotspots
- **Filter controls**: Adjust visibility and density

## Technical Stack

- **Canvas API**: Hardware-accelerated particle rendering
- **Vanilla JavaScript**: No frameworks
- **Inter font**: Clean sans-serif typography
- **Custom projection**: Equirectangular map projection

## Files

- `index.html` - Complete single-file application (27KB)
- `social-card.png` - Open Graph image (366KB)
- `highres.png` - High-resolution social card (689KB)

## Data Format

Embedded coordinate array (lat/lon pairs):
```javascript
[[lat1, lon1], [lat2, lon2], ...]
```

## Local Development

```bash
python3 -m http.server 8000
# Visit http://localhost:8000
```

## Data Source

Ocean Biodiversity Information System (OBIS)
https://obis.org/

Filter: Organisms with bioluminescence traits, global ocean coverage.

## Author

Luke Steuber
https://lukesteuber.com
