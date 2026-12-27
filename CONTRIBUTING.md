# Contributing to OSI Explorer

This is a single-file deliverable (`osi-model.html`). All code, data, and assets live in that one file. To extend the app, edit the file directly and run the test suite (`?test=1`) afterwards.

> **Tip:** Each completed change should be backed up to `backups/phase-NN-name.html` for diffing. The existing backups show the historical evolution.

## File organization

The file is ~14,850 lines. From top to bottom:

| Lines (approximate) | Section |
|---|---|
| 1–63 | `<head>` — meta tags, favicon, manifest, JSON-LD |
| 66–1096 | `<style>` — all CSS, including design tokens, responsive breakpoints, print |
| 1096–1606 | HTML body — canvas, panels, modals, SVG icon sprite |
| 1610–1618 | Inlined Three.js r147, minified — **do not edit** (one ~1 MB line) |
| 1621–2724 | Inlined OrbitControls — **do not edit** |
| 2729–3737 | Inlined postprocessing — CopyShader, LuminosityHighPass, EffectComposer, MaskPass, ShaderPass, RenderPass, UnrealBloomPass — **do not edit** |
| 3740–12922 | Main app script — data tables, pure SVG renderers, then `startJourney()` |
| 12929–14845 | In-page test harness (`?test=1`) |

Within the main app script: data tables and pure renderers sit at module scope (roughly 3760–5200),
and everything else lives inside the single `startJourney(THREE, OrbitControls)` closure.

When adding features, only the **main app script** section needs editing. Regenerate these ranges
rather than trusting them — the table drifts every time the file grows:

```bash
awk 'length($0)<400 && (/^ *<script/ || /^ *<\/script>/) { print NR": "$0 }' osi-model.html
```

**Never `grep` this file without bounding the line range.** Line 1610–1618 holds the whole minified
Three.js bundle on essentially one line, so a bare `grep pattern osi-model.html` dumps ~600 KB.
Slice first: `sed -n '3741,12754p' osi-model.html | grep 'preciseSymbol'`. Stay inside the
`<script>` tags when extracting parseable JavaScript.

### Running the suite headlessly (the CI tier)

```bash
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" \
  --headless=new --no-first-run \
  --user-data-dir="$PWD/.osi-chrome-check" --window-size=800,520 \
  --virtual-time-budget=60000 --dump-dom \
  "http://127.0.0.1:5184/osi-model.html?test=1&gfx=low" > .osi-check.html
```

Start the loopback server first. Use a fresh, disposable project-local profile, not a personal
Chrome profile; the harness tests persistence. Look for `N/M checks` in `.osi-check.html`, then
remove only the profile and output you created.

**Keep the virtual-time budget near 60000.** It is simulated time, not a timeout. Prefer native-GPU
Chrome; SwiftShader has inconsistent timing and is not the validation target for this change.

If rAF does not run reliably, the harness drives the app's own `tick()` through `T.step()` instead.
If you add a check that reads
anything the frame writes — camera pose, grade, light rig, packet position — step frames rather than
sleeping, or it will compare boot values here while passing in a browser.

### Checking your edit before you run anything

A syntax error costs a full software-rendered test run to discover. Catch it in a second instead:

```bash
node - <<'NODE'
const fs = require("fs"), vm = require("vm");
const html = fs.readFileSync("osi-model.html", "utf8");
for (const m of html.matchAll(/<script([^>]*)>([\s\S]*?)<\/script>/g)) {
  if (!/application\/(ld\+)?json/.test(m[1])) new vm.Script(m[2]);
}
console.log("Inline JavaScript parses");
NODE
```

---

## Adding a new scenario

Scenarios live in the `SCENARIOS` object. Each scenario provides per-layer field overrides used by the inspector and captions.

1. Add an entry to `SCENARIOS`:

```js
const SCENARIOS = {
  // ... existing http, dns, video, tls, smtp, doh ...
  ftp: {
    name: "FTP file transfer",
    url: "ftp://files.osi-explorer.local/document.pdf",
    appData: "RETR document.pdf",
    tcpPort: 21,
    fields: {
      7: { Command: "RETR", File: "document.pdf", Mode: "binary" },
      6: { Encoding: "8-bit binary" },
      5: { State: "AUTHENTICATED" },
      4: { Protocol: "TCP", SrcPort: "55321", DstPort: "21", SeqNum: "0x...", Flags: "PSH,ACK" },
      3: { Protocol: "IPv4", SrcIP: "192.168.1.42", DstIP: "203.0.113.5", TTL: "64" },
      2: { Protocol: "Ethernet II", SrcMAC: "...", DstMAC: "...", EtherType: "0x0800" },
      1: { Medium: "Cat6 Twisted Pair", Encoding: "PAM5 (1000BASE-T)", Rate: "1 Gbps" }
    }
  }
};
```

Required keys: `name`, `url`, `appData`, `tcpPort`, `fields` (entries for layers 1–7).

Add a matching key to `LAPTOP_APPS` for the simulated display: `title`, `kind`, `icon` (0–3) and `result`. Supported screen kinds are `web`, `tls`, `mail`, `dns`, `video` and `game`; a new kind also needs a drawing branch in `paintScreen`.

