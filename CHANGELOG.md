# Changelog

All notable changes per build phase. Each phase ships a working snapshot to `backups/phase-NN-name.html`.

---

## Device cutaways, visual modes and networking accuracy

- Update scenario metadata, transport diagrams, inspector fields and return traffic.
- Correct DNS reply lengths, IPv4 fragment boundaries and TTL handling at the proxy.

- Connect screen typing, key lights, NIC traces, router port selection and rack activity to playback.
- Fold and unfold packet headers on five hinges. Display the active scenario's fields and byte counts in Exploded View.
- Add X-Ray, Follow Packet and First Person to the Views menu alongside Journey and Cinematic.
- Add a self-contained night globe with two selectable example routes. Diagrams preserve the lesson position.
- Extend the in-page tests for the hardware, camera, diagrams and reduced-motion behavior.

---

## Phase 38 — Graphics, step 1: world, signal and sky

- Fix the network cable: its `active` uniform is a GLSL ES 3.00 reserved word, so on every WebGL2
  browser the shader failed to compile and the router → internet → server run never drew. Renamed
  `uActive`. The tube now shades from the view angle: dark body, cool rim, signal in the core.
- Replace the floor plane and GridHelper with one patched standard material: a stage light pool under
  the devices, an anti-aliased two-scale grid that fades before it can moiré, and a dissolve into
  `HORIZON_HEX`, shared with the fog and backdrop. The floor's far-edge seam is gone.
- Stop the per-layer rim light flooding the floor: its direct specular is desaturated and scaled on
  the floor only. The layer tint stays on device edges.
- Rebuild the internet constellation: smooth nodes with halos, curved screen-space ribbon links (GL
  lines are one device pixel wide) and a camera-facing atmosphere. The back-face sphere it replaces
  cut a dark ellipse into the floor. A glow pool anchors the constellation to the stage.
- Draw round stars and dust motes; unmapped Points rasterised as squares.
- Invisible trail spheres no longer write depth; they punched a dark disc into the glows beneath the
  constellation. Idle flow dots stay hidden under reduced motion, as under full motion.
- Add shader-health and shared-horizon checks (`T.shaders()`, `T.horizon()`). The shader checks fail
  on the previous cable shader.
- Validation, native-GPU headless Chrome with stepped frames: 871/871 low-tier, 886/886 high-tier,
  874/874 mobile-profile (baseline 868/883 low/high). All 11 scripts parse; no shader errors.
  Snapshots: `backups/phase-38-pre-graphics.html` (before), `backups/phase-38-world-signal.html`.

---

## Phase 37 — Mobile startup and performance

- Show a working static-summary fallback when WebGL creation fails instead of leaving a blank scene.
- Use direct rendering on phones; omit HDR effect targets, PMREM, shadows and transmission, even for
  shared `gfx=high` links. Check HDR capability on other devices before allocating those effects.
- Release the production drawing buffer after presentation. Preserve it only for test pixel readback.
- Batch 53 printed keycaps into one draw while retaining their press and light animation.
- Cache panel bounds and unchanged HUD values; suppress keyboard-only onboarding on phones.
- Retain desktop styling, vendor code and the networking visual story.
- Validation: 869/869 desktop low-tier, 884/884 high-tier and 872/872 mobile-profile checks.
  Android/touch/DPR-3 probes with 4× CPU throttling cover normal and production boot, blocked storage,
  WebGL 1 without HDR, rejected WebGL, forced-high links, touch orbit/playback and rotation.
  The sampled transport scene uses 60 draws/frame instead of 126; stable panel reads fall from three
  per frame to zero. These are desktop-GPU measurements, not physical Chrome/Brave phone certification.
- Snapshot: `backups/phase-37-mobile-performance.html`.

---

## Visual networking story

- Preserve LIGHTWAVE, the existing layout, laptop apps and the 35-beat / 44-second timeline.
- Correct the runtime white-core reset; use dark facets and restrained edge emission. Draw
  protocol labels and laptop/rack displays after bloom, DOF and chromatic grading.
- Move request/response payloads between actual displays/services and the packet. Display the
  app result only when returning data reaches the screen.
- Show illustrative encryption/decryption, TCP splitting/ACK/reassembly, independent UDP
  datagrams and reliable encrypted QUIC streams. Correct video to HTTP/3 and TLS headers to 5 B.
- Expose the router's routing trace, destination IP and selected WAN/LAN port on both crossings.
  Show local NIC MAC framing and scenario-specific copper, fiber or wireless access signals.
  Wi-Fi uses 802.11; remote media and MAC values remain explicitly unspecified.
- Integrate service-specific processing and response production into the rack. Its LEDs and
  fans follow processing state instead of random activity.
- Hold instructional camera shots, preserve manual handoff, and widen portrait framing.
- Fit annotations around the inspector and playback controls; separate transport labels with
  leaders, preserve rack-text proportions, and protect device signs from blur without losing occlusion.
- Replace the synthetic L5 shell/bytes with conceptual application/transport conversation state.
- Reuse bounded geometry/material/texture pools; derive story state from scenario and playhead.
  Add text-only/print equivalents and read-only `__osiTest.visualStory()` diagnostics.
- Validation: 865 / 865 low-tier and 880 / 880 high-tier assertions passed in native-GPU Chrome.
  Confirmed 23 desktop/phone/reduced-motion scenes plus pause, seek and Learn-mode behavior.
  All 11 JavaScript blocks parse; no external requests or uncaught exceptions. Original interface,
  CSS and nine vendor blocks are unchanged. Snapshot: `backups/phase-36-network-story.html`.
  These are illustrative teaching effects, not cryptography or physical-device certification.

---

## Laptop apps and hardware detail

- Preserve the original interface and scene identity; enrich the laptop with an upright screen, printed keyboard, trackpad, hinges, speaker vents and webcam lens.
- Open a scenario-specific app at Layer 7, keep it visible during transport and show its returning result. Synchronize opening with the playhead; skip it in Learn, Explore and reduced-motion views.
- Place the packet beside the laptop so it does not obscure the display. Repaint screen textures only when their content changes.
- Keep the self-referential page overlay for HTTP only; other scenarios retain their own app outcome.
- Add behavioral coverage for all seven apps, pause, seeking, reduced motion, guided entry and loop reset.

---

## Phase 34 — "Audit": what the tests were not testing

Phase 33 closed with a green suite and a claim that the roadmap was complete. An 8-lens completion
audit of phases 28–33, each finding put to two adversarial skeptics, returned **63 gaps** — 9 of them
things that were shipped broken rather than merely unfinished. Most of them were invisible for the
same reason: the checks that covered them asserted that code *existed*, not that it *did anything*.

### The suite was green because CI could not see

The low tier runs under `--headless=new --use-angle=swiftshader --virtual-time-budget=…`, and that
combination delivers **one** `requestAnimationFrame` callback and then stalls. Everything the frame
writes — camera shot, exposure and vignette, light rig, packet position — stayed at its boot value,
so seven checks compared boot values and failed, an eighth skipped itself, and the whole camera and
lens system was unverified on the only tier CI runs. The real browser was green, which is why this
never surfaced: **659/666 headless against 671/671 in a browser, on byte-identical files.**

Fixed by giving the harness `T.step(dtMs, count, draw)`, which calls the same crash-wrapped `tick()`
the animation loop calls. `asyncFrame()` uses it whenever frames are not live. Two details that
matter:

- The liveness probe requires **8 callbacks inside 500 ms**, not one. The first version accepted a
  single callback, declared rAF live, and changed nothing.
- Stepping **skips the draw** by default. A full composer pass costs ~100 ms under swiftshader, and
  the suite steps through hundreds of frames; drawing them turned a 40-second run into minutes. The
  checks that need stepping read simulation state, not pixels.

Erring toward "frames are dead" is safe: stepping alongside a live rAF just renders extra frames.

Skipping the draw has one consequence worth recording, because it only appears in CI. With nothing
drawn, the WebGL drawing buffer holds whatever was last in it, so `sampleFrame` — newly fixed to
measure the whole frame instead of the left margin — faithfully reported `meanLuma 0.681` for a
scene that looked nothing like that, and failed. Both sampling sites now render one real frame
(`T.step(16.7, 1, true)`) immediately before reading. A performance shortcut that silently changes
what a measurement means is worse than the cost it saves.

### Depth of field was defocusing by noise

`unpackD` used the Unity `DecodeFloatRGBA` byte order — channel `.x` weighted 1.0. three.js r147
packs the other way round. Verified against the bundle in this file rather than from memory:

```glsl
const vec3 PackFactors = vec3( 256.*256.*256., 256.*256., 256. );
vec4 r = vec4( fract( v * PackFactors ), v );      // .x is the FINEST byte, .w the coarsest
UnpackFactors = UnpackDownscale / vec4( PackFactors, 1. );
```

So the shader was reading the least-significant byte as the entire depth — a value that wraps 0→1
every 1/16.7M of the range. The circle of confusion was a function of noise, not distance. This is
what the −4.9 % edge-energy delta recorded in Phase 30 was actually measuring.

Two further reasons the effect barely existed: the **cloud constellation was never marked onto the
depth layer at all** (the traversal list was `[laptop, router, server, floor, cable]`), and neither
was the **bit-pulse** — which *is* the packet for the whole of both transit legs, exactly when the
follow shots are tracking it. Phases B, C and G had almost nothing in the depth buffer.

`showBitPulse`/`showBitTrail` now gate `.visible` on opacity, because the prepass swaps in
`MeshDepthMaterial` for the whole scene and that ignores opacity — an invisible sphere left on the
depth layer would punch a near hole through the defocus.

`T.depthProbe(u, v)` now decodes a texel of the prepass with the same contract the shader uses, and
three checks assert it: distance increases up the frame, the cleared sky is infinite, and the rack
focus lands within 25 units of the subject at frame centre. Measured after the fix, at phase A:
bottom 9.5, centre 12.9, upper frame 55.6, sky `Infinity`, focus 13.4. The byte pattern is the tell —
`.x` is 0 and `.w` is 253–255 at these distances, which under the reversed order decoded to noise
near zero.

