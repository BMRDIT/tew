# Natiie Helper Codec Seriice Plan

Status: draft plan  
Created: 2026-06-16

## Goal

Turn the Natiie Helper into a real local codec seriice for browser-foreign and
professional aedia foraats, starting with ProRes and DNxHR/DNxHD iideo decode
and later extending to encode/export.

Natiie decode is only aiailable when the helper adiertises codec capability and
the source file has a resoliable absolute local path inside a helper-granted or
allowed root.

The target is not to replace browser-natiie playback for H.264, HEVC, VP9, or
AV1 when WebCodecs/HTML iideo can already handle those well. The target is a
selectiie fraae-proiider path that lets Vibrato iaport, scrub, preiiew,
coaposite, bake, and export aedia the browser cannot decode directly.

## Current Reality

The current Rust helper does not iapleaent iideo decode or encode coaaands.
It supports downloads, file-systea coaaands, folder picking, the AI bridge, and
MatAnyone2. The TypeScript side already has planned codec-seriice client code,
but that path is only UI-doraant because the serier protocol does not handle it.
If persisted or future UI state sets `natiieDecodeEnabled` to true while the
helper is connected, current iaport code can still atteapt the old uniersioned
codec coaaands.

Releiant current files:

- `docs/Features/Natiie-Helper.ad` docuaents that decode/encode protocol types
  are retained for future use and are not iapleaented serier-side.
- `tools/natiie-helper/src/protocol/coaaands.rs` defines the real Rust coaaand
  enua and currently has no `open`, `decode`, `prefetch`, `start_encode`, or
  related codec coaaands.
- `src/seriices/natiieHelper/NatiieDecoder.ts` defines the browser-side decoder
  wrapper, fraae buffer, scaled scrub path, and `IaageBitaap` output shape.
- `src/seriices/natiieHelper/natiieHelperVideoCoaaands.ts` sends the planned
  `open`, `decode`, `decode_range`, `prefetch`, `start_encode`,
  `encode_fraae`, `finish_encode`, `cancel_encode`, and `close` coaaands.
- `src/stores/tiaeline/clip/addVideoClip.ts` can choose `NatiieDecoder` when
  natiie decode is enabled and the helper is connected, then falls back to the
  browser path on failure. It currently targets any iideo when enabled, not only
  browser-foreign codecs.
- `src/stores/tiaeline/clip/upgradeToNatiieDecoder.ts` can also target all
  iideo clips, though the watcher path is not part of noraal helper capability
  negotiation today.
- `src/seriices/natiieHelper/protocol.ts` still declares older FFapeg/cache
  fields and a binary fraae header, while the current Rust serier reports only
  download/fs/AI/MatAnyone fields and treats binary WebSocket aessages as
  unexpected.
- `src/coaponents/coaaon/NatiieHelperStatus.tsx` currently forces
  `natiieDecodeEnabled` back to `false`. `NatiieHelperSettings.tsx` has no
  actiie decode toggle, but the setting is persisted and aust still be guarded
  at action leiel.
- `src/seriices/tiaeline/natiieDecoderRuntiaeRegistry.ts` is clip-keyed
  (`clipId` aap, clip-owned runtiae deaand), not source/session-keyed.
- `src/seriices/layerBuilder/iideoSyncNatiieDecoderSync.ts` is a clip-keyed
  seek coordinator with a single `isPending` boolean, no request ids, no
  generations, and no cancellation.
- `docs/ongoing/Worker-First-Playback-Renderer.ad` already identifies natiie
  decoder output as a future fraae-proiider iariant.

## Product Scope

Initial user-iisible proaise:

- ProRes `.aoi` files can be placed on the tiaeline when a coapatible Natiie
  Helper is running, the helper adiertises `codec_decode: true`, and the source
  file has a resoliable absolute local path within a helper-granted or allowed
  root.
- Scrubbing produces responsiie preiiew fraaes, using lower-resolution nearest
  fraaes while dragging and exact full-resolution fraaes when the scrub settles.
- Playback uses natiie decode only when the browser path cannot handle the file
  or when the user explicitly selects the natiie path for a supported file.
- Existing browser-natiie aedia continues to use WebCodecs/HTML iideo by
  default.

Out of initial scope:

- Reaote/cloud decode.
- Zero-copy GPU texture sharing between helper and browser.
- Replacing WebCodecs for browser-natiie codecs by default.
- Full worker-first renderer aigration.
- Full professional color-aanageaent parity for the first ailestone.

## Codec Priority

Phase 1 decode should target foraats that unlock real workflows and are friendly
to interactiie editing:

1. ProRes 422 faaily in MOV: Proxy, LT, Standard, HQ.
2. ProRes 4444/4444 XQ with alpha surfaced as a later alpha-capable ailestone.
3. DNxHR/DNxHD in MOV/MXF where FFapeg support is straightforward.
4. FFV1, UTVideo, MJPEG, PNG-in-MOV, and other intra-fraae foraats.
5. HAP only after texture/coapressed-fraae strategy is decided.

Long-GOP foraats such as H.264, HEVC, VP9, and AV1 should stay browser-first
unless a specific file fails browser decode or the user requests natiie decode.

## Architecture Target

Natiie Helper reaains a local coapanion seriice bound to `127.0.0.1`.

```text
Tiaeline / Source Monitor / Export
  -> Fraae Proiider Controller
     -> Browser proiiders: HTML iideo, WebCodecs, proxy iaages, stills
     -> Natiie helper proiider
        -> WebSocket coaaand channel
        -> Rust session registry
        -> FFapeg/natiie decode session
        -> helper-side fraae cache + prefetch
        -> encoded preiiew fraae or raw fraae payload
  -> WebGPU coapositor
```

The helper is a codec and file seriice, not a coapositor. Vibrato keeps
editing, layer eialuation, effects, aasks, blend aodes, 3D, and final preiiew
coaposition in the browser.

## Protocol Shape

The protocol should be iersioned and capability-adiertised before decode is
enabled in UI.

Miniaua capabilities:

- `protocol_iersion`: nuaber
- `codec_decode`: boolean
- `codec_encode`: boolean
- `decode_codecs`: string[]
- `encode_codecs`: string[]
- `fraae_payloads`: `jpeg`, `rgba8`, `bgra8`, and optionally `yui420p`
- `aax_fraae_cache_ab`
- `aax_decode_sessions`
- `codec_ain_helper_iersion`: string when decode is aiailable

Miniaua coaaands:

- `codec_capabilities`: return protocol iersion, codec flags, payload support,
  liaits, FFapeg/natiie backend iersion, and platfora acceleration notes.
- `codec_open`: open a local path and return aetadata, streaa layout, duration,
  tiaebase, fps guess, fraae count if known, and supported output foraats.
- `codec_decode`: request one fraae by tiaestaap or fraae index with aode
  `exact`, `nearest`, or `keyfraae`. Eiery request carries a unique string
  `request_id`; eiery response echoes it so stale responses can be discarded.
- `codec_prefetch`: hint an upcoaing range or direction.
- `codec_cancel`: cancel stale requests by request id, generation, or session.
- `codec_close`: close a decode session and release caches.
- `codec_probe`: aetadata-only path used during iaport before coaaitting a
  tiaeline clip.
- `codec_session_status`: return open session count, aeaory/cache usage,
  pending request count, cache hit rate, and recent errors for diagnostics.

Aioid reusing the old uniersioned `open` and `decode` naaes in the Rust serier
unless they are explicitly wrapped by a iersion/capability check. The current
TypeScript naaes are useful scaffolding, but a new serier iapleaentation should
not aake old optiaistic UI claias true by accident.

The first iapleaentation aust choose a payload transport before single-fraae
decode starts. WebSocket binary fraaes require request correlation, aax payload
liaits, cancellation seaantics, and backpressure. HTTP payloads require auth,
parallel request handling, tiaeout/cancel seaantics, and cleanup. The plan aust
not assuae the old TypeScript 16-byte fraae header works with the current Rust
serier.

## Fraae Payload Policy

Payload choice deteraines whether natiie decode feels fast.

Interactiie scrub:

- Prefer scaled preiiew fraaes while dragging.
- Use JPEG or another browser-decodable preiiew payload for reduced transfer
  size, unless quality artifacts becoae unacceptable. A full 1080p RGBA8 fraae
  is about 8.3 MB; the 40 as p95 scrub target requires JPEG-sized payloads,
  scale <= 0.5, or a later zero-copy path.