### Making the scenario actually change the journey

`fields` alone only feeds the inspector. Three optional keys decide what the 3D scene, the captions
and the hex dump do — without them a scenario that sends no TLS still gets a TLS shell and a caption
claiming the payload is encrypted.

```js
  gaming: {
    // ... name / url / appData / tcpPort / fields ...

    // Which headers this scenario actually adds. `null` = the layer is traversed but adds nothing:
    // no shell, no bytes in the hex dump, and the pass-through caption instead of the header one.
    // Layers 2, 3 and 4 must never be null — every scenario puts something on the wire.
    stack: { 6: null, 5: null, 4: "UDP", 3: "IP", 2: "ETH" },

    // Names the app uses in prose. `app` replaces "your browser" in the L7 ingest caption.
    narrative: {
      app: "the game client",
      serverLine: "The game server applies your input to the world state.",
      renderLine: "The next frame arrives and the world moves."
    },

    // Optional per-layer copy for the pass-through beats. Omit to use the generic wording.
    passthrough: {
      6: { compose: "No encryption — this scenario trades confidentiality for latency.",
           ingest:  "Nothing to decrypt; the payload was never wrapped." }
    },

    // Which sequence diagrams belong to this scenario. Each key must exist in SEQUENCE_DIAGRAMS,
    // and the first one is what the Handshakes tab opens on.
    handshakes: ["udp"]
  }
```

L5 is always conceptual: no scenario adds a session shell or synthetic session bytes. QUIC must
set L6 to `null` because TLS is integrated into QUIC rather than represented by a separate record.
The video scenario uses HTTP/3. TLS record headers are five bytes.

### Extending the visual story

`visualStory` owns pooled text surfaces, transport tiles, NIC/frame paths, radio
waves, router cutaway and service display. Extend its scenario/service mapping when adding an app.
Derive changes from the current beat and playhead; never schedule storyline timers or create
per-frame geometry/textures. Static painted content must retain its texture version.

`renderProtectedLabels()` draws instructional ink after the scene render. Do not
move protocol text into the bloom/DOF pipeline. Keep `Look` as the sole directed camera owner.
The 35-beat, 44-second timeline is unchanged; router crossings use `transitProgress()` and the
same inverse mapping as timeline landmarks.

Run `visualStory.layout()` after the camera update, including non-drawing test steps. Fit annotations
within `storySafeRect()` and keep transport labels separate from the parts they identify. Never move
the handoff payload off its physical path to fit a label. Device signs use explicit occlusion rays
because the protected pass clears depth; canvas and plane aspect ratios must match.

Under `?test=1`, `__osiTest.visualStory()` returns actual render state for `handoff`, `encryption`,
`transport`, `routing`, `link`, `session`, `service`, `labels`, `packet` and bounded `resources`.
Use `T.setBeat(index, milliseconds); T.step(16.7)`
to inspect deterministic states, not sleeps. Compare storyline motion separately from camera-dependent
annotation layout. Stepped runs include 897 desktop low-tier, 912 high-tier and 900
mobile-profile checks. A visible tab with live frames adds one frame-time check to each.

`makeEnvelope()` builds the hinged net once. `foldEnvelope()` restores the settled shell materials
on each seek. The globe and separated headers use lazy scenes in the existing renderer.
`drawDiagram()` saves and restores output encoding and tone mapping. Keep diagram controls
independent from the lesson playhead and use the scenario's active header order.

### Mobile rendering

Enable a touch-enabled Android preset before loading `?test=1`; resizing a desktop viewport alone
does not select the phone graphics path. Physical-device performance is not established by emulation.

Gate HDR targets and PMREM on `GFX.postprocessing` / `GFX.ibl`. Phones always use direct ACES/sRGB
rendering with a maximum 1.25 pixel ratio, including when `gfx=high` is requested. Keep production
`preserveDrawingBuffer` off; only the test harness needs it for pixel readback.

Phone keycaps share their existing atlas and one geometry buffer. `keyBatch.sync()` updates actual
press positions and emission; do not restore one draw per key. Panel bounds are cached and invalidated
by resizing, drawer transitions, visibility changes and caption updates. Avoid per-frame HUD text writes.

**Adding a sequence diagram:** `from` and `to` are **indices into `lifelines`**, not names.
`renderSequenceDiagram` places an arrow at `PAD + m.from * colW`, so `from: "Client"` multiplies to
`NaN` and every arrow in that diagram silently vanishes. A test now asserts this; it exists because
three diagrams shipped that way.

2. Add a button to `#scenarioBar` in the HTML:

```html
<button data-scn="ftp" role="tab" aria-selected="false">📁 FTP</button>
```

3. Run `?test=1`. The data-integrity sweep will automatically pick up the new scenario and validate every field.

The L3 protocol type (`IPv4` vs `IPv6`) and L4 protocol type (`TCP` vs `UDP` vs `QUIC`) automatically pick the matching `PDU_FIELDS` set — no extra wiring needed.

---

## Adding a quiz question

