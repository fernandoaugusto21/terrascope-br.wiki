# Changelog

The Windows builds of terrascope-br (terrascope.exe with the plugin), newest first. Each version lists the pull
requests merged since the previous one, in the core (fernandoaugusto21/Terrascope) and in the plugin. A version
`0.N.M` is a hotfix of `0.N`. The same notes are on each [release](https://github.com/fernandoaugusto21/terrascope-br/releases).

Install the newest build with Scoop:

    scoop install https://github.com/fernandoaugusto21/terrascope-br/releases/latest/download/terrascope-br.json

| Version | Date (UTC) | Release |
|---|---|---|
| [0.9.2](#092) | 2026-11-22 23:26 | [windows-381ce16-brb856f47](https://github.com/fernandoaugusto21/terrascope-br/releases/tag/windows-381ce16-brb856f47) |
| [0.9.1](#091) | 2026-11-22 23:12 | [windows-381ce16-br7508632](https://github.com/fernandoaugusto21/terrascope-br/releases/tag/windows-381ce16-br7508632) |
| [0.9](#09) | 2026-11-22 22:47 | [windows-381ce16-brf53ddb1](https://github.com/fernandoaugusto21/terrascope-br/releases/tag/windows-381ce16-brf53ddb1) |
| [0.8](#08) | 2026-11-22 22:35 | [windows-3c7fb1e-br9355164](https://github.com/fernandoaugusto21/terrascope-br/releases/tag/windows-3c7fb1e-br9355164) |
| [0.7](#07) | 2026-11-22 22:21 | [windows-9cd0749-bre917726](https://github.com/fernandoaugusto21/terrascope-br/releases/tag/windows-9cd0749-bre917726) |
| [0.6](#06) | 2026-11-22 21:48 | [windows-9cd0749-br25a773a](https://github.com/fernandoaugusto21/terrascope-br/releases/tag/windows-9cd0749-br25a773a) |
| [0.5](#05) | 2026-11-22 21:28 | [windows-9cd0749-bref5c1cb](https://github.com/fernandoaugusto21/terrascope-br/releases/tag/windows-9cd0749-bref5c1cb) |
| [0.4](#04) | 2026-11-22 18:14 | [windows-179e900-br3804d9c](https://github.com/fernandoaugusto21/terrascope-br/releases/tag/windows-179e900-br3804d9c) |
| [0.3](#03) | 2026-11-22 18:06 | [windows-179e900-br930998f](https://github.com/fernandoaugusto21/terrascope-br/releases/tag/windows-179e900-br930998f) |
| [0.2](#02) | 2026-11-22 05:53 | [windows-cbe6c83-brf27ef28](https://github.com/fernandoaugusto21/terrascope-br/releases/tag/windows-cbe6c83-brf27ef28) |

## 0.9.2

2026-11-22 23:26 UTC · Chuva Online radar at the detail of the core's weather radar · [release](https://github.com/fernandoaugusto21/terrascope-br/releases/tag/windows-381ce16-brb856f47)

#### terrascope-br (plugin)

- **Chuva Online radar at the detail of the core's weather radar** ([#30](https://github.com/fernandoaugusto21/terrascope-br/pull/30))
  The Chuva Online frames looked coarse and noisy next to the site's own image and to the core's WEATHER tab: each terminal cell took the colour of the one frame pixel at its centre. A cell covers about 10 x 10 pixels at the zoom of the city, so most were skipped (speckle), and a cell had one reading where the core draws two.

## 0.9.1

2026-11-22 23:12 UTC · Hotfix 0.9.1: short fetch errors in the legend, hotfix numbering and changelog notes · [release](https://github.com/fernandoaugusto21/terrascope-br/releases/tag/windows-381ce16-br7508632)

#### terrascope-br (plugin)

- **Hotfix 0.9.1: short fetch errors in the legend, hotfix numbering and changelog notes** ([#29](https://github.com/fernandoaugusto21/terrascope-br/pull/29))
  Short reasons for failed fetches in the legend, patch numbers for hotfix builds (0.9 -> 0.9.1), and the changelog of each build's pull requests as its release notes.

## 0.9

2026-11-22 22:47 UTC · LayerRender.line_layers: braille lines in several colours in one layer's turn + Road network: the 39 municipalities of… · [release](https://github.com/fernandoaugusto21/terrascope-br/releases/tag/windows-381ce16-brf53ddb1)

#### Terrascope (core)

- **LayerRender.line_layers: braille lines in several colours in one layer's turn** ([#26](https://github.com/fernandoaugusto21/Terrascope/pull/26))
  A layer's braille `lines` have one colour, and markers are drawn after every layer's lines. A layer that needs lines in several colours (a road network with one colour per class) had to use one marker per cell, which put it above every outline drawn by the layers listed after it.

#### terrascope-br (plugin)

- **Road network: the 39 municipalities of the RMSP, drawn under the IBGE outlines** ([#28](https://github.com/fernandoaugusto21/terrascope-br/pull/28))
  **Area.** The generator keeps the roads with a node inside one of the 39 municipalities of the Região Metropolitana de São Paulo (`--area rmsp`, the default; `RMSP_CODES`, checked against the IBGE localities API), from the IBGE municipal mesh of SP (downloaded, or `--municipalities FILE`). The municipalities are rasterised on a 0.0005° grid (about 55 m) with the even-odd rule over every ring (neighbours' shared borders count twice, which keeps each inside); the extract is read in the box around them plus 0.01°, which also covers the south of the RMSP that the old box cut (-24.0643 against�

---

terrascope.exe with this plugin; the tag names the core and plugin commits it was built from.
Install the newest build: `scoop install https://github.com/fernandoaugusto21/terrascope-br/releases/latest/download/terrascope-br.json`

## 0.8

2026-11-22 22:35 UTC · Basemap key: only what the tab draws + Slider play / pause button + Chuva Online radar: play / pause button · [release](https://github.com/fernandoaugusto21/terrascope-br/releases/tag/windows-3c7fb1e-br9355164)

#### Terrascope (core)

- **Basemap key: only what the tab draws** ([#24](https://github.com/fernandoaugusto21/Terrascope/pull/24))
  On a tab other than MAP, the basemap key showed the PROVINCES switch (province borders are only drawn on MAP, so it changed nothing) and, on a tab with `place_names: false`, the capital and city colours of names that are not drawn. On a plugin's BRASIL tab that was a seven-line block with nothing on the map to explain.
- **Slider play / pause button** ([#25](https://github.com/fernandoaugusto21/Terrascope/pull/25))
  A layer's time slider can have a play / pause button: a `SliderSpec` with `playing` set (False = paused, True = playing) gets ▶ (�� while playing) one cell after the caption field, before the scale bar's slot, so the label and the track do not move. The mouse on the button or the space key (`keys.slider_play`, listed by `--list-keys`) calls the new `Layer.toggle_slider_play()`; nothing happens for a slider without the button. Glyphs: `ui.slider_play` / `ui.slider_pause` (�� , not ‖: Cascadia Mono has no ‖).

#### terrascope-br (plugin)

- **Chuva Online radar: play / pause button** ([#27](https://github.com/fernandoaugusto21/terrascope-br/pull/27))
  With the core's slider play button (fernandoaugusto21/Terrascope#25, SliderSpec.playing), the Chuva Online radar slider shows ▶ after its caption; the button or the space key plays the loop and �� pauses it.

---

terrascope.exe with this plugin; the tag names the core and plugin commits it was built from.
Install the newest build: `scoop install https://github.com/fernandoaugusto21/terrascope-br/releases/latest/download/terrascope-br.json`

## 0.7

2026-11-22 22:21 UTC · Faster map frames: CGE/INMET area fill and road drawing vectorised · [release](https://github.com/fernandoaugusto21/terrascope-br/releases/tag/windows-9cd0749-bre917726)

#### terrascope-br (plugin)

- **Faster map frames: CGE/INMET area fill and road drawing vectorised** ([#26](https://github.com/fernandoaugusto21/terrascope-br/pull/26))
  Measured in the running application (BRASIL tab, 130x45, São Paulo, pans and zooms 64 to 729, live data), per pan or zoom step:

---

terrascope.exe with this plugin; the tag names the core and plugin commits it was built from.
Install the newest build: `scoop install https://github.com/fernandoaugusto21/terrascope-br/releases/latest/download/terrascope-br.json`

## 0.6

2026-11-22 21:48 UTC · br_viario: OpenStreetMap road network layer for the BRASIL tab · [release](https://github.com/fernandoaugusto21/terrascope-br/releases/tag/windows-9cd0749-br25a773a)

#### terrascope-br (plugin)

- **br_viario: OpenStreetMap road network layer for the BRASIL tab** ([#25](https://github.com/fernandoaugusto21/terrascope-br/pull/25))
  ## What

---

terrascope.exe with this plugin; the tag names the core and plugin commits it was built from.
Install the newest build: `scoop install https://github.com/fernandoaugusto21/terrascope-br/releases/latest/download/terrascope-br.json`

## 0.5

2026-11-22 21:28 UTC · Add Brazilian Portuguese README · [release](https://github.com/fernandoaugusto21/terrascope-br/releases/tag/windows-9cd0749-bref5c1cb)

#### Terrascope (core)

- **Add Brazilian Portuguese README** ([#23](https://github.com/fernandoaugusto21/Terrascope/pull/23))
  Adds `README.pt-BR.md`, a Brazilian Portuguese translation of `README.md` (all sections), and a language switch line at the top of both files.

#### terrascope-br (plugin)

- **Add Brazilian Portuguese README** ([#24](https://github.com/fernandoaugusto21/terrascope-br/pull/24))
  Adds `README.pt-BR.md`, a Brazilian Portuguese translation of `README.md` (all sections), and a language switch line at the top of both files.

---

terrascope.exe with this plugin; the tag names the core and plugin commits it was built from.
Install the newest build: `scoop install https://github.com/fernandoaugusto21/terrascope-br/releases/latest/download/terrascope-br.json`

## 0.4

2026-11-22 18:14 UTC · Release names: 0.N (merged pull requests) · [release](https://github.com/fernandoaugusto21/terrascope-br/releases/tag/windows-179e900-br3804d9c)

#### terrascope-br (plugin)

- **Release names: 0.N (merged pull requests)** ([#23](https://github.com/fernandoaugusto21/terrascope-br/pull/23))
  ## Change Windows build releases follow the name given by hand to the 0.2 release, \`0.2 (Windows Support + .br plugin)\`: - **number:** the highest \`0.<N>\` among the earlier releases, plus one (0.1 when there is none); - **summary:** the titles of the pull requests merged in the core and in this repository since the last release, joined with " + ", cut to 120 characters (\`rebuild\` when there are none).

---

terrascope.exe with this plugin; the tag names the core and plugin commits it was built from.
Install the newest build: `scoop install https://github.com/fernandoaugusto21/terrascope-br/releases/latest/download/terrascope-br.json`

## 0.3

2026-11-22 18:06 UTC · Side panel: size the info box for the selected layer + CGE regions: names, flood points, station and forecast · [release](https://github.com/fernandoaugusto21/terrascope-br/releases/tag/windows-179e900-br930998f)

#### Terrascope (core)

- **Side panel: size the info box for the selected layer** ([#22](https://github.com/fernandoaugusto21/Terrascope/pull/22))
  ## Problem With a vertical (side) panel, the weather layer sizes the info box from its own \`info_rows()\`. When the info box shows another layer's selection (an INMET warning, a plugin layer's region), the owner has nothing selected, so the box stayed three rows high (borders only) and the selection could not be read.

#### terrascope-br (plugin)

- **CGE regions: names, flood points, station and forecast** ([#22](https://github.com/fernandoaugusto21/terrascope-br/pull/22))
  ## Change (layer \`br_inundation_cge\`) - **Names** of the 32 subprefeituras (the CGE's own spelling, GeoSampa's as fallback) from zoom 128, at a point inside each region, biggest first, none covering another. Clicking a name selects the region. - **Flood points of the day:** \`alagamentos.jsp\` is read with the states (every 5 min). The CGE lists points by region (zone, region, then each point: active or not, passable or not, time, street, direction, reference) and gives no position, so a region with active points gets \`≈<n>\` after its name (a mark alone below zoom 128): red when one is�

---

terrascope.exe with this plugin; the tag names the core and plugin commits it was built from.
Install the newest build: `scoop install https://github.com/fernandoaugusto21/terrascope-br/releases/latest/download/terrascope-br.json`

## 0.2

2026-11-22 05:53 UTC · Windows Support + .br plugin · [release](https://github.com/fernandoaugusto21/terrascope-br/releases/tag/windows-cbe6c83-brf27ef28)

The first numbered release: the Windows build of the core (Windows support) with the plugin.
