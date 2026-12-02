# Construction Timelapse

A **4D / 5D construction-monitoring digital twin**, built end-to-end on the
**[ArcGIS Maps SDK for JavaScript 5.1](https://developers.arcgis.com/javascript/)**, with two
demo projects you can switch between from the top bar:

- **Vertical — *Meridian Tower***, a high-rise building. It streams an **IFC-authored building
  model published as Esri I3S**, plays its construction sequence back over time, audits it
  **live against a buildingSMART IDS**, tracks real as-built progress in both schedule (4D) and
  cost (5D), and overlays **live environmental sensors** from ArcGIS Velocity.
- **Linear — *Marina Bay East Elevated Roadway***, a 1.5 km viaduct in Singapore built from two
  work fronts. Its 4D sequence, as-built status, 5D financials and AIA pay application are all
  summed live from each element's own schedule, progress and cost fields.

> **openBIM at the core** — the model is **IFC → I3S**, validated against a **buildingSMART
> IDS 1.0** specification in the browser, and findings export to **BCF 2.1**. IFC in, IDS
> checked, BCF out.

**Customer guide: [IFC and ArcGIS construction timelapse workflows](docs/ifc-schedule-workflows.md).**
Follow one installation activity from a planner's schedule to IFC components, a field-reported
progress view, a JavaScript dashboard, and a repeatable P6 XML refresh.
The [technical workflow slides (PDF)](docs/tracking-construction-with-arcgis-technical-workflows.pdf)
are also available in the app under **Resources → Source & documentation**.

## Vertical and linear projects

The **Vertical | Linear** switch in the top bar reopens the current view (planned sequencing or
simulated progress) for the other project; links are shareable (`?project=linear`). Each project
is a block in `js/config.js` — scenes, layer labels and colours, phases, explode zones, 5D inputs
and feature flags — and every module reads the active one.

| | Vertical — Meridian Tower | Linear — Marina Bay East Elevated Roadway |
| --- | --- | --- |
| Model | IFC building classes (`IfcSlab`, `IfcColumn`, `IfcWall`…) | IFC 4.3 infrastructure classes (`IfcPile`, `IfcBearing`, `IfcCourse`…) |
| 4D dashboard | Trades staggered floor-by-floor | Each system's real build curve, read from its `Sched_StartDate` statistics |
| Click an element | Trade, planned date and phase | The element's own name, dates, phase, chainage and work front |
| Exploded view | Podium, mid-rise and top lifted apart (`BldgLevel`) | Foundations → piers → bearings → girders → deck → finishes (`Sched_Category`) |
| Camera orbit | Play orbits the tower; **Spin** on the progress view | Off — the sequencing view opens on the whole 1.5 km corridor (fitted beside the dashboard at the authored angle) and the progress view on the deck at Ch ~400, looking along the viaduct to its bend; Reset returns to each |
| Playback | 45 s sweep | 20 s sweep; the complete model loads behind the loading screen first, and the map steps forward only once each step has drawn, so no element appears late or out of order |
| Progress (4D) | Configured 60% target vs. late `CStatus` buckets | Planned / installed / overdue summed from `Prog_*` fields |
| Financials (5D) + AIA report | Configured contract figures (USD) | Summed live from `Fin_*` fields (SGD), one G703 line per system |
| IDS audit, IoT sensors, AI Site Analyst, Presentation Mode | ✓ | Not yet — hidden on this project |

**Basemap.** The roadway's WebScenes are authored on **Google Photorealistic 3D** tiles with a 3D
mask (a `replace` modification that flattens the mesh along the alignment). Google only streams
to a signed-in ArcGIS user whose organization enables that basemap for the site, so visitors get
a dark basemap styled like the tower's (Dark Gray Canvas, 3D labels, glass context buildings) and
are never asked to sign in. The **Photorealistic 3D** button in the right-hand stack (or
`?basemap=photoreal`) signs in through the app's OAuth client and swaps the authored basemap
back in, mask included; the exploded view is switched off while it's on, because the mesh then
acts as the ground. The Google key comes from **the organization of the account that signs in**
(not necessarily the one that owns the scenes), so that organization must allow the basemap in
custom apps — an administrator opens **Organization › Settings › Map**, turns on **Allow members
to use Google Photorealistic 3D basemap** and **Allow use in ArcGIS Enterprise and custom
applications**, and adds exactly `https://dchantlos.github.io/` (the site address, without the
`/construction-timelapse/` path) under **Add allowed referrers**. Otherwise Google refuses the
tiles (*Error loading root tile*): the app stays on the dark basemap and its message names the
signed-in organization, quotes Google's reason and lists the setting to change (reload after the
change). The OAuth client's redirect URIs must also include `oauth-callback.html`.