**Rejected, after checking:** an auditor flagged the prepass clearing to white as wrong, on the
grounds that `packDepthToRGBA(1.0)` is `(0,0,0,1)`. What matters is what the *unpack* yields, and
`dot((1,1,1,1), UnpackFactors)` = 4294967295/4294967296 — marginally farther than three's own
packing of 1.0, which round-trips to 255/256. White is correct. The comment now says so, because
"correcting" it to black would place the sky on the near plane.

### A negative frame delta drove every animated value away from its target

The best find of the phase, and it is production code rather than harness code.

`tickInner` clamped the frame delta at the top — 250 ms, so a GC pause slows the journey for one
frame instead of teleporting the packet across beats — and not at the bottom. Every damped value in
the app runs through

```
cur + (target - cur) * (1 - exp(-lambda * dt / 1000))
```

and for `dt < 0` that factor is **negative**: each frame moves the value further from its target
instead of towards it. Nothing downstream rejects the result. Measured during this phase before the
fix: key light **-0.61**, exposure **0.012**, vignette 0.896 where the look table asks for 0.28.

An out-of-order timestamp is not exotic. A system clock adjustment, a bfcache restore, or — the way
it surfaced here — the harness's synthetic clock advancing 16.7 ms per stepped frame until it
overtakes real time, after which one genuine rAF callback arrives behind it. `dt` is now
`Math.max(0, Math.min(ts - lastTs, 250))`, and a check asserts the light rig never goes negative,
which is the observable this class of bug always produces.

