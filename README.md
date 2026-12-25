# Hot / Cold 

A single-file, mobile-friendly GPS treasure-hunt game. Pick a secret spot, share a link, and let players find it using only a distance readout, a color that shifts from cold blue to hot red, and beeps that speed up as they get closer, like a Geiger counter for hidden treasure.

No build step, no dependencies, no backend. Just one HTML file.

## Play it

```
https://kedidie.github.io/Hotcold/hot-cold.html?lat=<LAT>&lon=<LON>
```

Then press **Start**, allow location access, and start walking.

## URL parameters

| Parameter | Aliases | Description |
|-----------|---------|-------------|
| `lat` | `latitude` | Target latitude (−90 to 90) |
| `lon` | `lng`, `longitude` | Target longitude (−180 to 180) |

Both are required. If they're missing or invalid, the page shows an example URL to help you.

**Tip:** to get coordinates for a spot, long-press it in Google Maps and copy the numbers that appear.
