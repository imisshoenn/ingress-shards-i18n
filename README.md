<p align="center">
  <img src="docs/assets/logo.png" width="96" alt="Ingress Shards Map">
</p>

<h1 align="center">Ingress Shards Map</h1>

<p align="center">
  Replay Ingress Shard events in 2D or 3D and follow each jump between portals.
</p>

<p align="center">
  <a href="https://shards.ingress.observer/"><img src="https://img.shields.io/website?url=https%3A%2F%2Fshards.ingress.observer%2F&amp;label=site&amp;up_message=live&amp;down_message=offline&amp;style=flat-square" alt="Website status for shards.ingress.observer"></a>
  <a href="https://github.com/imisshoenn/ingress-shards-i18n/releases/latest"><img src="https://img.shields.io/github/v/release/imisshoenn/ingress-shards-i18n?style=flat-square&amp;label=release" alt="Latest GitHub release"></a>
  <a href="https://github.com/imisshoenn/ingress-shards-i18n/actions/workflows/release.yml"><img src="https://img.shields.io/github/actions/workflow/status/imisshoenn/ingress-shards-i18n/release.yml?branch=master&amp;style=flat-square&amp;label=workflow" alt="GitHub Actions workflow on master"></a>
  <a href="#follow-a-shard-through-helsinki"><img src="https://img.shields.io/badge/maps-2D%20%2B%203D-1565c0?style=flat-square" alt="maps 2D + 3D"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MITNC--1.0-40754c?style=flat-square" alt="license MITNC-1.0"></a>
</p>

<p align="center">
  <a href="https://imisshoenn.com/projects/ingress-shards-map/#demo">Follow Shard 47</a> &nbsp;·&nbsp;
  <a href="https://shards.ingress.observer/">Explore seasons</a> &nbsp;·&nbsp;
  <a href="https://shards.ingress.observer/#/2026-apollo/helsinki">Replay Helsinki</a> &nbsp;·&nbsp;
  <a href="https://shards.ingress.observer/review/2026/">2026 in review</a> &nbsp;·&nbsp;
  <a href="https://github.com/imisshoenn/ingress-shards-i18n/releases/latest">Downloads</a>
</p>

<p align="center">
  <img src="docs/assets/site-wave-2d.jpg" width="850" alt="Helsinki in 2D with wave two selected and faction scores visible">
</p>

## Follow a Shard through Helsinki

1. Open [Helsinki](https://shards.ingress.observer/#/2026-apollo/helsinki) and select the second wave to match the screenshot above.
2. Compare the highlighted routes with the score table. The table keeps all waves visible even as the map filters the jumps.
3. Press **Play**. Slow the replay to 0.5× or speed it up to 4×. Turn on looping to compare repeated jumps, or use the link filter to follow just one connection.
4. Switch to **3D** for a different view of the same city. Zoom out to return to the season globe.

<p align="center">
  <img src="docs/assets/site-terrain-3d.jpg" width="820" alt="Curved links between Helsinki portals in the 3D city view">
</p>

To replay another city, search for it in the season overview.

Playback controls appear only when the current selection contains animated routes. The map uses historical exports, so an empty view can also mean that no jumps were recorded for that wave.

## Read the results

**Portal colour** follows the most recent relevant event, either the spawn alignment or the link used for the last jump. A portal can start neutral. Despawn alignment appears in its history without repainting the map.

**Distance** uses the Haversine formula with a mean Earth radius of 6,371 km.

**Season points** come from published results. Adding up the Shards or links in one city will not reproduce a season score.

<details>
<summary>More screenshots · Season map and globe</summary>

<p align="center">
  <img src="docs/assets/series-overview-2d.jpg" width="820" alt="Season overview on the 2D map">
</p>

<p align="center">
  <img src="docs/assets/series-overview-3d.jpg" width="820" alt="Event sites on the 3D season globe">
</p>

</details>

## Run a copy

Use a [release ZIP](https://github.com/imisshoenn/ingress-shards-i18n/releases/latest) to explore the map locally. Build from source to change the interface or add event data.

### Preview a release

For a prebuilt release, extract the map ZIP and serve the directory containing `index.html`. For an archive with a top-level `dist/` directory, run `python3 -m http.server 8000 --directory dist` and open [localhost:8000](http://localhost:8000/).

The app is static. Basemap and terrain providers still require network access.

### Build from source

Use Node.js LTS and [uv](https://docs.astral.sh/uv/). Run these commands from the repository root.

```sh
npm ci
uv run --with-requirements requirements.txt npm start
```

On first launch, the app runs the Python geocoder, processes the event exports, validates them and computes statistics. Webpack then starts the local server.

Run the data preparation step before type-checking a clean checkout.

<details>
<summary>Add an event and validate the results</summary>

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

</details>

<details>
<summary>Map rendering, publishing and upstream changes</summary>

## Maintain the map

The [React interface](src/js/ui/react/) and [map renderers](src/js/ui/map/) share the event data. Keep 2D movement on one animation loop. In Cesium, request another frame after changing the scene.

Run `npm run test:3d` after geometry or terrain changes, then try the nearest and farthest zoom levels in a browser.

- **Build settings.** See [.secrets.example](.secrets.example). Without `CESIUM_ION_TOKEN`, 3D uses the WGS84 ellipsoid. Use a browser-safe, restricted token for World Terrain. `CARTO_API_KEY` applies to vector styles. Set `PUBLIC_PATH` for a custom base path and `SITE_URL` for canonical links.
- **Publishing.** Cloudflare Pages builds `master` with `python -m pip install --prefer-binary -r requirements.txt && npm run build` and serves `dist/`. The [release workflow](.github/workflows/release.yml) publishes ZIP archives.
- **Upstream changes.** The [daily sync](.github/workflows/sync-upstream.yml) merges passing updates from the original project. Review the `upstream-sync` pull request when automatic integration fails. Changes to workflow files require a suitably scoped `SYNC_TOKEN`.

[Published metadata](https://shards.ingress.observer/public/conf/series_metadata.json) · [Blueprints](https://shards.ingress.observer/public/conf/event_blueprints.json) · [Results](https://shards.ingress.observer/public/conf/series_results.json) · [Geocodes](https://shards.ingress.observer/public/conf/series_geocode.json) · [Version](https://shards.ingress.observer/public/conf/version.json)

</details>

## Credits and licence

This fork builds on [Ingress Shards](https://github.com/ingress-shards/ingress-shards.github.io) by [Yeggstry](https://github.com/Yeggstry) and [Nick Young](https://github.com/neon-ninja). Upstream code retains its [MIT licence](LICENSE-MIT). Original changes by the fork maintainer are covered by [MIT + NO CLAUDE](LICENSE).

The 3D view draws inspiration from [iitc-next](https://github.com/homanw104/iitc-next). [Liquid Glass UI](src/js/ui/react/liquid-glass/LICENSE) retains its MIT licence and UI SDK its Apache-2.0 licence.

Alternate faction symbols adapted from [cr0ybot/ingress-logos](https://github.com/cr0ybot/ingress-logos) use [CC BY-NC-SA 3.0](https://creativecommons.org/licenses/by-nc-sa/3.0/). Ingress names and marks belong to their respective owners.