The same investigation turned up why the two clocks could diverge at all. Effect start times
(`_shake`, `_caPulse`, `_spotlight`, ripples, the scenario wave, the camera's auto-resume deadline)
were stamped with `performance.now()` inside event handlers and then measured against the frame's
`ts`. In a normal run those are the same clock and differ by less than a frame, which is exactly
what `sinceFrac`'s floor was added to absorb. They now stamp `frameNow()` — the current frame's
timestamp — which removes the negative case at the source instead of clamping it downstream.

### Thirteen arrows drawn at NaN

The QUIC, UDP and SMTP sequence diagrams added in Phase 33 addressed their lifelines by name
(`from: "Client"`) while `renderSequenceDiagram` indexes them numerically:
`PAD + m.from * colW`. `"Client" * colW` is `NaN`, so every arrow, arrowhead, label and sub-label in
all three diagrams had invalid coordinates and did not render. The scenario-aware Handshakes tab —
the headline of Phase 33 — showed two lifelines and empty space.

The check that covered them was `lifelines.length >= 2 && messages.length >= 1`, which is true of a
diagram that draws nothing. Replaced with an endpoint-range assertion and a `/NaN/` test on the
rendered SVG of **every** diagram, so the next one cannot reintroduce it.

### The label deliverable was a comment

`makeTextSprite`'s comment said device signs "are opted IN below via `userData.occludable`". Nothing
anywhere set it. `_deviceLabels` was collected "so tick() can fade them by distance" and read by
nothing but the test hook — whose check was `T.deviceLabels() >= 4`, i.e. that the array had been
populated. All four device signs rendered at full opacity, in front of the machines they name, from
1× canvases, in every close-up.

Now: canvases authored at `min(devicePixelRatio, 2)` with a scaled context, `depthTest: true` and
`renderOrder: 1` on the four device signs only (the packet's own pills keep `depthTest: false` or
they vanish inside the glass shells), and a `smoothstep(9, 14, distance)` fade so shots E and I drop
the sign. The wiring check is kept and joined by five that assert the behaviour.

### The reflection budget was applied at 4 sites out of 18

`ENV` was declared with twelve keys and read at four of them. Five more sites repeated the table's
own numbers as literals; the rest — keycaps, tray, antennas, accent bands, the packet core, the bit
pulse, the flow dots — sat at r147's default of 1.0 and reflected the room exactly as hard as the
brushed chassis, which is the flattening the table exists to prevent. All 18 sites now read `ENV`,
which gained the `core`, `bitPulse` and `flowDot` keys the plan named but the const never carried.

Moving the declaration was not cosmetic: the floor is built ~200 lines above the old declaration
site, so the first version of this change threw `ReferenceError: Cannot access 'ENV' before
initialization` at boot and took the whole app down. `const` has a temporal dead zone; the table now
sits above every material that reads it.

### Smaller, each a real defect

- **Return-leg router glyph on the wrong end of the wire.** `transitHandler` maps the return leg as
  cable `t = 1 - ease`, so a landmark at cable 0.16 is reached at ease 0.84. The call passed
  `easeInverse(b, 1 - 0.84)` — the transform applied twice. The cloud landmark sits at 0.50, its own
  mirror, which is why only one of the two was visibly wrong. The only existing test round-tripped
  0.5 through the same beat and passed either way; the new checks assert the landmark **order**.
- **The dolly-zoom froze after the entry move.** Shot I interpolated on the entry move's progress,
  so its whole point played out inside a sub-2-second transition and then held a static frame for
  the rest of the phase. Move progress and phase progress are now separate values.
- **Fragmentation shared state in one direction only.** The sandbox caches its render function and
  re-ran the DOM→state pull on every open, shoving stale inputs over a value the L3 modal had just
  set. `bindFrag` now returns the state→DOM push.
- **Lesson aids opened the wrong diagram.** `openInsightsAid` set `insCurrentSeq`, then the
  scenario auto-follow overwrote it on the next line, so under Video an aid asking for TCP opened on
  QUIC. Fixed with a one-shot pin, so auto-follow stays armed afterwards.
- **The Bits pills were not tabs.** They sat inside a `role="tablist"` with no `role="tab"` and no
  `aria-selected`, and never marked which headers the scenario sends. The check that should have
  caught it ran only while the Handshakes tab was open; it now sweeps every tab.
- **The payload bytes were random.** The DATA block was 18 `seededByte` values — in the one region
  of the frame a learner can decode by eye. It now shows the scenario's own `appData`, so an http
  run really does begin `47 45 54`.
- **Pass-through layers were still taught as headers.** `CAPTION_LESSONS` had no `passthrough`
  sibling, so under Game and DNS the how/why line and the screen-reader narration said layer 6
  "Encrypts + encodes the payload" on a beat whose own caption says the scenario encrypts nothing.
- **The encapsulation poster ignored the scenario**, drawing solid TLS and Session bands with byte
  counts for layers the scenario never sends. Pass-through bands are now dashed and labelled
  "passes through · +0 B" — dashed, not colour-only, since the band colour already carries identity.
- **Course summary was reachable only by finishing the course**; `lessonNext` stayed hidden after
  it, so a progress dot re-rendered a lesson with no way forward. Both fixed, plus the progress dots
  no longer carry `role="listitem"` on a `<button>` (which overrode the button role), and `#quizProg`
  no longer says "Question 1 of 7" for a 9-question set.
- **`motion=reduce|full`** now forces the reduced-motion branch, with `T.setReducedMotion()` beside
  it. Without an override those paths are never entered on a machine whose OS has motion enabled —
  the suite reported them covered while never running them once.
- **`C`** toggles the cinematic camera, documented in the help modal, the More menu and the README.
  A one-time hint tells a returning visitor the camera is being driven; first-time visitors get a
  line in the welcome modal instead.
- **The cloud fly-through and the follow lead**, both in the Phase 28 plan and neither built. The
  middle of each transit was 5.2 seconds of one static frame over the one piece of geometry built to
  be flown through, and the follow shots framed a moving subject dead centre.

### Post-review corrections

A 14-finding review of this phase's own diff was applied before it shipped. The two that mattered:

- **The faceplate maps were built on the low tier**, which exists for phones and software
  rasterisers — ~12,400 canvas2d operations across two 256x512 surfaces, before the first frame,
  for a pure visual refinement. Now gated on `GFX.tier === "high"` like `makeChassisMat`'s normal
  map, with the flat plate as the low-tier fallback.
- **`bindFrag`'s `push()` round-tripped shared state through the DOM.** It wrote `fragState` into
  the inputs and then called `pull()` to read them straight back, so any value a surface's range
  input clamped or snapped was written back into the shared state. All three surfaces happen to
  declare identical `min`/`max`/`step` today, so nothing diverged — but the whole point of the
  shared state is that the three surfaces are independently authored markup. `push` now renders
  from `fragState` directly. Verified: with MTU 1281 and payload 3050 in state, opening the L3
  modal leaves both intact while the slider clamps its own display to 1280.

Also: the command palette's "Course summary" entry routed through `setMode("learn")`, whose
`startGuided()` scrubbed the playhead to a lesson beat and toasted "Resuming your course" — a
read-only scores view is now reachable without either. Six JSDoc blocks had been separated from the
functions they document by insertions placed between comment and subject; each is reattached. The
payload bytes' native `title` tooltips were replaced with the `#hoverTip` panel the bit-band diagram
and the 3D scene already use. `_journeyMarkSpec` was folded back into `_journeyMarks`. The harness
now suppresses `osi-cine-hint-v1` alongside the welcome key, and `_shot-shim.html` keeps its `view=0`
pin, which every stored screenshot baseline was framed with.

### Deviations found and kept

Three findings were investigated and closed as correct-as-built rather than fixed:

- **`Look.tween()` was never implemented**, and `applyView` / `animateCameraTo` still run private rAF
  loops that write `camera.position`. This looks like the "two writers" hazard the arbiter exists to
  prevent, but both call `Look.suspend()` first, so the arbiter is parked for the duration and the
  invariant holds. Refactoring working code to match the plan's prose would be churn.
- **The prepass clear colour** — see above. White is right.
- **The http emit caption is no longer byte-identical.** Phase 29 asked for both `mediumPhrase(fields[1].Medium)`
  at the emit beat *and* byte-identity for http; for http those contradict, because its medium is
  Cat6 and the old text said "bits on the wire". The specific instruction wins: "voltages on copper"
  is truer and teaches more, and the byte-identity clause was a regression guard, not a content
  requirement.

Two documentation findings were checked and rejected: the Phase 26 `samples: 4` entry is accurate
history (26 added 4, 26.1 halved it to 2, the file is newest-first), and the README's 41-term
glossary count matches `GLOSSARY`.

### Method note

Two things earned their keep and belong in the next phase's routine.

**`node --check` on the extracted scripts.** A syntax error used to cost a full software-rendered
run to discover. Slicing the app and harness out and parsing them takes about a second, and it is
what caught the boot failure above before any browser saw it.

**Measuring, not asserting.** Every defect above passed a test that named it. The pattern is always
the same: the check asserts the *producer* — the table is declared, the array is populated, the pass
is constructed, the diagram has messages — and never the *consumer*. Where a check could only be
written against a producer, this phase paired it with one that reads the effect: a depth-layer
census by object kind, an `envMapIntensity` sweep against the table, landmark order rather than a
symmetric round-trip, a `/NaN/` scan of rendered SVG.

One test in this phase was itself green for the wrong reason and had to be fixed twice: the HUD
caption is written through a transition and trails the state by ~400 ms, so a negative assertion
read the *previous* layer's text and passed. It now waits for the caption to settle. Several
`check(name, true)` placeholders were also replaced with assertions that can fail — including one
that claimed "WebGL context alive" from inside a branch already guarded on the context existing.

**And the audit's own verification was run wrong.** Each finding was to be put to two adversarial
skeptics, but the skeptics read the working file while fixes were landing in it, so they refuted
findings that had already been repaired. Their verdicts are therefore evidence that the fixes are
present and functional — independently checked, which is worth something — and *not* evidence about
whether the original claims were sound. The findings acted on here were each confirmed by reading
the code directly before the fix. Next time: snapshot the file for the audit, or verify before
starting any repair.

### Verification

| run | before | after |
|---|---|---|
| browser, high tier | 671 / 671 | **722 / 722** |
| browser, low tier (`?gfx=low`) | 667 / 667 | **707 / 707** |
| headless swiftshader, low tier (**CI**) | 659 / 666, **7 failed** | **706 / 706** |

The high tier is verified in a real browser on a real GPU, which is where it runs. Under headless
swiftshader it is not a useful gate — software-rasterising the depth prepass and the DOF pass takes
well over ten minutes — so CI runs `?gfx=low`, and the high-tier-only checks (the depth census, the
probe, the rack focus) are covered by the browser run above.

The 15-check gap between tiers is the depth prepass, DOF, and the faceplate maps — all high tier only.

The CI low-tier total is one lower than the browser's for the same file, and that is correct: with
rAF live the perf block runs two checks (`rAF available` plus the frame-time budget), and with rAF
dead it runs one skip-pass, because there is no honest frame time to measure without real frames.
Everything else now matches, which is the point of this phase.

Two checks that assert "the playhead was reset to the first beat" now sample state synchronously
rather than after a frame. They read a post-restart value while the journey was playing, so a single
frame carrying a large delta could advance a whole beat and fail them for a reason unrelated to what
they test — intermittently, and only under load.

Snapshot: `backups/phase-34-audit.html`.

---

## Phase 33 — "Insights": scenario-aware diagrams, and one fragmentation widget

**Backup:** `backups/phase-33-insights.html` · **Tests:** 671 / 671 high tier, 667 / 667 on
`?gfx=low`, 0 failures, 0 dropped frames.

### One fragmentation playground instead of three

The same widget existed in three places — the Explore sandbox, the Insights tab and the L3
layer-detail modal — each with its own copy of the state and two different defaults (3000 and 4500).
Change the MTU in one and the other two silently disagreed with it, which for a teaching tool is
worse than not offering the control at all. One `fragState`, one `bindFrag()`, three views. Asserted
end to end: set the MTU to 1280 in the sandbox and both other surfaces report 1280.

Still out of scope and worth recording: the sandbox's TCP-window model hardcodes RTT = 40 ms and
scales against a 1 Gbps ceiling, so the bandwidth-delay-product lesson cannot be explored along its
more interesting axis.

### The handshake tab shows what the scenario actually does

The Insights modal's own lead copy has always promised it "stays in sync when you switch scenarios".
It did not: three diagrams (TCP, TLS, DNS), unrelated to the running scenario, with the picker
always opening on TCP. Choosing "Game (UDP)" and being shown a TCP three-way handshake is an
actively wrong lesson.

Three exchanges added — **QUIC** (1-RTT, transport and crypto folded together, with the 0-RTT note),
**UDP** ("no handshake": the first packet is already the payload, a lost datagram is simply skipped),
and **SMTP with STARTTLS** (including why port 465 exists) — and every scenario now declares which
exchanges it uses. The tab opens on the scenario's own, marks them with a glyph plus an
`aria-label`, and stops auto-following once the user picks a pill. Pills gained `aria-selected`,
which they never had.

## Phase 32 — "Hardware": surface realism without a single asset file

**Backup:** `backups/phase-32-hardware.html` · **Tests:** 660 / 660, 0 failures.

Before this there was **not one texture map anywhere in the scene** — no normal, roughness, AO or
emissive map. Every chassis was a mathematically perfect constant-roughness slab, which is the
single strongest "this is CG plastic" cue: with only the geometric normal varying, each flat face
renders as one uniform value.

- **Procedural brushed metal.** A 256² heightfield of deterministic horizontal strokes becomes a
  `roughnessMap` (both tiers — one extra fetch) and, on the high tier, a `normalMap` derived from
  the same heightfield by finite differences, so the bumps line up with the roughness variation
  instead of fighting it. These are **data, not colour**: they stay `LinearEncoding`, and the suite
  asserts it — running them through `sRGBTex()` would gamma-bend the roughness curve and the normal
  vectors.
- **LED diffuser halos.** The 21 server LEDs were bare emissive boxes leaning entirely on the bloom
  pass; with bloom off they collapsed to flat coloured rectangles, and none of them lit the plastic
  around it the way a real indicator does. One instanced additive quad per LED, coloured per frame
  from its row's intensity. `instanceColor` multiplies *diffuse*, which is exactly right for an
  unlit additive quad — and values above 1 push it past the bloom threshold so it blooms properly.
- **One reflection budget.** Keys, tray, antennas, LEDs, bands, core, bit-pulse, flow dots and slits
  all sat at r147's default `envMapIntensity` of 1.0, so a recessed LED reflected as much
  environment as the lacquered chassis and the material hierarchy read flat. An `ENV` table replaces
  the scattered literals.
- **Device signs fade in close-ups.** A 36 px label covering a large fraction of a hero frame is the
  "diagram, not scene" tell. They now fade out below ~9 units, driven by distance rather than time,
  so it is reduced-motion safe.

### Deliberately not done: keycap instancing and legends

The plan called for collapsing 58 keycap meshes into one `InstancedMesh` with a glyph atlas. Its
value was draw calls — and at a vsync-capped 8.3 ms/frame, draw calls are not this scene's
constraint. The `onBeforeCompile` shader injection needed to drive per-instance emissive is real
risk for no measurable gain, so it is recorded here as available rather than shipped.

### A gap this phase surfaced

The Phase 30 depth-layer marking for the devices lived in an edit script that aborted before
writing, so **only the packet core was ever in the depth buffer** — DOF had been running against an
essentially empty depth target and blurring nothing. The wiring tests all passed because they check
plumbing, not effect. Caught by measuring instead: edge energy in the framebuffer was identical with
DOF on and off. With the devices, floor and cable marked, DOF on now measures 15915 vs 16737 edge
energy (**−4.9%**, real high-frequency loss) while mean brightness moves 2.3% — a lens redistributes
energy, it must not change exposure. The lesson is recorded rather than just fixed: *a passing
wiring test is not evidence the effect renders.*

## Phase 31 — "Course": Learn mode remembers, anchors, and checks

**Backup:** `backups/phase-31-course.html` · **Tests:** 652 / 652, 0 failures.

Learn mode had no memory and no assessment. A reload put you back at L7 with nothing recorded, and
the lesson→quiz anchoring was *designed but never wired*: every `LAYER_LESSONS` entry has carried
`check` and `anchorKind` since it was written, and **nothing in the file read either one**. Four of
the seven `check` ids (`why-l7`, `why-l6`, `why-ttl`, `why-l1`) did not exist in `QUIZ` at all.

- **The anchors now resolve.** The TTL question was already the one L3's lesson pointed at, just
  untagged; three new Intermediate questions cover L7, L6 and L1. Beginner stays at 9, so the
  harness's `/Question 2 of 9/` is untouched. **`Quiz: 27 total questions` → 30** — the single
  hardcoded count this roadmap renegotiates.
- **`anchorKind` is honoured.** L1's lesson is about bits on the wire, so it anchors on the `emit`
  beat rather than a compose beat — which is what its data always said. `jumpToBeatIndex()` is
  extracted from `jumpToLayer` to make that possible.
- **Progress persists** in `osi-course-v1`: per layer, completion plus whether the predict and check
  answers were right. Seven labelled, focusable dots show it, and reopening Learn mode resumes at
  the first unfinished layer with a toast. Writes happen **only inside click handlers** — never from
  `setMode`/`startGuided`/`startLayerLesson`, which the harness drives programmatically and which
  CONTRIBUTING forbids writing from. There is a check that proves it.
- **A "check yourself" question** ends each lesson inline, rather than opening the quiz modal, so
  answering does not pollute the quiz's saved bests and focus never leaves the card.
- **The course ends on a summary** — a real table of predict/check results and a score out of 14 —
  instead of dumping the learner into a modal. Taking the full quiz is offered as a choice.

### Two predict-widget bugs

- The correct answer was blindly `L(n-1)`. Under Game (UDP) the descent goes L7 → L4, so "L6" was
  simply **the wrong answer**. It now picks the next layer that actually wraps, and says so when a
  layer is skipped.
- The distractor arithmetic collided: for n=3, `(3*7)%5` and `(3*3+2)%5` are both 1, so the Network
  lesson rendered **"L6 · Presentation" twice** as two identical buttons. And the "shuffle"
  comparator `0.5 - ((n*13)%2)` is a constant for a given n — it never shuffled anything.

Answered options now use `aria-disabled` rather than `disabled`, which was dropping keyboard focus.

### Narration finally carries the pedagogy

`srNarration` announced only the raw caption, so screen-reader users never heard the "how / why"
micro-lesson that sighted users get in the HUD and text-only mode. It is appended now — but only
when the learner controls the pace (`!playing || lessonMode`). At 1× a compose beat can be 620 ms
and a second sentence would queue behind the first and desync from the scene; stepping, scrubbing
and Learn mode are all paused states. Toggling "why" re-announces the current beat.

## Phase 30 — "Lens": a real depth pass, depth of field, and a look that follows the act

**Backup:** `backups/phase-30-lens.html` · **Tests:** 633 / 633 high tier, 629 / 629 on `?gfx=low`
(the difference is exactly the six high-tier DOF checks swapping for two low-tier ones), 0 failures.

### The depth prepass that Phase 26 said to build

Phase 26 tried SSAO, measured **~1000 ms/frame**, and recorded both the cause — binding a
`DepthTexture` attached to the *live composer target* — and the prescription: *"a separate half-res
depth prepass into its own target, never the composer's."* This is that pass.

It packs depth into a plain **RGBA UnsignedByte** target rather than using a `DepthTexture`, which
is deliberate: it is the same path three's own shadow maps take (so every driver exercises it,
swiftshader included), it needs no `WEBGL_depth_texture`, and a colour target is resized correctly
by `setSize()` — the recorded trap where `setSize` does *not* resize an attached depthTexture cannot
arise. The trap that replaces it is filtering: min **and** mag must be `NearestFilter`, because
linear filtering interpolates packed bytes into garbage depth at every silhouette. Asserted.