## The openBIM data lifecycle

This app is a working slice of the **openBIM data lifecycle**: author the building in **IFC**,
declare the requirements in **IDS**, **check** the model against them, and round-trip the findings
as **BCF** so they flow back into authoring — then the loop repeats.

<p align="center">
  <img src="assets/openbim-data-lifecycle.jpg" alt="OpenBIM Data Lifecycle — a continuous loop: IFC (upload BIM models) to IDS (upload IDS file) to IFC vs IDS (run checking) to BCF (communicate issues) and back to IFC" width="820">
</p>

| openBIM stage | How **Construction Timelapse** supports it |
| --- | --- |
| **IFC** — author and publish | The tower is authored in IFC (one federated class per building system) and published as Esri **I3S Scene Layers**, streamed straight into a 3D WebScene. |
| **IDS** — define requirements | A buildingSMART **IDS 1.0** file (`ids/construction-timelapse.ids`) is fetched and parsed in the browser. |
| **Run checking** — validate | The published model is audited **live** against the IDS using the I3S per-attribute statistics, scoring every requirement **pass / partial / fail** — failing elements recoloured red down to the individual `GlobalId`. |
| **BCF** — communicate | Findings export to **BCF 2.1** (`.bcfzip`), carrying the issues back into any BCF-aware authoring tool. |
| ↻ **loop** | Resolved issues feed back into the IFC model and the cycle runs again. |

## Highlights

### IFC → I3S building model
The tower was authored in **IFC**, with each building system kept as its own federated IFC
class — `IfcSlab`, `IfcColumn`, `IfcBeam`, `IfcWall`, `IfcPlate`, `IfcRoof`, `IfcCurtainWall` —
and published as Esri **I3S Scene Layers**. The SDK streams that cached I3S straight into a 3D
WebScene, so a full BIM model renders in the browser with no server round-trip and no plugin.

### buildingSMART IDS model audit
An **IDS 1.0** file (`ids/construction-timelapse.ids`) is fetched and parsed in the browser,
then the published scene is audited **live** against it using the I3S precomputed per-attribute
statistics (the same public, CORS-enabled resource the analytics read). Every requirement facet
is scored **pass / partial / fail** against the real element data:

- **Entity & identity** — IFC entity applicability, `GlobalId`, `Name`
- **Predefined type** and **classification** (AssemblyCode / OmniClass)
- **4D scheduling** properties — scheduled phase, planned start / finish, construction status
- **Performance** — fire rating, load-bearing, external, thermal transmittance (U-value)

Expand any specification for a per-layer breakdown; click a spec or layer to **isolate and frame**
the affected geometry in 3D. Failing elements are recoloured red down to the individual `GlobalId`
(via a `UniqueValueRenderer`), compliant ones grey.

### BCF 2.1 export
Audit findings export to a **BCF 2.1** `.bcfzip` (BIM Collaboration Format) with a ghost-highlight
viewer — closing the openBIM loop so issues carry straight back into any BCF-aware authoring tool.

### Planned 4D sequencing (timelapse)
A single **Play** button drives the construction timeline with a smooth, framerate-independent
camera orbit. A headless `TimeSlider` advances time-aware scene layers so the building assembles
slab-by-slab through structure, walls, envelope, roofing and finishes. A live HUD shows
**% complete**, current phase, active-layer count and elapsed / remaining days. Type a date or a
phrase into the **assistant** ("Nov 1 2025", "60%", "halfway", "completion") to jump to that moment.

### Real construction status — 4D schedule + 5D cost
The **as-built** view colour-codes every element by real construction status (installed vs.
due-soon vs. upcoming).

- **Schedule (4D)** — scheduled target vs. effective progress, days behind, overdue count and a
  full status breakdown, filterable by building layer.