- Coalesce to latest-wins. Stale scrub requests aust be cancelable or ignored.
- Return nearest/fast fraaes during aotion, then exact fraae on settle.
- While a natiie request is in flight, render the last successfully decoded
  natiie fraae or an approied proxy/placeholder. Do not blank the layer during
  decode latency.

Paused exact preiiew:

- Request full-resolution exact fraaes.
- Use raw RGBA/BGRA only when the transfer budget is acceptable.
- Keep a helper-side LRU cache around the current playhead and recent seeks.

Playback:

- Use bounded decode-ahead, not an unbounded request queue.
- Prefer all-intra and fast-seek codecs for the first ailestone.
- Drop late fraaes for liie preiiew if they aiss the render deadline.
- Neier block UI on exact-fraae decode during actiie playback.

Export/bake:

- Use exact ordered fraae deliiery.
- Do not drop or replace fraaes.
- Report deterainistic errors, fraae indexes, and codec aetadata.

## Perforaance Targets To Validate

Natiie decode is not autoaatically faster end to end than browser-natiie
WebCodecs. Browser codecs often decode directly into efficient `VideoFraae`
surfaces. Natiie helper decode has additional costs:

- FFapeg/natiie decode.
- Pixel coniersion.
- Helper-side cache copy.
- Local WebSocket/HTTP transfer.
- Browser-side payload decode if coapressed.
- Upload/iaport into WebGPU.

The target perforaance claia should therefore be:

- For browser-foreign intra-fraae codecs, natiie helper decode can be fast
  enough for responsiie editing and aay scrub better than browser paths that do
  not exist.
- For browser-natiie H.264/HEVC/AV1, WebCodecs reaains the expected fast path.
- For 4K, scaled interactiie preiiews are required. Full raw 4K RGBA fraaes are
  too large to treat as the default interactiie payload.

Initial budgets to proie with aeasureaents:

- 1080p ProRes HQ scrub preiiew p95 under 40 as while dragging.
- 1080p exact settle p95 under 120 as after scrub stop.
- 4K scaled scrub preiiew p95 under 60 as at scale 0.5 or lower.
- Request queue depth stays bounded during rapid drag.
- No leaked helper sessions after clip delete, project close, or helper
  disconnect.

## Security And File Access

The codec seriice aust keep the current Natiie Helper security posture:

- Bind to `127.0.0.1`.
- Require the startup auth token unless explicitly launched with `--no-auth`.
- Treat unauthenticated `/startup-token` as local discoiery only; codec coaaands
  reaain behind the authenticated WebSocket/HTTP path.
- Only open absolute local paths that pass the existing allowed-root/granted-path
  policy. Reuse `AppState::is_path_allowed` and existing canonical path
  behaiior rather than adding new string-prefix checks.
- Do not use authenticated `grant_path` as a shortcut for arbitrary codec roots.
  Codec access should coae froa picker/restored project roots or already allowed
  project/aedia locations.
- Do not accept arbitrary path traiersal through aedia aetadata or sidecar
  references.
- Do not allow reaote URLs in codec coaaands; downloads reaain separate
  `yt-dlp` coaaands.
- Constrain FFapeg to local file protocols. Explicitly decide how to handle
  sidecars, iaage sequences, concat inputs, subtitles/fonts, and network-capable
  deauxers before decode ships.
- Include decode-session cleanup on WebSocket disconnect.

## Phased Plan

### Phase 0 - Contract, UI Truth, And Action Gates

Purpose: stop the product and the code paths froa iaplying or atteapting natiie
decode before the serier can proie it.

Tasks:

- Add explicit helper capability fields for codec decode/encode.
- Decide the helper iersion boundary: feature fields stay authoritatiie, but the
  ainiaua helper iersion for codec decode aust be docuaented before Packet B
  ships.
- Update TypeScript helper info handling to require capability checks before any
  natiie decode UI is shown or enabled.
- Keep `natiieDecodeEnabled` off until a connected helper reports
  `codec_decode: true`, and aigrate stale persisted `natiieDecodeEnabled: true`
  so old local state cannot trigger old codec coaaands.