Measured on this machine, 120 frames each:

| build | mean | p95 |
|---|---|---|
| Phase 29 (no depth pass) | 8.27 ms | 9.0 ms |
| Phase 30, `?dof=0` | 8.30 ms | 9.3 ms |
| Phase 30, DOF on | 8.31 ms | 9.3 ms |

Vsync-capped at ~120 Hz, so this bounds the cost rather than measuring it — but it is decisive
against a repeat of the 1000 ms stall. DOF is confirmed to actually run by pixel comparison at a
fixed beat: the framebuffer hash changes while mean brightness moves only ~2%, which is the correct
signature — a lens redistributes energy, it must not change exposure.

Other traps respected: the pass is built from a **ShaderMaterial instance**, because `ShaderPass`
only takes `shader.uniforms` directly in that branch — a plain object goes through
`UniformsUtils.clone()`, which clones texture uniforms too, so `tDepth` would have pointed at a copy
nothing ever renders into. `shadowMap.autoUpdate` is disabled for the duration of the prepass, since
`renderer.render()` re-renders the 2048² shadow map on every call and the prepass does not use
shadows. Everything is restored in a `finally`. Only opaque geometry is on the depth layer; the
packet core is added explicitly despite being transparent, because it is what the lens racks onto
and would otherwise inherit the blur of whatever sits behind it.

DOF is inserted **before** bloom, so bloom scatters the already-defocused image — physically right,
and it means the 0.62 bloom threshold needs no retune. Focus is driven by the shot: it damps toward
the subject over ~half a second, so each cut visibly *finds* its subject, and aperture varies by
shot (the long lens on the rack is shallow, the establishing wide is nearly pan-focus).

### Exposure, lights and grade now follow the act

`exposure`, `uVignette` and `uGrain` were compile-time constants and the lights never changed, so
Phase E ("the server is thinking") and Phase I — the payoff the entire loop builds toward — were lit
identically to a transit beat. These are the cheapest emotional dials in the renderer and not one of
them had ever been turned.

A per-phase table now drives key/rim/hemisphere intensity, exposure, vignette, grain, bloom, the
backdrop's glow gain (a new `uGlowGain` uniform) and fog distance, damped at λ 2.5 — and snapped
rather than eased under reduced motion, so there is no continuous brightness drift. Measured across
a run: exposure 1.002 at E → 1.173 at I, vignette 0.457 → 0.287, key light 2.12 → 3.06.

Bloom never drops below 0.75, so the harness's own `bloomPass strength >= 0.6` cannot trip, and the
anonymous `HemisphereLight` — which had no reference at all — is now captured so it can be driven.

### Also added

`T.sampleFrame()` reads the framebuffer back on a 64×36 grid and returns mean luminance, saturation
and a near-black percentage, formalising the Phase 27 luminance table as a regression guard rather
than a paragraph in this file.

## Phase 29 — "Honest Scenarios": the seven scenarios finally change the journey

**Backup:** `backups/phase-29-honest-scenarios.html` · **Tests:** 619 / 619, 0 failures,
0 dropped frames (was 580).

Below Layer 7, the app was scenario-blind. Every scenario wrapped the same five headers in the same
order, every header label came from `LAYERS[n].header`, and the Fields tab rendered `PDU_FIELDS`'
static `sample` strings — so switching to SMTP still showed "Dst Port 443" and the HTTP addresses,
and the "Game (UDP)" run, whose own data declares `Encryption: "none (latency-critical)"`, still
grew a TLS shell and was captioned *"TLS encrypts the payload so only the destination can read it."*
Roughly 60% of the `SCENARIOS` table was authored and then never rendered anywhere.

### A scenario can now declare its own stack

`stack: { 6: null, 5: null, 4: "UDP" }` — a string renames the header, `null` marks the layer as
traversed but not used. Scenarios without the key behave exactly as before, which is how the
default HTTP journey stays byte-identical (asserted: its L6/L4/emit/process/render captions and its
shell nesting are all checked against their literal previous values).

- **dns** and **gaming** pass through L6 and L5 — plain DNS's wire format *is* the encoding and a
  transaction ID does the session layer's job; a game trades confidentiality for latency. Both now
  say so in the caption instead of silently contradicting their own data.
- **video** renames L4→QUIC and L3→IPv6.
- L2–L4 always wrap (asserted for all seven).

A pass-through beat keeps its place in the timeline — no beat indices, bookmarks or `beat=` links
move — but grows no shell, marks the transit with a single ripple, and explains itself.

### The panels show what is actually on the wire

- **Real values.** `pduFieldsFor()` overlays each scenario's own fields onto the header spec via an
  alias table (`"Dst Port"` ↔ `DstPort`), rather than renaming 49 keys across 7 scenarios. Values
  sourced from the scenario carry a provenance glyph plus a title — never colour alone.
- **The leftovers are no longer dead data.** Scenario keys the header does not carry now render as
  dashed *context* rows, which is what finally surfaces the L7/L6/L5/L1 field maps.
- **Real header sizes.** The hex view looped `LAYERS[n].headerBytes` — a fixed 20 for L3 and L4 —
  so IPv6 runs under-drew their header by half and UDP runs over-drew theirs by 12 bytes, and
  hovering a field lit the wrong block. It now uses the summed field widths, and fills bytes from
  the scenario's real values where they are encodable, so hovering SMTP's "Dst Port 587" lights
  `02 4b`.
- **Real header names** in the 3D shell pills, the stack rows, the text-only stack and the hex
  boundary markers. A UDP run printed "TCP" in all four.
- The Layer Detail bit diagram follows the scenario instead of being hardcoded to IPv4/TCP; its
  comment claimed that was deliberate "so the modal stays usable while paused", which does not hold
  — `scenario` is always defined.
- Screen-reader narration re-announces on a scenario switch (`_lastSrKey` had no scenario component,
  so switching onto the same phase/layer/kind announced nothing).

### Shells nest tightly

`rig.setNesting()` resizes the shell cubes to the active order, so a scenario that skips L6 and L5
does not leave its L4 shell floating two rings out from the core with a visible gap. `setShellLabel()`
rebuilds a header pill in place and disposes the old texture.

One bug caught in development: `scenarioStack()` iterated `WRAPPING_LAYERS`, which holds layer
*objects*, not numbers — `byNum(object)` is `undefined` and the app failed to boot. The suite caught
it immediately as "hook present within 8s".

## Phase 28 — "Tempo": frame-rate independence, a timeline with rhythm, and one camera arbiter

**Backup:** `backups/phase-28-tempo.html` · **Tests:** 580 / 580, 0 failures, 0 dropped frames
(baseline was 538). Verified in a visible tab; a hidden tab reports one fewer because
`Perf: avg frame time` is gated on rAF firing.

The motion foundation. Nothing here touches the render pipeline, so both GFX tiers are unaffected.

### Motion no longer depends on the display

Every settle in the file was a per-FRAME constant — `x += (target - x) * 0.05`. On a 120 Hz panel
each converged twice as fast as authored; on a throttled tab it crawled. The camera's feel was
literally a function of the monitor. `damp(cur, target, lambda, dt)` replaces 16 of them with
exponential decay, which is **exactly** frame-rate independent rather than approximately so:
`exp(-L*a) * exp(-L*b) === exp(-L*(a+b))`, so two 8.33 ms steps compose to one 16.67 ms step to
within 1e-17 (asserted in the suite). Each lambda is `-60 * ln(1 - k)` from its original constant,
so the authored 60 Hz feel is preserved by construction, not by taste. The naive `k * dt/16.67`
form was rejected: it overshoots once `dt` hits the 250 ms jank clamp.

Two sites — cloud rotation and starfield rotation — had **no `dt` at all** and are now real
angular rates.

### The 44 seconds have a rhythm

28 of 34 beats were an identical 900 ms, so Layer 7 composing the human intention got exactly as
much screen time as Layer 2 stamping a MAC address. Beats now carry their own `ease` and `hold`
(a tail fraction where the move is finished and the frame simply sits). The descent accelerates as
encapsulation becomes mechanical — 1250 · 1050 · 900 · 800 · 700 · 620 — then holds at L1 while the
bit-pulse compresses for the launch, which Phase B's `inCubic` releases as a spring. The ascent
mirrors it.

Each 7-beat block still sums to **6300 ms**, so every phase boundary lands at the elapsed offset it
always did and no HUD marker or journey glyph moved.