- **Financials (5D)** — budget expended, cost-to-date, estimate at completion, **CPI / SPI**
  earned-value health, the current billing draw and open financial risks. Recolour the model
  through cost **lenses** (Budget vs. Actual, current billing cycle, financial risk zones) and
  drill into delay-penalty, delayed-component and change-order risk cards synced to the geometry.
- **AIA report** — generate a formal **AIA G702 / G703** Application for Payment from the live
  figures, exportable to CSV / PDF.
- **Site photos (Linear Progress only)** — opens the [Singapore oriented imagery layer](https://www.arcgis.com/home/item.html?id=97766919c9ef47c89f2ed9ff00af2dba).
  Choose a photo or click a camera stop to see its image and viewing cone. At Station F, **Next**
  turns from P17 to P18 without moving the scene camera. Switch back to Schedule or Financials
  to return to your prior viewpoint. The field photos are real; their roadway placements are
  illustrative and do not affect reported progress.
  Expand **AI photo analysis** for a precomputed field description and objects in the work area.
  **Show construction boxes** highlights features such as pier columns, temporary supports and
  excavators, not surrounding apartments or road traffic. It displays the upright source photo so each label stays aligned with its
  pixels. Use **Expand photos** to present the current image with larger labels.
  **Prev / Next** (or the arrow keys) browse without leaving presentation view;
  **Esc** returns to the map. **Return to oriented photo** resumes the native viewer. See the
  [local analysis workflow](docs/site-photos/README.md) to process new attachments.

### Live environmental sensors (ArcGIS Velocity)
Real-time **noise, dust, gas and wind** feeds stream in over **ArcGIS Velocity** stream services
and render as small emissive spheres lit by the SDK's WebScene **Glow**, with a gentle breathing
pulse. Click any sensor for a live glass popup; a summary panel and a full site-overview dashboard
track every reading, including a gas **"which gases to watch"** breakdown that names the elevated
drivers.

### AI Site Analyst — live IoT → schedule & cost (ArcGIS AI, beta)
A custom **ArcGIS AI assistant** ([ArcGIS AI components](https://developers.arcgis.com/javascript/latest/references/arcgis-ai-components/), beta) on `progress.html` that reasons over the live Velocity feeds and ties them to the 4D / 5D dashboard. Ask about crane-wind and gas safety, whole-day trends, safe lift windows, or the **business impact** — how wind stand-downs and gas evacuations have driven the schedule delay and cost, every figure in **USD matching the Financials tab**. Built as a custom agent (`LLMAgent` + `FunctionTool` + Zod) in a self-contained Vite sub-project — see [`ai/README.md`](ai/README.md).

### Experience
Custom hit-test tooltips, a sectioned help guide on every screen, an SDK slice / cut-plane tool,
an **exploded view** that springs the tower's podium, mid-rise and top apart (and back), and
one-touch camera spin, over a dark, high-contrast theme (WCAG-tuned). The welcome modal ("title
banner") is parked: it only opens with `?welcome` (see `js/welcome.js`).

## Views

| Page | View |
| --- | --- |
| `index.html` | Planned construction sequencing (4D timelapse) + IDS audit |
| `progress.html` | Real construction status (4D schedule + 5D cost) + live sensors |
| `report.html` | AIA G702 / G703 Application for Payment |

These views work on computers and tablets, including iPads. Phones show a “Please open on a
tablet or computer” notice with the current link instead of loading the app or requesting
ArcGIS data. A narrow desktop window or iPad Split View does not trigger the notice.

Every page opens the vertical project by default. URL options:

| Option | Effect |
| --- | --- |
| `?project=linear` | Open the Marina Bay East Elevated Roadway instead of Meridian Tower |
| `?basemap=photoreal` | Linear project: start on the Google Photorealistic 3D basemap if already signed in |
| `?clean` | Hide the floating buttons for clean screenshots |
| `?welcome` | Show the (parked) welcome modal |
| `?present` | Vertical project: start the narrated Presentation Mode |

## Built on the ArcGIS Maps SDK for JavaScript 5.1

The whole app is written directly against the
**[ArcGIS Maps SDK for JavaScript 5.1](https://developers.arcgis.com/javascript/)**, loaded as ES
modules from the CDN via an import map — no build step, no framework. It leans on the SDK's 5.x 3D
stack throughout:

- **`WebScene` + `SceneView`** — the 3D digital twin, camera control and cinematic orbit (`view.goTo`)
- **I3S `SceneLayer`s** — the IFC-derived building model streamed as cached 3D object layers
- **Headless `TimeSlider` + time-aware layers** — the 4D construction sequence
- **`esriRequest` against the I3S per-attribute statistics** — the live IDS audit and progress
  analytics, with no server round-trip
- **`UniqueValueRenderer` / `SimpleRenderer` + `MeshSymbol3D`** — recolouring elements by IDS
  pass / fail and construction status, down to individual `GlobalId`s
- **3D object sphere symbols with emissive material + WebScene `Glow`** — the glowing Velocity
  sensor orbs
- **`view.hitTest` + layer-view `highlight`** — click-to-inspect popups and tooltips
- **Slice (cut-plane) analysis** — look straight inside the model
- **Exploded view** — per-zone `SceneLayer` clones (`definitionExpression` on `BldgLevel`) lifted
  with animated `relative-to-ground` elevation offsets, over a flattened build pad (a custom
  `BaseElevationLayer` wrapping the scene's terrain) so every lifted element stays aligned

### Also uses

- **buildingSMART openBIM** — IFC, IDS 1.0, BCF 2.1
- **ArcGIS Velocity** — real-time sensor stream services
- **ArcGIS AI components** (beta) — the custom AI Site Analyst agent (see `ai/`)
- Vanilla JavaScript (ES modules), HTML and CSS

## Run locally

ES modules must be served over HTTP (not opened from `file://`). Any static server works:

```bash
# Python 3
python -m http.server 5533
```

Then open <http://localhost:5533/index.html> (or
<http://localhost:5533/index.html?project=linear> for the roadway).

## Project structure

```
construction-timelapse/
├─ index.html                      Planned 4D sequencing + IDS audit
├─ progress.html                   Real status (4D) + 5D cost + live sensors
├─ report.html                     AIA G702/G703 Application for Payment
├─ oauth-callback.html             Popup OAuth relay (AI Site Analyst · Photorealistic 3D sign-in)
├─ css/styles.css                  Design tokens + UI theme + ArcGIS widget overrides
├─ ids/construction-timelapse.ids  buildingSMART IDS 1.0 specification
├─ docs/velocity/                  ArcGIS Velocity feed data + generator
├─ assets/                         Logos + diagrams
├─ ai/                             AI Site Analyst — custom ArcGIS AI agent (Vite sub-project · see ai/README.md)
├─ assistant/                      Built AI assistant bundle (generated by ai/ · committed for Pages)
└─ js/
   ├─ app.js · scene.js · config.js             Boot · WebScene/SceneView · projects + configuration
   ├─ project-switch.js · basemap.js            Vertical | Linear switch · public / Photorealistic basemap
   ├─ cinematic.js · spin.js                    Timeline playback · camera orbit
   ├─ dashboard.js · layers.js · slice.js       Planned HUD · layer isolation · cut-plane
   ├─ explode.js                                Exploded view · flattened build pad
   ├─ interaction.js · visibility.js            Hit-test tooltips · ghosting
   ├─ assistant.js · help.js · help-content.js  Natural-language jump · help guide
   ├─ ids.js · audit.js                         IDS parse · live model audit
   ├─ bcfExport.js · bcfViewer.js               BCF 2.1 export · ghost-highlight viewer
   ├─ progress*.js · progress-stats.js          Real-status dashboard · 5D financials · cost lenses
   ├─ velocity.js · velocity-live.js · progress-sensors.js   Velocity sensors · glowing orbs · panels
   └─ ai-bridge.js · site-conditions-widget.js  window.CT3D bridge · AI Site Analyst launcher
```

## openBIM & credits

Built with the ArcGIS Maps SDK for JavaScript. Interoperability follows **buildingSMART** openBIM
standards — **IFC**, **IDS** and **BCF**. Esri and ArcGIS are trademarks of Esri; buildingSMART,
IFC, IDS and BCF are trademarks of buildingSMART International. Figures shown are illustrative
demo data.