Quiz questions live in the `QUIZ` array. Categories: `"Beginner"`, `"Intermediate"`, `"Expert"`.

```js
{
  category: "Intermediate",
  q: "Question text here?",
  opts: ["Option A", "Option B", "Option C", "Option D"],
  correct: 2,  // 0-indexed
  explain: "One-line explanation shown after the user answers."
}
```

Notes:
- `opts` must have exactly 4 entries (enforced by tests)
- `correct` must be 0–3
- The explanation is processed through `wrapGlossary()` so any acronyms (TCP, IP, …) get glossary tooltips automatically

---

## Adding a glossary term

Just add an entry to the `GLOSSARY` object:

```js
const GLOSSARY = {
  // ... existing ...
  "SCTP": "Stream Control Transmission Protocol — a reliable, message-oriented transport like a hybrid of TCP and UDP."
};
```

The term is automatically wrapped wherever it appears (word-bounded) in captions, layer descriptions, quiz explanations, etc. Sort order is automatic (longest match wins — so `HTTPS` is matched before `HTTP`).

---

## Adding layer details

Layer-detail modals are populated from `LAYER_DETAILS`. To extend an entry, update the corresponding layer-number key:

```js
const LAYER_DETAILS = {
  4: {
    full: "...",
    history: "...",
    pitfalls: ["...", "..."],
    realWorld: ["...", "..."],
    seeAlso: [3, 5]
  }
};
```

All fields except `full` are optional. `seeAlso` cross-refs render as clickable colored pills that open the linked layer's modal.

---

## Adding a new PDU field structure

PDU layouts live in `PDU_FIELDS`. To add (e.g.) SCTP:

```js
const PDU_FIELDS = {
  // ... existing ethernet, ipv4, ipv6, tcp, udp, tls, session ...
  sctp: [
    { name: "Src Port",  lenBytes: 2, sample: "33421" },
    { name: "Dst Port",  lenBytes: 2, sample: "9999" },
    { name: "VTag",      lenBytes: 4, sample: "0xDEADBEEF" },
    { name: "Checksum",  lenBytes: 4, sample: "0x..." }
  ]
};
```

Then wire it into `pduForLayer()`:

```js
function pduForLayer(layerN, scenario) {
  // ...
  case 4: {
    const p = scenario.fields[4]?.Protocol || "";
    if (/SCTP/i.test(p)) return PDU_FIELDS.sctp;
    if (/UDP|QUIC/i.test(p)) return PDU_FIELDS.udp;
    return PDU_FIELDS.tcp;
  }
}
```

The data-integrity test asserts that the field byte totals match `LAYERS[n].headerBytes`, so update `headerBytes` if needed.

---

## Adding a beat handler / phase

The dispatch table is `beatHandlers`. Each handler receives `(beat, ease, localT)` and reads from closures (rig, scenario, anchors).

To add a new beat kind (e.g. "warmup"):

1. Push beats with `kind: "warmup"` into the timeline (in `buildTimeline()`)
2. Add a handler:

```js
const beatHandlers = {
  // ...
  warmup(beat, ease, localT) {
    rig.setPosition(CLIENT_POS);
    rig.showCore(true, ease, 1);
    // ...
  }
};
```

3. Update the test harness's "valid kinds" array if you want it strictly enforced:

```js
const validKinds = ["compose","emit","transit_out","transit_back","ingest","process","render","reset","warmup"];
```

---

## Running tests

```
open "http://localhost:8765/osi-model.html?test=1&gfx=low"
```
Serve the file first. The harness fetches its own source, so it requires HTTP; normal use does not.

A pass/fail report appears in place. The test count must not drop. Any new feature should add a corresponding test.

---

## Style & conventions

- **No external dependencies.** Period. If you need a new library, inline it.
- **Single file.** No build step, no bundler, no transpiler.
- **ES2017+ permitted** (the file already uses arrow fns, async/await, optional chaining, template literals).
- **JSDoc on public-ish functions.** Use `// @ts-check`-friendly annotations.
- **CSS custom properties** for shared values (`--space-*`, `--radius-*`, layer colors).
- **Respect `prefers-reduced-motion`** in any new animation.
- **Every interactive control** needs an accessible name (text or `aria-label`).
- **No service workers, no analytics, no fonts/CSS/JS from third parties.**
- **No GLSL ES 3.00 reserved words as identifiers** (`active`, `input`, `output`, `filter`, `sample`,
  `common`, `partition`, …). WebGL2 rejects the whole program and its mesh silently never draws;
  `Render: every shader program compiled and linked` catches it.
- **Hide faded-out transparent meshes** (`visible = false`) or set `depthWrite: false`. three.js
  transparent materials still write depth, so an opacity-0 mesh punches a hole in glows behind it.
- **One horizon colour:** the floor's far dissolve, the fog and the backdrop all use `HORIZON_HEX`.

---

## Compliance reminders

This project ships into a finance environment. Any change that adds:
- An external network request at runtime
- A third-party script, font, or stylesheet
- A service worker
- Analytics / telemetry / beacons
- A `localStorage` / `cookie` write that isn't user-initiated

— is **out of scope** and must be removed before merging.