- **The server now fires its response onto the wire.** The `emit` handler had always branched on
  `beat.side` to compute `pointOnCable(1)` — the beat was simply never built, so the return leg
  began with the packet already gone. 34 beats → **35**; total still 44 000 ms.
- **The L1 arrival teleport is gone.** `transit_back` ends at `pointOnCable(0)` = (-9.2, 0.55, 4.7)
  while `CLIENT_POS` is (-11, 1.7, 3); ingest snapped across those 2.73 units and the splash burst
  papered over it. It now glides in from the cable mouth, and the splash spawns at the wire.
- **Journey landmarks invert each beat's own ease.** They were the literals 0.16 / 0.50 / 0.84,
  correct only while every beat shared one global `easeInOut`.

### One camera arbiter

Four systems wrote `camera.position` with no arbitration — the per-frame cinematic block, `applyView`
and `animateCameraTo` (each on its own private rAF loop), and the intro move — so pressing V during
cinematic mode had two loops fighting the same property at different cadences and the preset never
arrived. `Look` now owns position, up, fov and `controls.target`, with a per-phase shot list.

A pre-implementation audit (5 independent lenses, every blocking finding put to two adversarial
skeptics; 63 findings → 42 blocking → 29 confirmed) **changed the design before it was written**:

- **`controls.enabled = false` was the plan and is a trap.** r147's OrbitControls registers its
  listeners in its own constructor — before any app listener — and when disabled its handlers
  early-return *before* `preventDefault()`. A disabled instance swallows the very `pointerdown`
  meant to hand control back, and lets the wheel scroll the page behind the canvas. Controls now
  stay enabled and `update()` still runs every frame; **Look simply writes last**. Damping and
  autoRotate stay live for the handoff, and the interrupt listeners bind in the capture phase.
- **`controls.update()` is the only code in the file that aims the camera** (`object.lookAt(target)`
  inside OrbitControls). Look calls `camera.lookAt` itself every frame.
- **`updateProjectionMatrix()` is never called outside `handleResize`**, so per-shot fov would have
  been a silent no-op — and the Phase I dolly-zoom would have done the *opposite* of its intent
  (dolly in with no fov change = the laptop grows). Called now on every fov delta.
- **The dolly-zoom's end fov is computed, not hand-picked**: `d0·tan(fov0/2) = d1·tan(fov1/2)`. The
  planned 58° was wrong for the actual offsets.
- **Handoff pushes back outside `minDistance` first.** A shot may dolly inside 10 units, but
  `update()` re-clamps radius on its very next call — that would have been a ~5-unit teleport the
  moment the user touched the camera.
- **Camera roll was dropped entirely.** OrbitControls captures its orbit-basis quaternion from
  `camera.up` once at construction and never recomputes it, so residual roll corrupts orbiting
  permanently. `camera.up` is pinned to +Y.
- **Reduced motion means cuts, not absence.** The old gate skipped the whole block while the button
  reported ON with `aria-pressed="true"` and a chip — a control that lied. Shots now still change
  per phase under RM, each as an instant cut with a *frozen* pose. The follow legs collapse to a
  static wide frame, because their focus is the packet: cutting to it every frame would be
  continuous optic flow, strictly worse for a vestibular user than the move it replaced.
- Phase H no longer reuses Phase A's angle 31 seconds later. Moves are speed-limited
  (`pathLength / 12 u·s⁻¹`, clamped) instead of a fixed 1500 ms, and additionally clamped to the
  host beat's remaining wall-clock — Phase J is 700 ms and a 1800 ms move would never have landed.
- Cinematic is **default ON**, with `cine=0` in the URL as the opt-out, and a `view=` link implying
  it (a shared framing must not be reclaimed 8 seconds later by auto-resume).

### Impact, decoupled from the lens

All ten phase boundaries fired an identical `triggerShake(0.10, 200)`, including the trivial ones,
which trains the viewer within a single loop to stop reading the shake as meaning anything. Each
boundary is now scored — bits hitting copper and the page arriving are 1.0, handing up to the app is
0.3, the loop reset 0.2 — and the chromatic flare is opt-in on four boundaries rather than welded to
every shake. Impact 1.0 *is* the old value, so nothing shakes harder than before; the range comes
from making the unimportant boundaries quieter.

### A pre-existing dropped-frame bug

The console showed a render-loop error. It was not new — the Phase 27 build throws it too, twice per
harness run. `ts` is the rAF timestamp, the moment the *frame* began, while `_scenarioWave.start` is
stamped with `performance.now()` inside a click handler; a frame's event handlers run before that
frame's rAF callback, so the difference can be negative and `LAYERS[Math.floor(negative)]` is
`undefined`. The tick guard turned each into a silently dropped frame — invisible behind a green
suite. Fixed at all four `(ts - start)/duration` sites via `sinceFrac()`, and the suite now asserts
`tickErrors === 0` across the whole run, which the old build fails.

| build | suite | dropped frames |
|---|---|---|
| Phase 27 | 538 / 538 | 2 |
| Phase 28 | 580 / 580 | 0 |

Also corrected: README claimed 401 tests / 6 scenarios / 873 KB / "11 phases". CONTRIBUTING's file
map described a ~6700-line file (actual ~10,900) and pointed its "do not edit" ranges at the CSS and
body rather than the vendor bundle — anyone following it would have edited three.js believing it was
app code.

## Phase 27 — colour management, real contact shadows, and the packet as a hero

**Backups:** `backups/phase-27-pre-visual-overhaul.html` (baseline) ·
`backups/phase-27a-colour-and-defects.html` · `backups/phase-27b-packet-and-shadows.html`
**Tests:** 537 / 537, 0 failures, against the full phase including the 2D chrome pass and the
code-review fixes below. The count reads 537 rather than 538 because `Perf: avg frame time < 50ms`
is gated on `if (avg > 0)` — rAF does not fire while the tab is backgrounded, which is also why the
run reports `Perf: rAF available (skipped) — tab hidden`. The harness source is byte-identical
between the pre- and post-change builds (SHA-256 `b2e9ffa3775f1a7d…` on both), so no check was
removed. Both GFX tiers were viewed: high tier via the composer path, low tier via `?gfx=low`.

A visual overhaul driven by findings verified against the source, not impressions.

### Post-review corrections

A code review of this phase's own diff surfaced 14 findings, all applied:

- **The core emissive retune was landing nowhere.** `tick()` drove
  `rig.core.material.emissiveIntensity` from a hardcoded 1.8 every frame, discarding the
  constructor's new 1.15 for every user except those on `prefers-reduced-motion` — who then got a
  core 36% dimmer than everyone else. The animation is now centred on 1.15, so the animated value
  and the reduced-motion constant agree. This was the same dead-write pattern the phase had just
  removed from the server LED handler.
- **The shadow frustum bounded the caster, not the shadow.** ±14 clipped the laptop's own shadow:
  the key light throws it a further ~0.5·(y+0.5) toward -x, landing near x=-14.8. Now ±16, which
  still beats the original ±22 on texel density.
- **The bloom threshold is back to 0.62**, the value `makeAccentBand` and the router signal tip
  were authored against; their doc comments cited a third, even staler number (0.55) and now cite
  the real one.
- **Casting is declared, not sniffed.** `userData.noShadow` is set at the three build sites that
  need it instead of inferring intent from `.transparent` / `.isMeshBasicMaterial` — which would
  have silently un-grounded any chassis part later given a tint, and mishandled the array-material
  form `dispose()` already accounts for. Receiving is scoped by bounding-sphere radius, so the 79
  sub-0.35-unit parts (keycaps, LEDs) stop paying for multi-tap PCF lookups they cannot resolve.
- Screen glow shrunk to 4.0×2.6 (4.6×3.4 overhung the lid by ~0.6 on each axis); one shared fan
  blade material instead of six identical ones; vent discs pushed to z 0.815 off the faceplate
  plane; caption `max-width` dropped, since constraining one child left the panel ragged; and
  `haloTex` moved inside `PacketRig`, whose `dispose()` frees every map in its group — a texture in
  the shared radial-texture block was a trap for the first person to reuse it.

### The colour pipeline was double-cooked

three r147 ships `ColorManagement.legacyMode = true` and this file never overrode it, so
`Color.setHex()` treated every sRGB hex literal as if it were already linear. The chassis slate
`0x1e293b` reached the shader as linear `(0.118, 0.161, 0.231)` instead of `(0.013, 0.022, 0.043)` —
roughly **9x too bright in the shadow range** — and the grade pass then ACES'd and gamma'd that.
No amount of light tuning could recover the palette, because the palette that was designed was not
the palette that rendered. Every complaint that the devices looked like flat grey plastic traces
here before it traces to materials.

Legacy mode is now off and all six `CanvasTexture`s declare `sRGBEncoding` (canvas 2D paints in
sRGB; sampled as linear they blow out exactly like the material colours did). Exposure, key/rim/
fill/hemisphere intensities, the backdrop palette, floor response and bloom threshold were all
retuned against the corrected response — the previous values existed to compensate for the bug.

Measured on the opening frame, mean luminance and saturation over a 400x225 sample:

| | bottom-quarter pixels | mean saturation |
|---|---|---|
| before | 36.8% | 0.586 |
| after | 57.7% | 0.631 |

### Verified defects fixed

- **The cinematic "wide" shot aimed at empty sky.** `focusTarget` was assigned `_scratchA`, then the
  next line reused `_scratchA` for the eye offset — so `controls.target` lerped toward roughly
  `(0, 11.7, 24.7)`, about 1.8 units from the lens, under `OrbitControls.minDistance` (10), which
  then yanked the pose. This is the shot phases E, I and J are framed on: the payoff of the loop.
  Now uses a dedicated `_scratchFocus`.
- **The server fans rendered nothing.** They sat at z 0.76, inside an opaque faceplate spanning
  z 0.75-0.81, so every transparent blade fragment failed the depth test — six draw calls and a
  per-frame spin lerp for no pixels. Rebuilt as two vent fans proud of the plate over recessed
  vent discs, clear of the LED grid and the plate edge.