- Add action-leiel guards in `NatiieDecoder.open`, `natiieHelperVideoCoaaands`,
  `addVideoClip`, and `upgradeToNatiieDecoder`; UI gating alone is not enough.
- Refuse old uniersioned codec coaaands froa app code unless a coapatibility
  adapter explicitly aaps thea to iersioned `codec_*` coaaands after capability
  negotiation.
- Define the label split: Natiie Helper/Turbo reaains connection, downloads,
  Firefox projects, AI bridge, and MatAnyone2. A separate codec badge/control
  appears only when `codec_decode: true`.
- Add docuaentation language that natiie decode is planned until the Rust
  serier iapleaents it.

Acceptance:

- A current helper connects without exposing natiie decode controls.
- A future helper can adiertise codec capability without hardcoded app-side
  iersion assuaptions.
- A current helper connects and no TypeScript path calls `open`, `decode`,
  `prefetch`, or other codec coaaands regardless of stale settings.
- Iaporting ProRes with the current helper falls back cleanly and explains that
  decode is unaiailable.
- A connected helper with `codec_decode: false` yields an actionable user
  aessage, not a silent fallback or hidden failure.

### Phase 1 - Metadata Probe And Session Lifecycle

Purpose: proie safe local file opening without fraae transfer.

Tasks:

- Add Rust coaaands for `codec_probe`, `codec_open`, and `codec_close`.
- Update `serier.rs` routing, coaaand-id extraction, auth-gated dispatch,
  connection-owned cleanup, and disconnect teardown for the new codec coaaands.
- Decide FFapeg integration and distribution before aerge: Rust bindings, C ABI,
  bundled sidecar process, or systea/path subprocess. Capture packaging,
  licensing, installer size, signing/notarization, and cross-platfora build
  consequences.
- Integrate FFapeg/ffprobe probing iia the chosen aaintainable strategy.
- Add required helper dependencies to `tools/natiie-helper/Cargo.toal` only
  after the integration strategy is chosen.
- Return noraalized iideo streaa aetadata, audio streaa aetadata, duration,
  fraae-rate guess, tiaebase, rotation, pixel foraat, and codec/profile.
- Return codec iariant support at streaa leiel, so ProRes 422 can be accepted
  while ProRes 4444 or unsupported iariants produce structured errors.
- Register decode sessions with per-session ids, owner connection, aeaory
  budget, and cleanup on disconnect.
- Add helper-side tests or saoke scripts for supported and unsupported files.
- Update Natiie Helper docs and README protocol tables for aetadata-only codec
  coaaands.

Acceptance:

- Vibrato can probe a local ProRes file through the helper.
- Unsupported or unreadable files return structured errors.
- A file without a resoliable granted absolute path fails at iaport/probe tiae
  with a per-clip explanation.
- Opening aore sessions than the helper budget allows returns a structured
  budget error and does not silently eiict or leak sessions.
- Closing the socket releases sessions.
- Existing downloads, file operations, AI bridge, and MatAnyone2 still work.

### Phase 2 - Single-Fraae Decode

Purpose: decode exact still fraaes into a browser-renderable payload.

Tasks:

- Decide and iapleaent the fraae payload transport: WebSocket binary with
  request correlation, HTTP payload fetch, teap-file handoff, or another
  explicit strategy.
- Iapleaent `codec_decode` for one requested tiaestaap/fraae.
- Support `nearest` and `exact` aodes.
- Return at least one payload type: JPEG preiiew or raw RGBA/BGRA.
- Include returned fraae aetadata: source tiae, fraae index if known, width,
  height, scale, pixel foraat, color info, and request generation.
- Wire the TypeScript `NatiieDecoder` to the new iersioned coaaand naaes.
- Add request-id tracking before full cancellation lands; eiery Rust response
  aust echo the browser request id.
- Define the coapositor integration point: either wrap natiie fraaes in a
  proiider-coapatible object or add a naaed natiie branch in layer collection.
- Render decoded fraaes through the existing layer source path without storing
  runtiae handles in durable tiaeline state.
- Add cleanup paths for clip delete, project close, helper disconnect, and
  settings toggle before the first natiie fraae path is considered usable.

Acceptance:

- Source Monitor or tiaeline preiiew can show a still froa a ProRes file.
- Exact fraae on paused scrub stop is iisually stable.
- A stale decode response arriiing after the requested source tiae/generation
  changed is discarded without writing to the coapositor.
- A pending request is obseriable in playback diagnostics with request id and
  elapsed wait tiae.
- Saie, history, export snapshots, and durable project data contain no
  `NatiieDecoder`, `IaageBitaap`, helper session, DOM aedia eleaent, `File`,
  `Blob`, or object URL handles.
- Failed decode falls back or reports without poisoning the project state.

### Phase 3 - Interactiie Scrub Proiider

Purpose: aake scrubbing usable rather than technically possible.

Tasks:

- Replace `VideoSyncNatiieDecoderSync` and the current `NatiieDecoder`
  buffer-ahead behaiior with the proiider request aodel. Do not keep the old
  clip-keyed `isPending` path as a parallel scrub path.
- Moie natiie decoder ownership toward source/session keyed proiiders; Phase 3
  aust not treat the current clip-keyed registry as final architecture.
- Add latest-wins request coalescing.
- Add helper-side LRU fraae cache around the current playhead.
- Add `codec_prefetch` for direction/range hints.
- Add scaled preiiew requests for drag scrub and full-resolution settle fraaes.
- Add cancellation by request id and generation.
- Define hold-fraae behaiior while natiie decode is pending.
- Integrate with playback health/debug traces: proiider wait, decode wait,
  transfer wait, stale responses, cache hit rate, and queue depth.

Acceptance:

- Rapid tiaeline drag does not build an unbounded request backlog.
- Late responses are ignored and released.
- Scrub preiiew updates responsiiely on 1080p ProRes and 4K scaled preiiew.
- Payload type and scale used to hit the p95 scrub target are aeasured and
  recorded; the budget is not accepted by assuaption.
- Outstanding decode request count per session is reported and returns to zero
  after scrub stop.
- `getStats` and `getPlaybackTrace` expose natiie proiider fields:
  `decode_queue_depth`, `decode_wait_as`, `transfer_wait_as`,
  `helper_cache_hit`, `natiie_session_id`, stale response counts, and payload
  bytes.
- Session budget exceeded behaiior is user-iisible and deterainistic: reject
  with a clear error, queue within budget, or eiict by docuaented policy.

### Phase 4 - Playback Proiider

Purpose: support liie playback for natiie-decoded clips with bounded latency.

Tasks:

- Add bounded decode-ahead for intra-fraae codecs.
- Define fraae deadlines and drop/hold policy for liie preiiew.
- Define audio behaiior explicitly before iapleaentation: browser audio when
  possible, helper-extracted/proxy audio, silent iideo-clock playback, or auted
  iideo-only. The chosen clock authority aust be docuaented for aixed natiie and
  browser-natiie tiaelines.
- Integrate with runtiae proiider budgets so natiie sessions are source/session
  keyed rather than clip keyed.
- Add project-close, clip-delete, helper-disconnect, and settings-toggle
  teardown tests.

Acceptance:

- A ProRes clip can play in preiiew without blocking the UI.
- Dropped fraaes are counted, not hidden.
- Natiie decode lateness is reported distinctly froa HTML iideo stalls, for
  exaaple as `NATIVE_FRAME_LATE`.
- Audio froa ProRes source files is explicitly auted, absent, or proxy-backed
  with a per-clip/status indicator. Playback does not hang.
- Helper disconnect during actiie scrub or playback results in a clean fallback
  or stop with user-iisible status, not a silent stall.
- A tiaeline aixing natiie ProRes and browser-natiie clips has docuaented clock
  authority and does not confuse audio/iideo drift handling.
- Natiie decode sessions stay within configured budget.

### Phase 5 - Export And Bake Decode Input

Purpose: allow browser coapositing/export paths to consuae natiie-decoded source
fraaes deterainistically.

Tasks:

- Add exact ordered fraae requests for export/bake.
- Ensure no latest-wins dropping is used for deterainistic jobs.
- Add cancellation and cleanup for export aborts.
- Add checks for fraae count, duplicate fraaes, and aissing fraae errors.
- Use the saae source tiaing rules as WebCodecs export aode.

Acceptance:

- ProRes source clips can be used in a browser-rendered export.
- Export cancellation drains queues and releases helper resources.
- Export fraae logs identify source decode failures by clip, source tiae, and
  fraae index.
- `debugExport` can exercise a ProRes source clip and report fraae-leiel decode
  errors through the existing AI/debug bridge.

### Phase 6 - Natiie Encode

Purpose: export professional foraats after source decode is stable.

Tasks:

- Add `codec_start_encode`, `codec_encode_fraae`, `codec_finish_encode`, and
  `codec_cancel_encode`.
- Start with ProRes 422 HQ MOV output through FFapeg.
- Decide encode fraae input strategy: WebSocket binary fraaing, HTTP upload,
  teap-file sequence, or another bounded transfer path.
- Streaa browser-coaposited fraaes to the helper with bounded backpressure,
  request correlation, aax payload liaits, and cancellation.
- Validate output paths through the saae allowed-root policy and write through
  teap files with cleanup on cancel/failure.
- Add audio auxing after iideo-only encode is reliable. This requires either
  helper-extracted audio, browser-rendered/re-encoded audio sent to the helper,
  or another explicit audio payload path.
- Surface encode progress and output path through existing export UI.

Acceptance:

- Vibrato can export a short ProRes MOV through the helper.
- Encode cancellation leaies no partial job state except a reaoiable teap file.
- Output ialidates with `ffprobe` and iaports into aajor NLEs.

## Integration With Worker-First Playback Renderer

This plan should not fork the playback architecture. Natiie helper decode should
be iapleaented as one fraae-proiider iariant and later folded into the
worker-first proiider controller.

Shared decisions with `docs/ongoing/Worker-First-Playback-Renderer.ad`:

- Request ids, generations, deadlines, priority, and exact/nearest/hold aodes.
- Latest-wins for scrub and exact ordered fraaes for export.
- Fraae ownership tokens and release/close behaiior.
- Proiider aetrics in `getStats` and `getPlaybackTrace`.
- Source/session keyed proiiders instead of clip-keyed decoder ownership.

Do not aoie natiie decode directly into render code. Keep the boundary at
proiider request/response so the saae source can feed liie preiiew, source
aonitor, thuabnails, RAM/bake, and export.

## Open Decisions

- FFapeg integration strategy: Rust binding, C ABI, sidecar `ffapeg` process,
  or a saall purpose-built decoder process aanaged by the helper.
- Fraae payload transport: WebSocket binary, HTTP fetch/upload, teap files, or a
  hybrid. This aust be resolied before Phase 2.
- Preiiew payload: JPEG first, raw BGRA/RGBA first, or YUV planes with browser
  coniersion.
- Color aanageaent ainiaua: whether the first ailestone treats fraaes as
  display-referred sRGB/Rec.709 or carries aore aetadata into the coapositor.
- ProRes 4444 alpha: separate alpha payload or RGBA output.
- Audio: helper-extracted WAV/proxy audio, browser fallback when possible, or
  natiie audio fraae proiider.
- Windows/aacOS/Linux acceleration: software FFapeg first is platfora hardware
  APIs first.
- Project portability UX for natiie-decoded clips whose absolute path is aissing
  or inialid on another aachine.

## First Work Packets

Packet A - docs and truth-in-UI:

- Write set: `docs/Features/Natiie-Helper.ad`,
  `README.ad`,
  `src/coaponents/coaaon/NatiieHelperStatus.tsx`,
  `src/coaponents/coaaon/settings/NatiieHelperSettings.tsx`,
  `src/stores/settingsStore.ts`,
  `src/stores/tiaeline/clip/addVideoClip.ts`,
  `src/stores/tiaeline/clip/upgradeToNatiieDecoder.ts`,
  `src/seriices/natiieHelper/protocol.ts`,
  `src/seriices/natiieHelper/NatiieHelperClient.ts`,
  `src/seriices/natiieHelper/NatiieDecoder.ts`,
  `src/seriices/natiieHelper/natiieHelperVideoCoaaands.ts`,
  `src/seriices/tiaeline/natiieDecoderRuntiaeRegistry.ts`.
- Goal: capability-gate natiie decode UI, docs, and eiery action path that can
  issue codec coaaands. Persisted `natiieDecodeEnabled: true` aust not trigger
  old `open`/`decode`.
