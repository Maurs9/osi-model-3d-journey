# OSI Model — Interactive 3D Journey

A self-contained, single-file web application that teaches the 7 layers of the OSI model by animating a simulated packet's round trip from a client laptop, across the internet, to a server, and back. For HTTP, the returning response "renders" **this same page** inside an in-browser overlay, a self-referential loop. Other scenarios show their result in the matching app on the laptop.

Built with vanilla HTML + CSS + JavaScript. Three.js r147 and OrbitControls are inlined. **No build step, no npm, no service workers, no telemetry, no third-party fonts, no runtime CDN.** One file. Works offline on desktop via `file://`, including from an air-gapped USB stick. On phones, use a served HTTP or HTTPS page.

---

## Quick start

**Option A — open the file directly (works fully offline):**
```
open osi-model.html
```
Three.js, OrbitControls, the bloom pipeline, the favicon, and the web app manifest are all inlined — no CDN or network is contacted at runtime.

**Option B — serve it locally:**
```
cd <path-to-this-folder>
python3 -m http.server 8765
```
then visit `http://localhost:8765/osi-model.html`.

The HTML file is the only thing you need to ship; everything is inlined.

### Phones and tablets

Open the served page in a full Chrome or Brave tab, not an attachment or file-manager preview.
Those previews may block JavaScript or WebGL. A phone's `localhost` refers to the phone, not your
computer; use the actual address of the server hosting the file.

Phones automatically use lighter 3D rendering while retaining the apps, protocol animations and
touch controls. Desktop HDR effects are disabled on phones, even if a shared URL contains
`gfx=high`. If WebGL cannot start, the page offers the seven-layer static summary instead.

---

## Deploy

This is a single static HTML file with no external runtime dependencies. Drop it anywhere a web server can serve files:

| Target | Steps |
|---|---|
| **Local file (desktop)** | Double-click `osi-model.html`. Opens via `file://`; 3D requires WebGL |
| **Intranet web server** | Copy `osi-model.html` into the document root. Configure MIME type `text/html` (default) |
| **GitHub Pages** | Push the repo. Settings → Pages → Source = `main` / root. Visit `https://<user>.github.io/<repo>/osi-model.html` |
| **Netlify drop** | Drag the file (or folder) onto [netlify.com/drop](https://app.netlify.com/drop). Single-file sites are supported |
| **Vercel** | `vercel --prod` from the folder. No `vercel.json` needed |
| **AWS S3 + CloudFront** | Upload to S3 bucket configured as a static site. Set default object to `osi-model.html`. CloudFront for HTTPS/CDN |
| **Confluence attachment** | Some enterprise wikis allow HTML attachments — useful for internal training material |
| **Air-gapped USB** | Copy the file to a USB stick. Open from `file://`. Fully self-contained |

**No service worker** — by design, for finance-environment review. The page is offline-capable purely through its single-file nature.
**No telemetry, no analytics, no third-party fonts** — every byte is local. Inspect with DevTools Network tab to confirm zero requests.

---

## Exploring the 3D views

Open **Views** below the app bar. Choose **Journey** to resume the automatic camera.

| View | What to try |
|---|---|
| Cinematic | Hide the toolbar and side panels for a presentation. Press `F` to toggle. |
| X-Ray | Select Laptop, Router or Server to see the network controller, routing board or compute module. CPU and RAM readings are simulated. |
| Follow Packet | Track the payload as it gains headers. Use **Jump to link** to start the transit shot. |
| First Person | Use **Jump to link** to ride the signal along the cable. Other phases keep their teaching shots. |
| Exploded View | Select a layer to see the header size and field names for the current scenario. Try comparing HTTPS over TCP with video over QUIC. |
| Globe | Scrub the route from New York to Bucharest and switch between London and Lisbon. Both routes and the night map are illustrative. |

The two diagrams suspend the lesson while open. Press Escape or **Back to journey** to return
to the same point. With reduced motion enabled, transit cameras hold a wide shot and the globe
waits for input.

---

## Features at a glance

### Visualization
- **Full 3D scene** — laptop, home router, "internet" cloud cluster, server rack
- **Working laptop display** — a desktop opens a scenario-specific app at Layer 7: browser, mail, resolver, video player, secure browser or game. The app stays open through encapsulation and shows the returning result. Opening follows playback; Learn, Explore and reduced-motion views show the app immediately.
- **Detailed laptop hardware** — reflections on the display, synchronized key presses, trackpad, hinges, speaker vents, webcam and a latched network plug. Screen textures update only when their visible state changes.
- **App → packet → app handoff** — a payload leaves the actual laptop display, enters the packet, and returns through the display before the app shows its result.
- **Access-link signals** — copper voltage pulses, fiber light pulses or Wi-Fi radio waves follow the scenario. The Wi-Fi access hop has no cable; other internet links remain an abstraction with unspecified media.
- **Faceted packet** — a binary core and up to four transparent shells, each folding from six connected faces. Protocol pills, instructional text and device displays render after bloom, depth-of-field and chromatic effects.
- **Readable annotations** — transport labels remain separated as parts reassemble; screen-aware placement avoids the inspector and playback controls on desktop and phone. Rack text keeps its physical aspect ratio.
- **Mobile graphics budget** — no HDR compositor, environment prefiltering, transmission or shadows; capped pixel ratio and batched animated keycaps reduce GPU work. The desktop rendering profile is retained.
- **Visible protocol transformations** — illustrative plaintext/bytes at L6; numbered TCP parts, ACK and reassembly at L4; independent UDP datagrams; reliable encrypted QUIC streams over UDP.
- **Physical router cutaway** — reads the scenario's destination IP, selects WAN or LAN, illuminates the chosen trace and lets the packet traverse it in both directions.
- **Service-specific rack display** — receives the request, processes it, produces a response and hands it back. Numbered bays have separate power, traffic and activity lights. Fans accelerate during processing.
- **UnrealBloomPass postprocessing** — atmosphere and emissive edges glow without washing out instructional labels.
- **Per-layer rim lighting** — device edges tint to the current layer's color; the floor's sheen stays neutral
- **Camera shake** on phase transitions (respects reduced-motion)
- **Particle trail** behind the bit-pulse during transit
- **Stage floor** — a light pool under the devices, an anti-aliased grid that fades before it can shimmer, and a seamless dissolve into the horizon
- **Signal cable and internet constellation** — a shaded cable carries the scenario's signal from laptop to server; the internet is glowing router nodes joined by curved links with traveling light pulses
- **Starfield** and drifting dust, drawn as round points
- **One camera arbiter** — holds on apps and transformations, frames both router crossings, flies through the cloud and dollies on the payoff. Portrait framing retains the subject; `C` hands the camera back.
- **Depth-of-field** from a half-resolution depth prepass, racking focus onto each shot's subject
- **Exposure, key light, vignette, grain and fog follow the act** — the server-thinking beat is a
  long lens in the dark; the payoff opens up warm
- **Frame-rate independent motion** — exponential damping, so the journey feels the same at 30, 60
  and 120 Hz
- **Brushed-metal chassis** from a procedural roughness map, LED diffuser halos, device signs that
  fade as the camera closes in

### Educational content
- **7 scenarios** — HTTPS page load · DNS lookup · Video stream (QUIC) · TLS 1.3 secure channel · SMTP email · DNS-over-HTTPS · Online game (UDP)
- **PDU header structures** — Ethernet (14B), IPv4 (20B), IPv6 (40B), TCP (20B), UDP (8B), TLS record header (5B). QUIC uses the UDP header view; its own packet framing is not a complete wire encoding.
- **Honest conversation context** — L5 is conceptual application/transport state, not an invented session header. Plain DNS and gaming add no encryption; QUIC integrates TLS rather than adding a separate TLS record.
- **Per-field byte highlighting** — hover a header field → see its bytes light up in the hex dump
- **43-term inline glossary** — dotted-underlined acronyms in captions reveal definitions on hover
- **Layer detail modals** — extended description, history, common pitfalls, real-world examples, "see also" cross-refs
- **30-question quiz** across 3 difficulty levels (Beginner 9 · Intermediate 12 · Expert 9) + "All Mixed" mode, with 7 of them tied to the Learn-mode lessons
- **Quiz progress** persisted in `localStorage`; per-category best-score tracking

### Interaction
- **Scrubbable timeline** — click/drag the progress bar
- **Speed presets** — ½× · 1× · 2× · 5× with reverse-direction toggle
- **Auto-pause** at layer boundaries (educator mode)
- **Bookmarks** — save current scenario+beat with optional label; persist; jump-back
- **URL hash state** — `#scn=dns&beat=10&pause=1&view=2` is restored on reload; shareable
- **Share button** — copies current URL with state to clipboard
- **Toast notifications** — non-blocking floating messages
- **Camera presets** — Cinematic / Top-down / Side / Hero, cyclable
- **Cinematic auto-follow** — the camera tracks the packet's side during compose/ingest
- **OrbitControls** — drag to rotate · scroll to zoom · right-drag to pan · click any device to focus
- **Hover tooltips** on every 3D device. Hovering a shell highlights its layer in the nav.
- **TCP/IP comparison toggle** — collapses the sidebar to the 4-layer TCP/IP view
- **Packet-loss simulation** — visual flash + "retransmit #N" counter when toggled

### Accessibility
- **Text-only mode** — hides the 3D canvas, shows a screen-reader-friendly text view that mirrors the current beat
- **WCAG AA contrast** across all UI panels
- **Color-blind safe** — every layer is identified by text + glyph, not just color (e.g. hex view has "L4 TCP" labels)
- **Focus trap** in every modal · returns focus to trigger on close
- **`aria-live`** narration on phase change (not per-frame)
- **`prefers-reduced-motion`** honored — disables auto-rotate, camera shake, cable scroll, cloud drift
- **Full keyboard control** — every action has a shortcut (see below)
- **Print stylesheet** — `Cmd/Ctrl+P` produces a clean 7-layer cheat sheet

### Compliance & shipping
- **Single file** — `osi-model.html` is the entire deliverable
- **Zero runtime network requests** — verified by tests
- **No service worker, no analytics, no cookies** (except quiz/bookmark localStorage, opt-in)
- **MIT-licensed dependencies only** (Three.js, OrbitControls, postprocessing examples)
- **JSON-LD structured data** for SEO
- **Open Graph + Twitter Card** meta tags
- **Inline SVG favicon + Apple touch icon + web app manifest** (PWA-installable without a service worker)
- **922 desktop low-tier / 937 high-tier / 925 mobile-profile assertions** with stepped frames (a visible tab adds one live frame-time check) in an in-page harness, triggered by `?test=1`; the high tier adds depth/DOF checks.

---

## What's in the scene

| Element | What it represents |
|---|---|
| Laptop (left) | The client. Where Layer 7 (your browser) composes the request. |
| Home router | Operates at Layer 3 — reads the IP header and chooses the next hop. |
| Internet cloud | Abstraction for the public mesh of routers between you and the server. |
| Server rack (right) | The matching web, DNS, mail, game, video or TLS service receives, processes and responds. |
| Cable + flow dots / radio waves | Scenario-specific client access medium; the rest of the network is abstracted. |
| Colored shells around the packet | Actual scenario wrappers: TLS where separate, TCP/UDP/QUIC, IP, Ethernet. L5 adds no shell or bytes. |

---

## How a loop plays

| Phase | What happens |
|---|---|
| **A · Compose at client** | App payload enters the packet; scenario-specific encryption, conversation context, transport splitting, IP addressing and local-link framing lead to the signal |
| **B · Onto the link** | The signal leaves the client over the scenario's access medium |
| **C · Across the internet** | The signal passes through the router and abstracted internet cloud |
| **D · Ingest at server** | Network headers peel away before the app receives the payload |
| **E · Server processes** | The selected rack service processes the request and produces its response |
| **F · Compose at server** | Same as Phase A but at the server end |
| **G · Response inbound** | Pulse travels back |
| **H · Ingest at client** | Headers peel, reliable data reassembles, protected data decrypts, and the payload enters the app |
| **I · Application result** | The app shows its result; HTTP also opens this same page (via `#embedded` mode) |
| **J · Reset** | Overlay fades, loop returns to Phase A |

One loop is ~44 seconds at 1× speed.

Encryption bytes, transport offsets and routing traces are teaching illustrations, not cryptography,
packet captures or a complete network simulator. MAC addresses describe a local hop, not an
end-to-end route; remote-hop MAC values are explicitly unspecified. Wi-Fi uses 802.11 framing;
the Ethernet view is an abstraction for those access-link scenarios.

---

## Keyboard shortcuts

| Key | Action |
|---|---|
| `Space` | Play / pause |
| `←` / `→` | Step one beat back / forward |
| `R` | Restart from Phase A |
| `1` – `7` | Jump to that layer's compose step |
| `V` | Cycle camera view (Cinematic / Top-down / Side / Hero / Laptop / Router / Server) |
| `C` | Cinematic camera on / off (it is ON by default) |
| `D` | Diagrams & insights |
| `S` | Security-per-layer overlay |
| `G` | Sandbox — TTL / MTU / TCP window |
| `F` | Theater mode (hide the interface) |
| `⌘K` / `Ctrl+K` | Command palette |
| `M` | Toggle OSI ↔ TCP/IP model in the sidebar |
| `I` | Toggle packet-loss simulation |
| `T` | Toggle text-only mode (a11y) |
| `B` | Open bookmarks |
| `Q` | Open quiz |
| `?` | Open keyboard / help guide |
| `Esc` | Close any open modal / overlay |

The camera also responds to mouse / touch:
- Drag to orbit
- Scroll to zoom
- Right-drag to pan
- Click any device to focus the camera on it

---

## Running the test harness

Open the page with `?test=1` in the URL:
```
http://localhost:8765/osi-model.html?test=1
```

Chromium with SwiftShader and stepped frames passed **922/922 desktop low-tier, 937/937
high-tier and 925/925 mobile-profile assertions**. A visible tab with live
`requestAnimationFrame` adds one frame-time assertion to each. Coverage includes:
- Initial state & control wiring (~30)
- Data integrity (every scenario × every layer, ~120)
- State machine (every beat kind, boundary wraps, ~30)
- ARIA & accessibility (~30)
- Cross-feature interactions (~10)
- Persistence (URL hash + localStorage)
- Performance baseline (avg frame time)
- WebGL visual sanity (canvas pixel readback)
- Deploy / meta-tag presence
- Camera arbiter, shot list and per-phase look table
- Depth-buffer census — what actually reaches the depth prepass, not just that it is wired
- Visual-story behavior — all seven protocols/apps, spatial handoffs, encryption and reassembly,
  routing ports/IPs, NIC framing, medium shaders/radio geometry, service activity, L5 honesty,
  replay/seek, paused texture uploads, reduced motion and bounded resource pools
- Camera modes, folding and unfolding, diagram navigation, route selection and playhead preservation
- Mobile graphics budgets, batched keyboard geometry and cached HUD/layout updates
- Shader health — every program compiles and links, the cable's signal shader is live, and floor,
  fog and sky share one horizon colour

Add `&gfx=low` to run the low tier, which is what CI uses. That run drives the app's own frame loop
through `T.step()`, because headless Chrome under `--virtual-time-budget` never fires
`requestAnimationFrame` — without it every check that reads per-frame state silently compares boot
values.

Use native-GPU Chrome for timing checks; software SwiftShader runs have shown inconsistent timing.
Tests need HTTP because the harness fetches its own source. Desktop use also works on `file://`.

Mobile checks use an Android user agent, touch input, a 390×844 viewport and DPR 3. Separate
4× CPU-throttled probes cover production boot, blocked storage, WebGL 1 without HDR, unavailable
WebGL, touch playback/orbit and orientation changes. These use a desktop GPU; physical-phone
Chrome/Brave performance and iOS compatibility still require on-device confirmation.

Renders a pass/fail report as a fullscreen overlay. Useful before any deploy. Zero external dependencies — uses only browser-native APIs.

---

## Architecture

`osi-model.html` is organized top-to-bottom as:

1. **`<head>`** — meta tags (OG, Twitter, Apple PWA, color-scheme), inline SVG favicon, inline base64 manifest, JSON-LD structured data
2. **`<style>`** — design tokens (`--space-*`, `--radius-*`, `--z-*`, layer colors), all panels, responsive breakpoints, print stylesheet, `prefers-reduced-motion` rules
3. **HTML body** — canvas, drawer scrim, all panels (HUD, layer nav, packet inspector, controls, scenario bar), modals (welcome, help, quiz, layer-detail, bookmarks, browser overlay)
4. **Inlined Three.js r147 UMD** (~594 KB) — defines `window.THREE`
5. **Inlined OrbitControls r147** (~26 KB) — attaches `THREE.OrbitControls`
6. **Inlined postprocessing libs** — CopyShader, LuminosityHighPassShader, EffectComposer, MaskPass, ShaderPass, RenderPass, UnrealBloomPass (~26 KB)
7. **Main app script (non-module)**:
   - JSDoc typedefs for `Layer`, `Scenario`, `Beat`, `QuizQuestion`, `PduField`
   - Data: `LAYERS`, `SCENARIOS`, `PDU_FIELDS`, `TCPIP_LAYERS`, `GLOSSARY`, `LAYER_DETAILS`, `QUIZ`, `QUIZ_CATEGORIES`
   - `main()` entry — detects `#embedded` and starts the journey
   - `startJourney()` — the meat:
     - Renderer + EffectComposer + UnrealBloomPass setup
     - Scene composition (devices, cable shader, packet rig, stars)
     - `PacketRig` class — wraps core, halo, label, light, shells, bit-pulse, trail
     - `visualStory` controller — pooled handoff/protocol/device visuals derived from scenario, beat
       and playhead; `__osiTest.visualStory()` reports their actual state under `?test=1`
     - `renderProtectedLabels()` — a final sRGB layer for instructional text and display textures
     - Phase dispatch table (`beatHandlers`) — one handler per beat kind
     - Timeline builder, HUD updates, inspector updates, layer nav builder
     - URL-state persistence (hash) + localStorage (bookmarks + quiz progress)
     - Toast system, modal trap-focus, drawer toggles, keyboard handlers
     - RAF loop via `renderer.setAnimationLoop`
8. **Test harness `<script>`** — activates only when `?test=1` is present.

Key data structures: each scenario provides a per-layer `fields` object (TCP ports, IPs, MAC addresses, etc.) that drives the inspector. The `TIMELINE` array is built dynamically from the layer list and current scenario.

---

## Embedded mode

When the URL hash is `#embedded`, the app skips Three.js initialization entirely and renders a static, scroll-friendly summary of all 7 layers. This is what the browser-window overlay loads at the end of each loop — it's the "page rendered" content. The same content is promoted by the print stylesheet to a printable cheat sheet.

---

## Compliance notes

- No external runtime requests of any kind — verified by automated test (`script[src]` count = 0)
- No service workers
- No telemetry, analytics, or beacons
- No third-party fonts (system font stack only)
- No cookies; `localStorage` used only for quiz progress + bookmarks, both user-initiated
- All licenses MIT — Three.js, OrbitControls, postprocessing examples
- `Referrer-Policy: no-referrer` meta tag prevents URL leakage to embedded iframe

---

## Contributing

See `CONTRIBUTING.md` for instructions on adding scenarios, layers, quiz questions, or glossary terms.

---

## Changelog

See `CHANGELOG.md` for a per-phase summary of changes. The `backups/` folder contains a snapshot after each completed phase, for diffing and rollback.

---

## Project status

Single-file app with mobile-safe 3D rendering, a higher-quality desktop profile and a no-WebGL summary.