- **Every contact shadow ended in two straight lines.** `createRadialGradient(…, 60)` on a 128x64
  canvas left alpha ~0.25 along the top and bottom edges. Replaced with a shared `radialTex()`
  helper whose radius equals the half-width, so alpha reaches zero on every edge; the decal mesh
  supplies the ellipse, not the texture.
- **The laptop screen glow was a hard-edged rectangle.** A mapless constant-alpha additive quad,
  larger than the bezel it sat in front of, on the hero object the camera opens on. Now a mapped
  radial falloff.
- **The internet cloud announced its own radius.** The halo's alpha came purely from an
  object-space sine field with no view-dependent term, so a BackSide sphere showed a hard circular
  rim. Added grazing-angle falloff.
- **Phase E's LED pulse was dead code.** The handler wrote `ledMat.emissiveIntensity` (an alias for
  `ledMats[0]`), which tick's per-row cascade overwrote later in the same frame, every frame.
- **The HUD progress fill lagged its own thumb.** `transition: width 120ms linear` on a value
  written every frame made the fill a 120ms low-pass, while the thumb's `left` had no transition —
  the two could never agree.

### Real self-shadowing

Casters were configured and the 2048 map was being rendered in full, but **only the floor
received** — no lid shading its own keyboard, no faceplate shading the LED wells, no body under the
antennas. Every part-to-part contact was a razor intersection with identical brightness on both
sides, the strongest cue that a scene is a scene graph rather than an assembled object. Devices now
receive as well as cast; transparent and unlit surfaces are excluded from casting (no alpha-aware
shadow path). The ortho frustum tightened from +/-22 to +/-14 — casters only span x -13..13, so
~40% of the map was being spent on empty floor — for ~1.6x texel density at identical memory.

### The packet reads as an object again

The core was `color: 0xffffff` **and** strongly emissive, so it was both fully lit and glowing and
clipped to a featureless blob past the grade's shoulder — on the one object the eye tracks for the
whole 44-second loop. It is now a dark tinted albedo carrying its reading on the emissive term,
with `flatShading` so the 20 icosahedron faces resolve as facets instead of averaging into a ball.

The halo was a constant-alpha sphere: a flat disc with a hard circular edge. A fresnel sphere was
tried and rejected — limb-brightened, it draws a hard ring *on* the silhouette, an outline rather
than a glow. It is now a billboarded radial sprite: bright just outside the core, zero well before
its own edge.

### 2D chrome

`--lc` was referenced by the HUD layer chip's glow but never actually set, so that glow was
permanently cyan whatever the layer. It is now written per layer in `updateHUD`, and the HUD panel
carries a soft emission in the same colour the rim light is tinting the scene with — the panel and
the world share one palette instead of running two.

## Phase 26.1 — the "visuals get stuck" freeze
**Backup:** `backups/phase-26.1-freeze-fix.html` · **Tests:** 537 / 537

Reported symptom: *"sometimes the visuals get stuck when I click around."* Root-caused, fixed, and
proven with an A/B reproduction.

**Root cause — one exception permanently kills rendering.** three r147's animation driver is:

```js
function r(e, s) { i(e, s); n = t.requestAnimationFrame(r); }   // i() is our tick
```

The re-schedule sits *after* the callback with **no `try/finally`**. So a single uncaught throw
anywhere inside `tick()` means the next frame is never requested: the canvas keeps presenting its
last frame forever while the DOM, HUD and every button stay fully responsive — which is precisely
what "stuck visuals" looks like, and why a reload was the only cure.

**The trigger.** The bookmark-jump handler assigned `beatIdx = b.beatIdx` straight from
localStorage with no bounds check, then dereferenced `TIMELINE[beatIdx]`. A bookmark saved by an
earlier build (or under a different scenario) can carry an index past the end of the current
34-beat timeline, so the jump threw *and* left `beatIdx` poisoned — after which every subsequent
frame threw on `TIMELINE[beatIdx].duration` and the loop was already dead.

Verified by driving the real user path (stale bookmark → Bookmarks → Jump) in an iframe harness:

| build | verdict |
|---|---|
| pre-fix (`phase-26-horizon`) | `UNCAUGHT_THROW_LOOP_DEAD` — *Cannot read properties of undefined (reading 'duration')* |
| fixed | `NO_THROW_INDEX_CLAMPED` |

**Fixes (defence in depth, outermost first)**
1. **The render loop is now unkillable.** `tick` is a thin `try/catch` wrapper around `tickInner`;
   a thrown frame becomes a *dropped* frame instead of a dead scene, and the first three
   occurrences are logged rather than spamming every frame.
2. **Defensive index clamp** at the top of the loop, so a bad index from any source (bookmark,
   stale URL hash, older-build localStorage) self-heals instead of throwing every frame.
3. **Clamp at the source** in the bookmark-jump handler.
4. **WebGL context loss is now handled.** Switching tabs can make the browser reclaim the GPU
   context; three then silently no-ops every render and the canvas freezes on its last frame — the
   same symptom from a different cause. Added `webglcontextlost` (with the `preventDefault()` that
   a restore requires) and `webglcontextrestored`, which regenerates the procedural environment map
   (a PMREM render-target texture has no CPU-side image, so it cannot be re-uploaded automatically)
   and restarts the loop. `buildEnvironment` was promoted from an IIFE to a callable function for
   this.
5. **Halved MSAA (4x → 2x).** `samples` multiplies an already half-float target, and two ping-pong
   buffers at 4x reserve ~236 MB of VRAM on their own — which makes background-tab context loss
   materially more likely. 2x keeps most of the edge quality at half the footprint.
6. Fixed a Phase 24 leftover: restoring a paused state from the URL wrote a text `▶` over the
   play button's SVG icon (`btnP.textContent`, missed by the icon migration because of the local
   variable name).

## Phase 26 — "Horizon" — v-next: HDR pipeline, a world, and the bugs a 6-lens audit found
**Backup:** `backups/phase-26-horizon.html` · **Tests:** 537 / 537

Driven by a six-lens audit (rendering · two independent bug hunts · UI/a11y · performance ·
educational content) whose every bug claim was put through an adversarial refutation pass.

### Rendering — the pipeline was the bottleneck, not the geometry
- **HDR half-float composer target.** The scene renders *linear* (ACES + sRGB happen last, in the
  grade pass) but was being stored in an **8-bit** target. For a near-black `#04060f` palette that
  is the worst case: ~1/255 steps across the whole shadow range, so every soft gradient banded, and
  every emissive value above 1.0 was hard-clipped *before* the bloom highpass and before ACES — the
  filmic roll-off never received a highlight to roll off. Now `HalfFloatType`, so highlights survive
  the chain and shadow gradients are smooth.
- **Real MSAA** (`samples: 4`, high tier). `antialias: true` on the renderer was dead code — all
  geometry goes into an FBO, so the multisampled *default* framebuffer only ever received the final
  full-screen quad. Bevel highlights, the cable tube, shell edges and the grid are now genuinely
  antialiased instead of relying on FXAA to recover sub-pixel detail it cannot.
- **Horizon backdrop.** A flat clear colour plus same-colour fog meant geometry, fog and background
  were one value — "objects in a void", and the starfield floated on featureless black. Added an
  unlit inside-out dome: vertical gradient, a wide glow lobe behind the internet constellation, and
  a sub-1/255 dither so it cannot band. Fog retuned to the horizon value so distance reads as depth.
- **Clearcoat** on device chassis (high tier) — anodised aluminium under lacquer gives a second,
  tighter specular lobe riding the bevels independently of the base highlight. Materials are cached
  per colour so each shader variant compiles once.
- **Iridescence** on the nested packet shells, thickness offset per nesting depth — thin-film glass
  reads as soap-bubble and reinforces the encapsulation metaphor (redundant with the existing labels
  and edge outlines, so it adds no colour-only signal).
- **Shadows fixed.** `shadow.radius = 4` was a silent no-op: `PCFSoftShadowMap` derives its kernel
  from screen-space derivatives and ignores it, so the intended softness had never rendered. Now
  `PCFShadowMap`, which honours it. The ortho frustum spanned 28 vertical units for casters living
  in ~6 — tightened for roughly double the texel density from the same 2048 map. Contact decals now
  render on **both** tiers (dimmed under the real shadow) to restore the tight darkening directly
  under each chassis that a soft kernel washes out.
- **Dust motes** — a drifting sparse field gives the empty air between devices scale and depth.

### Performance — reclaimed a full scene pass and a permanent per-frame leak
- **Hidden transmissive shells cost a whole extra scene render, every frame.** `setShell()` only ever
  drove `opacity`/`scale`, never `.visible`, and r147 buckets any material with `transmission > 0`
  into the transmissive pass — which performs an extra full opaque-scene render. All five glass
  shells stayed in that bucket permanently, including the ~70% of the timeline where no shell is on
  screen. Now culled outright when transparent.
- **Laptop keys never latched off.** The calm-state branch wrote 58 positions (and therefore 58 world
  matrices) plus 58 material uniforms *every frame for the rest of the session* — both terms converge
  geometrically but never reach equality. Now snaps to rest and latches until typing resumes.
- **Half-resolution bloom.** Bloom is low-frequency by construction; its 5-mip pyramid was running at
  full DPR — a dozen fullscreen-class draws. Halved via a `setSize` wrapper so `handleResize` keeps
  the reduction instead of undoing it.
- **Tier-aware pixel ratio.** DPR was clamped uniformly to 2 with no reference to the tier, so a
  DPR-3 phone paid 4× fragment cost on *every* pass in the chain. Now 2 on high, 1.5 desktop-low,
  1.25 mobile. Dropped the dead `antialias` flag (kept `preserveDrawingBuffer` — the `?test=1`
  harness reads the canvas back with `gl.readPixels`).

### Bugs
- **Critical — a 143px-wide dead zone (881–1024px) where the app was partly unusable.** The mobile
  block had been widened to 1024px but its companion guard still began at 881px; both sides use
  `!important` at equal specificity, so across the overlap the side panels were translated
  off-canvas, the icon rail was hidden, *and* the drawer toggles that reopen them were forced to
  `display: none` — leaving the layer menu, the OSI/TCP-IP toggle and the entire packet inspector
  unreachable by mouse, touch and keyboard. Verified fixed at 950px.
