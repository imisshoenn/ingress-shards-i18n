# Ingress Shards Map

**Replay Ingress Shard events in 2D or 3D, one jump at a time.**

[![Live App](https://img.shields.io/badge/live_app-shards.ingress.observer-0ea5e9?style=flat-square&logo=googlechrome&logoColor=white)](https://shards.ingress.observer/)
[![Latest release](https://img.shields.io/github/v/release/imisshoenn/ingress-shards-i18n?style=flat-square)](https://github.com/imisshoenn/ingress-shards-i18n/releases/latest)
[![React & MUI](https://img.shields.io/badge/React_19_·_MUI_9-007fff?style=flat-square&logo=mui&logoColor=white)](https://mui.com)
[![Leaflet & CesiumJS](https://img.shields.io/badge/Leaflet_·_CesiumJS-199900?style=flat-square&logo=leaflet&logoColor=white)](https://cesium.com)
[![Cloudflare Pages](https://img.shields.io/badge/Cloudflare-Pages-f38020?style=flat-square&logo=cloudflarepages&logoColor=white)](https://shards.ingress.observer/)
[![License: MITNC-1.0](https://img.shields.io/badge/license-MITNC--1.0-22c55e?style=flat-square)](LICENSE)

[Replay Helsinki](https://shards.ingress.observer/#/2026-apollo/helsinki) to follow a single wave, or explore the [year in review](https://shards.ingress.observer/review/2026/).

![Helsinki in 2D with the second wave selected and faction scores alongside the map](docs/assets/site-wave-2d.jpg)

## Follow one link

1. Open the Helsinki example or search for a site in the [season overview](docs/assets/series-overview-2d.jpg).
2. Pick a wave. The map filters the routes while the score table keeps all waves visible for comparison.
3. Press **Play**. Slow the replay to 0.5× or speed it up to 4×. Turn on looping to compare repeated jumps, or use the link filter to follow just one connection.
4. Switch to **3D** for a different view of the same city. Zoom out to return to the [season globe](docs/assets/series-overview-3d.jpg).

![Curved links between Helsinki portals in the 3D city view](docs/assets/site-terrain-3d.jpg)

Playback controls appear only when the current selection contains animated routes. The map uses historical exports, so an empty view can also mean that no jumps were recorded for that wave.

## Read the results

**Portal colour** follows the most recent relevant event, either the spawn alignment or the link used for the last jump. A portal can start neutral. Despawn alignment appears in its history without repainting the map.

**Distance** uses the Haversine formula with a mean Earth radius of 6,371 km. **Season points** come from published results. Adding up the Shards or links in one city will not reproduce a season score.

## Run a copy

For a prebuilt release, extract the map ZIP and serve the directory containing `index.html`. For an archive with a top-level `dist/` directory, run `python3 -m http.server 8000 --directory dist` and open [localhost:8000](http://localhost:8000/). The app is static. Basemap and terrain providers still require network access.

For development, use Node.js LTS and [uv](https://docs.astral.sh/uv/). From the repository root:

```sh
npm ci
uv run --with-requirements requirements.txt npm start
```

The first start runs the Python geocoder, processes the event exports, validates them and computes statistics. Webpack then starts the local server. Run the data preparation step before type-checking a clean checkout.

## Contribute an event

| Change | File or directory |
| --- | --- |
| Register a season and its sites | [Series metadata](conf/series_metadata.json) |
| Describe ornaments, targets and event mechanics | [Event blueprints](conf/event_blueprints.json) |
| Supply event exports | A directory under [data](data/) named after the series ID |
| Record published season points | [Series results](conf/series_results.json) |

Keep the [export prefixes](src/js/constants.ts) `shard-jump-times`, `ornamented-portals` and `target-portals` and the original JSON extension. The processor matches the site and date, then merges jump files by fragment ID. Check [date handling](docs/date-handling.md) when an event crosses midnight.

For results, keep scoring programmes separate. Record the source URL, status and update date, then use `displayScore` to select the contributing programmes.

```sh
uv run --with-requirements requirements.txt npm run validate
npm run typecheck
npm test
```

Validation rebuilds `gen/` and `dist/`. Inspect [the reports](docs/validation-and-reporting.md) in `gen/reports/` before submitting data. Make corrections in the source exports or configuration so they survive the next build.

## Maintain the map

The [React interface](src/js/ui/react/) and [map renderers](src/js/ui/map/) share the event data. Keep 2D movement on one animation loop. In Cesium, request another frame after changing the scene. Run `npm run test:3d` after geometry or terrain changes, then try the nearest and farthest zoom levels in a browser.

- **Build settings.** See [.secrets.example](.secrets.example). Without `CESIUM_ION_TOKEN`, 3D uses the WGS84 ellipsoid. Use a browser-safe, restricted token for World Terrain. `CARTO_API_KEY` applies to vector styles. Set `PUBLIC_PATH` for a custom base path and `SITE_URL` for canonical links.
- **Publishing.** Cloudflare Pages builds `master` with `python -m pip install --prefer-binary -r requirements.txt && npm run build` and serves `dist/`. The [release workflow](.github/workflows/release.yml) publishes ZIP archives.
- **Upstream changes.** The [daily sync](.github/workflows/sync-upstream.yml) merges passing updates from the original project. Review the `upstream-sync` pull request when automatic integration fails. Changes to workflow files require a suitably scoped `SYNC_TOKEN`.

[Published metadata](https://shards.ingress.observer/public/conf/series_metadata.json) · [Blueprints](https://shards.ingress.observer/public/conf/event_blueprints.json) · [Results](https://shards.ingress.observer/public/conf/series_results.json) · [Geocodes](https://shards.ingress.observer/public/conf/series_geocode.json) · [Version](https://shards.ingress.observer/public/conf/version.json)

## Credits and licence

This fork builds on [Ingress Shards](https://github.com/ingress-shards/ingress-shards.github.io) by [Yeggstry](https://github.com/Yeggstry) and [Nick Young](https://github.com/neon-ninja). Upstream code retains its [MIT licence](LICENSE-MIT). Original changes by the fork maintainer are covered by [MIT + NO CLAUDE](LICENSE).

The 3D view draws inspiration from [iitc-next](https://github.com/homanw104/iitc-next). [Liquid Glass UI](src/js/ui/react/liquid-glass/LICENSE) retains its MIT licence and UI SDK its Apache-2.0 licence. Alternate faction symbols adapted from [cr0ybot/ingress-logos](https://github.com/cr0ybot/ingress-logos) use [CC BY-NC-SA 3.0](https://creativecommons.org/licenses/by-nc-sa/3.0/). Ingress names and marks belong to their respective owners.
