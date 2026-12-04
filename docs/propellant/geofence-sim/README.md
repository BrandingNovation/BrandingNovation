# Propellant — Geofence Campaign Simulator (prototype)

Runnable sales-demo web app: plan a circular geofence on a map and see live **estimate** impressions, reach, and visits from budget + placeholder DEFAULTS.

**Truth mode:** Every number is an estimate from documented placeholder formulas. Not Propellant proprietary rates. Calibrate later.

## Files

| Path | Role |
|------|------|
| `index.html` | Self-contained app (HTML + CSS + JS). Leaflet + OSM via CDN. |
| `README.md` | How to open and demo |

## How to run

### Preferred (static server — map tiles + address search work reliably)

From this folder:

```bash
cd docs/propellant/geofence-sim
python3 -m http.server 8765
```

Open: [http://127.0.0.1:8765/](http://127.0.0.1:8765/)

Any trivial static server is fine (`npx serve`, etc.).

### file://

You can open `index.html` directly in a browser. **Calculations and the map UI still work.** OpenStreetMap tile requests and Nominatim address search often fail under `file://` because of browser CORS / referrer policy — use the static server for a full map demo.

## Demo script (≈2 minutes)

1. Open the app; Atlanta **Buckhead / Lenox Square** sample loads with a 3 mi fence.
2. Point at the map circle: “This is the planned fence — not live tracking.”
3. Change **Budget** or **Radius** — headline numbers and the circle update live.
4. Expand **Assumption constants** to show `impressions_per_dollar`, `frequency`, `visit_rate` (labeled DEFAULTS).
5. Optional: search another address, or type lat/lng + city label.

## DEFAULTS (calibrate later)

| Constant | Default | Role in formula |
|----------|---------|-----------------|
| `impressions_per_dollar` | `40` | `impressions ≈ budget × impressions_per_dollar` |
| `frequency` | `3.5` | `reach ≈ impressions ÷ frequency` |
| `visit_rate` | `0.015` | `estimated visits ≈ reach × visit_rate` |

These are illustrative placeholders (roughly a mid-teens–$25 CPM-style band for demos). Replace after Propellant sign-off.

## Atlanta sample inputs → outputs

| Input | Value |
|-------|-------|
| Location label | Buckhead, Atlanta, GA |
| Address hint | Lenox Square, Atlanta, GA |
| Lat / Lng | `33.8467` / `-84.3725` |
| Radius | `3` miles |
| Duration | `30` days |
| Budget | `$5,000` |

With DEFAULTS above:

| Output | Formula | Result |
|--------|---------|--------|
| Impressions | `5000 × 40` | **200,000** |
| Reach | `200000 ÷ 3.5` | **≈ 57,143** |
| Estimated visits | `57143 × 0.015` | **≈ 857** |

Duration is shown on the pitch chrome for planning context; MVP formulas above are budget-driven (radius drives map geometry).

## Notes

- No backend, no secrets, no login.
- Address search uses public Nominatim (rate-limited; be polite in demos).
- Spec reference (concept only): `../geofence-campaign-sim-spec.md`