- **`pagehide` teardown destroyed the page on back/forward-cache restore.** `pagehide` fires when a
  page is *frozen into* bfcache, not only when destroyed, and the handler force-lost the WebGL
  context and disposed every GPU resource. Pressing Back restored a dead black canvas with a live
  HUD. Now only the real-unload path tears down; the freeze path just stops the loop and `pageshow`
  restarts it. The listener also lost its `{ once: true }`, which had meant a bfcache freeze consumed
  it and a later genuine unload never cleaned up at all.
- **Test-harness determinism.** The suite sampled initial state while the journey was already
  auto-playing, so on a loaded machine startup had advanced several beats — failing `beatIdx === 0`
  and cascading into every stepping assertion. It now `restart()`s and samples synchronously (no
  frame can interleave). Verified by running the full suite green *while* 38 audit agents saturated
  the CPU — the exact condition that previously produced 5 failures.

### Investigated and rejected (recorded so it isn't retried blind)
- **Screen-space ambient occlusion.** Built it, then measured **~1000 ms/frame against a 16 ms
  baseline** — and the cost was fixed, not per-sample (unchanged at 2 samples), i.e. a driver hazard
  from binding a depth texture that is attached to a live composer target, not shading cost. Three
  further traps were mapped on the way: r147's `UniformsUtils.clone()` *clones* texture uniforms, so
  the depth sampler silently pointed at an unbacked copy — an incomplete texture, which invalidates
  every draw that binds it and blanks the whole frame; `WebGLRenderTarget.setSize()` does not resize
  an attached `depthTexture`; and an explicit target resets the composer's pixel ratio to 1, halving
  retina resolution. Reverted in full. The grounding that AO was meant to buy is delivered instead by
  the dual-tier contact decals and the corrected shadow kernel, at a fraction of the cost. A future
  attempt should use a **separate half-res depth prepass** into its own target, never the composer's.
- `MeshPhysicalMaterial.anisotropy` — not in r147 (landed r152).

## Phase 25 — "Waypoints" — the hero objects and the key moments
**Backup:** `backups/phase-25-waypoints.html`

- **Journey-map timeline:** the HUD progress bar is now a route. Device landmarks (laptop · router · cloud · server · cloud · router · laptop) sit at the exact timeline fractions where the packet passes them — derived from the live `TIMELINE`, rebuilt on scenario switch — and light up as they're crossed. The scrub thumb is always visible and colored by the current layer (it *is* the packet); hover preview moved to a separate ghost ring. Slider role/ARIA unchanged
- **The packet is literally data:** a fresnel-lit sphere of scrolling hex glyphs (deterministic canvas texture, two parallax layers) wraps the core — up close, bytes slide across its silhouette. Plus an anamorphic streak sprite that breathes with the emissive cycle and follows whichever emitter is live (core or bit-pulse) — the keynote lens-flare signature without a new render pass
- **Floor glow pools:** additive radial decals fake emissive reflections on the ink floor — one tracks the packet (fading with altitude, colored by layer), one breathes with the server LEDs, one spills from the laptop screen
- **Theater letterbox:** engaging theater now slides in real cinema bars (top ~3vh, bottom ≤88px) and seats the slimmed HUD caption on the bottom bar — theater reads as *widescreen playback*, not hidden UI
- **Split toning** in the final grade: shadows lean teal, highlights lean warm — the cheapest "professionally graded" signal there is
- All of it reduced-motion-gated where animated; no new render passes; test contract intact

## Phase 24 — "Console" — cleaner chrome, same capabilities
**Backup:** `backups/phase-24-console.html`

The UI reorganized around one principle: the scene is the hero, every tool is one keystroke away.

- **SVG icon system:** inline `<symbol>` sprite of ~36 hand-drawn 1.8px-stroke line icons replaces every emoji in the chrome (controls, menu, mode segment, scenario chips, state chips, overflow menu, welcome cards). One consistent stroke weight and color voice across the whole interface; still a single offline file
- **Single app bar:** title card, mode segment, and scenario bar — previously three floating glass islands — merged into one full-width hairline bar (brand · mode · scenarios · transport). Side panels and rail re-anchored beneath it; safe-area-inset aware; wraps to two rows under 980px
- **Icon rail + command palette:** persistent 44px rail on the left (menu, palette, layers, lessons, diagrams, sandbox, quiz, loss, security, cinema, bookmarks, theater, help) with active-state mirroring; the full labeled menu folds out of it on demand (collapsed by default). ⌘K / Ctrl+K opens a Spotlight-style command palette indexing every scenario, layer jump, camera view, mode, playback action, and tool — keyboard navigable (arrows + enter)
- **Theater mode:** after ~4s of stillness during playback the chrome fades and the HUD slims to caption + progress line; any input restores it. `F` or the rail button engages it immediately. Suspended while modals/drawers/overlays are open; reduced-motion aware
- **Inspector tabs:** Stack | Fields | Hex — Fields keeps the compact hex dump below it so the field-hover → bytes-light-up interplay stays intact; Hex tab gets an enlarged view. Same element IDs, so the test contract is unchanged
- **Unified notifications:** persistent state chips now stack directly above live toasts in one bottom-right rail (auto-repositioning via MutationObserver)
- **`?gfx=low|high`:** manual graphics-tier override — escape hatch for software renderers, also keeps automated headless test runs fast
- **Pruning & a11y:** orphaned V1 rules removed (old layer-nav header, menuReopen), app bar is a real `<header>`/`<nav>` landmark pair, help modal documents ⌘K and F

## Phase 23 — "Lightwave" visual language
**Backup:** `backups/phase-23-pre-lightwave.html` (pre-change snapshot)

A named, coherent design direction applied across the scene and every UI surface: *fiber-optic light on a near-black stage — light doesn't decorate surfaces, it travels.*

- **Design tokens:** near-black ink palette (`--bg #04060f`), amber/danger semantic tokens, type-scale + tracking tokens (display / mono data voice / caps micro-labels), 4 easing + 4 duration motion tokens (`--ease-spring`, `--ease-cinema`, `--dur-1..4`), 3-tier elevation (ink / glass / luminous) — persistent side panels are now flat "ink" (no blur), glass is reserved for the HUD and transient surfaces
- **Scene atmosphere:** deeper clear color + fog; retuned bloom (0.85 / 0.42 / 0.62 — emission, not haze); grade pass retuned + chromatic-aberration pulse paired with the phase-transition shake; brighter env (added "fiber line" teal strip card for reflections); starfield with per-vertex brightness/temperature variation + hero stars; more mirror-like floor
- **Devices:** rounded/beveled geometry (`roundedBoxGeo` via ExtrudeGeometry) for laptop, router, server; laptop screen-glow halo animated per-beat; router antenna signal tips; per-row independent server-LED breathing + activity blinks, one amber diagnostics row
- **Cable & cloud:** catenary sag between supports; cable shader gets a packet "wake" (sharp leading glow + cooling tail, direction-aware); cloud rebuilt as an instanced router constellation (16 nodes, golden-angle layout) with shader-driven light pulses traveling its links; nodes flare as the packet passes through
- **Packet choreography:** shell accretion = decelerating origami fold + spring-snap scale overshoot + emissive seat-flash; ingest shells peel *outward* and dissolve; breathing emissive on core/halo/bit-pulse; velocity-stretched bit-pulse along the cable tangent (replaces the Y-spin)
- **Camera:** directed cinematic framing — one eased "cut" per shot change (cinema in-out) then gentle tracking; two-frequency handheld drift
- **UI:** hex-dump byte highlighting lights up as a traveling wave with spring scale; inspector stack rows cascade in; luminous active states (glow) for scenario chips / controls / layer rows; modal exit choreography; quiz spring-settle on correct + head-shake on wrong; welcome mode-cards rise in sequence
- **The payoff:** browser overlay arrives on the cinema curve with a one-shot diagonal light sweep, a cyan rim glow, and the destination URL typing itself in
- **Pacing & mobile:** HUD caption crossfade on beat change (latest-wins under scrubbing/5×); drawers glide on the cinema curve; safe-area insets for notch/home-indicator
- **Reduced-motion:** every new effect is gated or has a static fallback

## Phase 12 — Cinematic upgrades + overlap fix
**Backup:** `backups/phase-12-cinematic.html` · **Tests:** 401 → 410
- **Overlap fix:** moved `#toastContainer` from `top:70px right:16px` (colliding with controls) to `bottom:96px right:16px`. Lifts to `bottom:280px` on mobile to clear the bottom-anchored scenario bar
- **Device detail upgrades:**
  - Laptop: procedural 56-key keyboard grid (12×5 minus corners), keys light up + depress in a typing pattern during compose-at-client
  - Router: sin-driven antenna wobble + per-LED rolling pattern (4 LEDs with own materials)
  - Server: 2 spinning fan-blade silhouettes inside the rack, animated only during `process` beat
  - Floor: dark elliptical shadow decals under laptop / router / server
- **Cable + atmosphere:**
  - Cable shader: dual stripe layers (38 fast inner + 8 slow outer pulse) for richer flow visualization
  - Cloud volumetric halo: large transparent sphere with cheap layered-sin noise shader
  - Bloom strength bumped 0.65 → 0.72 with stored default for return
  - Mouse parallax: idle camera target drifts subtly with mouse, off in cinematic + reduced-motion
- **Encapsulation choreography:**
  - `PacketRig.setShell()` extended with optional `rotationX` parameter
  - Origami fold: composing shells start at π/2 rotation, ease to 0
  - Header stamp pulse: label sprite scales 1 → 1.2 → 1 during the last 15% of each compose beat
  - Bit-pulse ripple ring: pool of 3 expanding torus rings spawned at packet emit
  - Packet rotation: visible spin during transit, damped to zero outside
- **Arrival / process / render moments:**
  - Splash particle burst: 14-mesh pool, gravity-pulled, fires at L1 ingest arrival
  - Server LED cascade: per-row sin offset during `process` (replaces unison pulse)
  - Bloom render pulse: lerps strength +0.65 over the render beat, bell-curve peak, returns to default