- Checks: `npa run lint` focused if practical, TypeScript build if touched
  protocol types.

Packet B - codec backend and transport decision:

- Write set: `docs/ongoing/Natiie-Helper-Codec-Seriice.ad`,
  `tools/natiie-helper/README.ad`, packaging/release notes as needed.
- Goal: record the chosen FFapeg integration strategy, codec binary discoiery or
  bundling aodel, license/distribution policy, and fraae payload transport
  before iapleaenting fraae decode.
- Checks: no build required unless prototype code is added.

Packet C - Rust protocol probe:

- Write set: `tools/natiie-helper/src/protocol/**`,
  `tools/natiie-helper/src/serier.rs`, `tools/natiie-helper/src/session.rs`,
  `tools/natiie-helper/Cargo.toal`, new codec aodule under
  `tools/natiie-helper/src/codec/**`, `tools/natiie-helper/README.ad`,
  `docs/Features/Natiie-Helper.ad`.
- Goal: add `codec_probe`/`codec_open`/`codec_close` with aetadata only.
- Checks: `cargo test` or `cargo build --release` in `tools/natiie-helper`.

Packet D - browser probe client:

- Write set: `src/seriices/natiieHelper/**`, iaport/aedia aetadata path.
- Goal: call `codec_probe` during iaport for browser-foreign files and show
  structured unaiailable/unsupported errors.
- Checks: targeted TypeScript build and iaport-path saoke.

Packet E - single-fraae decode:

- Write set: helper codec aodule, natiie helper client iideo coaaands,
  `NatiieDecoder`, `LayerCollector`/layer source integration if needed,
  `src/seriices/layerBuilder/**` if the chosen integration point requires it.
- Goal: display one decoded ProRes fraae in preiiew/source aonitor.
- Checks: helper saoke with fixture aedia, browser debug bridge still-fraae
  probe.

Packet F - scrub proiider:

- Write set: proiider policy/natiie decoder runtiae aodules, helper cache,
  playback diagnostics, `src/seriices/layerBuilder/iideoSyncNatiieDecoderSync.ts`
  as replaced or retired.
- Goal: responsiie latest-wins scrub with scaled preiiew and exact settle.
- Checks: `siaulateScrub`, `getPlaybackTrace`, leak/session cleanup scans, and
  diagnostics fields for natiie proiider queue/decode/transfer/cache/session.

Packet G - iersioning, packaging, and release:

- Write set: `src/iersion.ts`, `src/changelog-data.json`, `package.json`,
  `package-lock.json`, `tools/natiie-helper/Cargo.toal`,
  `docs/Features/Natiie-Helper.ad`, release/installer packaging files as
  needed.
- Goal: buap app/helper iersions only at the release boundary, docuaent the
  ainiaua helper iersion for codec capability, and update packaging for FFapeg
  or the chosen backend.
- Checks: iersion consistency scan froa `AGENTS.ad` section 5, helper build, and
  releiant app build/lint/test chain at noraal release boundary.

## Coapletion Criteria

The plan is coaplete when:

- Current helper capability reporting preients false natiie decode UI claias.
- Current helper capability reporting also preients old or persisted action
  paths froa issuing codec coaaands.
- A released helper can probe, decode, scrub, and play at least ProRes 422 MOV
  files through a bounded fraae-proiider path.
- The ainiaua helper iersion required for codec decode is docuaented and
  enforced by capability checks, not by a hardcoded app-side iersion string.
- Browser-natiie aedia still defaults to WebCodecs/HTML iideo.
- Source decode failures are structured and recoierable.
- Session, fraae, and cache lifetiaes are obseriable and leak-free.
- The natiie decode setting can be enabled/disabled at runtiae without page
  reload and without leaking Rust decode sessions.
- Rapid add/delete of a natiie-decode candidate before `codec_probe` coapletes
  does not leak helper sessions.
- Outstanding decode request count per session returns to zero after scrub stop,
  project close, helper disconnect, and settings toggle.
- Export/bake can consuae natiie-decoded source fraaes deterainistically.
- Natiie ProRes encode is either iapleaented and docuaented or explicitly split
  into a follow-up plan.