- **Cinematic camera:**
  - Scenario change color wave: rim light sweeps through all 7 OSI colors over 1.4 s
  - First-load intro: camera starts pulled-back/raised, eases over 1.5 s to resting pose. Skipped on URL-hash state or reduced-motion
- **Test harness:** +9 Phase 12 checks covering toast anchor, server fans, cloud halo, laptop keys, router antennas, per-row LED mats, bloomPass presence + strength
- **Reduced-motion:** every new effect is gated on `!prefersReducedMotion`

## Phase 11 — Documentation
**Backup:** `backups/phase-11-docs.html` · **Tests:** 401 / 401
- README expanded to 246 lines covering all features
- CONTRIBUTING.md (217 lines) explaining how to add scenarios, quiz questions, glossary terms, layer details, PDU structures, beat handlers
- JSDoc added to public-API functions: togglePlay, stepBy, restart, jumpToLayer, toast, openModal, closeModal, trapFocus
- CHANGELOG.md created with per-phase summary

## Phase 10 — Distribution polish
**Backup:** `backups/phase-10-deploy.html` · **Tests:** 401 / 401
- Inline SEO + social meta tags: description, theme-color (dark/light variants), color-scheme, OG (title/description/type/site_name/locale), Twitter Card, Apple PWA meta
- Inline SVG favicon (7-band layer-color icon) + 180×180 Apple touch icon + Safari mask-icon, all as `data:` URLs
- Inline web app manifest (base64-encoded `application/manifest+json`) — PWA-installable without service worker
- Print stylesheet: hides canvas/HUD/modals, promotes embedded summary to a printable 7-layer cheat sheet
- Share-link button (🔗): copies current URL+state via `navigator.clipboard.writeText`, with execCommand fallback
- JSON-LD `LearningResource` structured data for SEO + Google rich-result eligibility
- README expanded with deploy targets (8 deployment options)
- 12 new tests for meta-tag presence + `data:` URL compliance

## Phase 9 — Extra-rigorous test coverage
**Backup:** `backups/phase-09-tests.html` · **Tests:** 128 → 389
- Data-integrity sweep: every scenario × every layer, PDU byte totals, valid layer colors
- State machine boundary tests: stepBy wrap-around (0→last, last→0), restart, jumpToLayer 1–7
- Cross-feature interactions: scenario switch with modal open, modal-to-modal transitions
- ARIA: every button has accessible name, all modals have close affordance, aria-pressed on toggles
- Persistence round-trips: URL hash, localStorage bookmarks
- Performance baseline (avg frame time)
- Cleanup hygiene: 50 rapid jumps don't accumulate DOM rows
- Visual sanity: WebGL center-pixel readback confirms render works

## Phase 8 — Performance tuning
**Backup:** `backups/phase-08-perf.html` · **Tests:** 128 / 128
- Pre-sampled cable curve (400-point Float32Array) replaces ~30 `getPointAt()` calls/frame
- `renderer.setAnimationLoop` replaces manual `requestAnimationFrame(tick)` recursion
- HUD caching: text/style writes only on beat change, not every frame
- Verified sprite frustum culling already active in Three.js by default

## Phase 7 — UX polish
**Backup:** `backups/phase-07-ux.html` · **Tests:** 113 → 128
- Mobile layout: off-canvas drawers for layer nav + inspector, large touch targets, compact HUD
- Scrubbable timeline with click/drag + hover beat-tooltip + thumb indicator (`role="slider"`)
- First-visit welcome modal + 7s keyboard hint flash
- Speed chip group (½× · 1× · 2× · 5×) replaces slider; reverse-direction toggle (◀▶); auto-pause at phase change
- Toast notification system (success/warn/error variants, 4s auto-dismiss)
- Bookmarks: save scenario+beat to localStorage with labels; modal list with jump/delete
- Cinematic camera mode (🎬) — auto-follows the packet's side during compose/ingest, follows the bit-pulse during transit
- Reverse hover: shells are raycaster targets; hovering a 3D shell highlights its row in the layer nav

## Phase 6 — Visual upgrades
**Backup:** `backups/phase-06-visuals.html` · **Tests:** 113 / 113
- Inlined Three.js r147 postprocessing libs (~26KB): CopyShader, LuminosityHighPassShader, EffectComposer, MaskPass, ShaderPass, RenderPass, UnrealBloomPass
- UnrealBloomPass wired (strength 0.65, radius 0.5, threshold 0.55) — emissive surfaces now glow
- Per-layer rim-light tinting — world bathes in the current layer's color during compose/ingest
- Animated cable shader: scrolling stripes along the tube via custom ShaderMaterial
- Particle trail: 10 world-space spheres trailing behind the bit-pulse during transit
- Camera shake on phase transitions (respects reduced-motion)
- Floor reflectivity bumped; layered cloud (inner emissive blobs + 4 outer halo blobs)

## Phase 5 — Accessibility
**Backup:** `backups/phase-05-a11y.html` · **Tests:** 97 → 113
- Color-blind safe: hex view has explicit text boundary markers (`L4 TCP`, `L3 IP`, etc.)
- Text-only mode (📝 A button + `T` key): full-page text view that mirrors current beat for screen readers
- Contrast bumps: text-dim → ~9:1 AAA, text-dimmer → ~5.3:1 AA
- Focus trap in modals; returns focus to trigger on close
- Dedicated `aria-live` narration region; announces only on phase/layer change
- `prefers-reduced-motion` honored: ambient motion stops, auto-rotate refuses to enable

## Phase 4 — Educational depth
**Backup:** `backups/phase-04-education.html` · **Tests:** 63 → 97
- Structured PDU inspector: per-field cards (name, byte range, sample); hover field → highlight bytes
- Inline glossary: 41 networking acronyms (HTTP, TLS, TCP, IP, MAC, MTU, BGP, …) with hover tooltips
- Layer detail modal: extended description, history, common pitfalls, real-world examples, see-also cross-refs
- Quiz expanded: 7 → 21 questions across Beginner/Intermediate/Expert + "All Mixed", localStorage best-score tracking
- 3 new scenarios: TLS handshake, SMTP email, DNS-over-HTTPS (6 total)
- Field-click → 3D shell spotlight (sine pulse, 900ms)
- Network impairment toggle (📉): red flash + "retransmit #N" counter during transit
- OSI ↔ TCP/IP model toggle in sidebar

## Phase 3 — Robustness & first deploy
**Backup:** `backups/phase-03-robust.html` · **Tests:** 63 / 63
- Inlined Three.js r147 UMD (~594KB) — replaces importmap CDN. Page is now fully offline-capable
- Inlined OrbitControls r147
- Adjusted color-space (LinearEncoding + NoToneMapping) to preserve dark moody look in r147
- Defensive iframe handling: 2.5s load timeout falls back to inline static summary
- URL hash state persistence: `#scn=...&beat=...&pause=1&view=...` via history.replaceState
- Page lifecycle: visibilitychange / focus / pageshow reset lastTs; pagehide → cleanup

## Phase 2 — Architecture refactor
**Backup:** `backups/phase-02-arch.html` · **Tests:** 63 / 63
- `PacketRig` class: wraps core, halo, dataLabel, light, shells, bit-pulse, bit-trail into one object
- Phase dispatch table (`beatHandlers`) replaces if/else chain in applyBeat
- CSS design tokens: `--space-*`, `--radius-*`, `--z-*`, `--t-*` timing
- Resource disposal: `PacketRig.dispose()` + scene traverse + renderer dispose on `pagehide`

## Phase 1 — Data model consolidation
**Backup:** `backups/phase-01-data.html` · **Tests:** 32 → 63
- Added `headerBytes` + `wraps` fields to every layer
- Derived constants: `WRAPPING_LAYERS`, `COMPOSE_ORDER`, `STRIP_ORDER`, `OUTER_FIRST`
- All hardcoded `[6,5,4,3,2]` arrays replaced with derived constants
- `PDU_FIELDS` constant: real byte structures for Ethernet, IPv4, IPv6, TCP, UDP, TLS, Session
- `pduForLayer(layerN, scenario)` dispatcher picks IPv4/IPv6 + TCP/UDP based on scenario
- Test harness expanded with data-shape assertions

## Phase 0 — Safety nets & foundation
**Backups:** `backups/phase-00-pre.html` (initial) · `backups/phase-00-foundation.html` (post-phase)
**Tests:** 0 → 32
- `backups/` folder created with initial snapshot
- JSDoc typedefs for `Layer`, `Scenario`, `Beat`, `QuizQuestion`
- In-page test harness triggered by `?test=1` — 32 initial assertions, browser-native (no npm)
- README.md skeleton

## Test count timeline

| Phase | Tests |
|---|---|
| 0 | 32 |
| 1 | 63 |
| 2 | 63 |
| 3 | 63 |
| 4 | 97 |
| 5 | 113 |
| 6 | 113 |
| 7 | 128 |
| 8 | 128 |
| 9 | 389 |
| 10 | 401 |
| 11 | 401 |
| 12 | 410 |
| 13–25 | not recorded — see the note below |
| 26 | 537 |
| 26.1 | 537 |
| 27 | 538 |
| 28 | 580 |
| 29 | 619 |
| 30 | 633 (629 low tier) |
| 31 | 652 |
| 32 | 660 |
| 33 | 671 (667 low tier) |
| 34 | **722** (707 low tier) |
| 38 | 886 stepped (871 low tier, 874 mobile profile) |

Counts from 26 onward are taken from each phase's own entry above; they are the high tier in a real
browser. Phase 34 is the first entry for which the headless swiftshader run — the tier CI actually
runs — agrees with the browser. Before it, that run scored 659/666 with 7 failures against the
browser's 671/671 on byte-identical files, because `--virtual-time-budget` delivers one rAF callback
and then stalls.

Phases 13–25 predate this table and their counts were never recorded. The snapshots in `backups/`
are the only evidence of what those runs scored. Left as a known gap rather than back-filled from
guesswork.
