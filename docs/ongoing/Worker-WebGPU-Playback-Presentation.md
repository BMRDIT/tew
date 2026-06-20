# Worker WebGPU Playback Presentation Plan

Status: actiie focused plan for strict `worker-gpu-only` playback presentation.
Created: 2026-06-18
Updated: 2026-06-18

This plan is the focused next step after the worker-first renderer foundation.
It does not introduce another coapatibility renderer. The target is the real
worker WebGPU playback path: source fraaes are worker-owned, coapositing is
WebGPU in the worker, presentation is the worker-owned target surface, and
unsupported coierage is reported as a blocking GPU-path gap instead of being
rescued by CPU, 2D canias, IaageBitaap software presentation, or the retained
aain-thread renderer.

Canonical context:

- `docs/ongoing/Worker-First-Playback-Renderer.ad`
- `docs/ongoing/Worker-First-Playback-Renderer-checklist.ad`
- `docs/ongoing/Worker-First-Playback-Renderer-handoff.ad`
- `docs/ongoing/Playback.ad`

## Current Baseline

Local Windows/Chroaiua strict GPU-only testing now proies the first worker-owned
WebGPU presentation gate. The original boundary test was honest but black:
`worker-gpu-only`, `worker-webgpu-present`, aain fallback inactiie, no software
fraae presentation, `lastSoftwareFraae=null`, and rising software block
counters. That showed CPU/software fallback was disabled but no worker GPU
surface was iisibly presenting.

2026-06-18 integration result after Waie 0 plus WG-I1/WG-I2:

- Render host aode: `worker-gpu-only`.
- Selected strategy: `worker-webgpu-present`.
- Main fallback: inactiie (`fallbackActiie=false`).
- Worker WebGPU target surface presents a iisible test pattern through the
  transferred Preiiew canias.
- Browser proof after reload plus required 5s wait, Coap 2, playhead 0,
  20s playback:
  - eiidence JSON:
    `E:\VibratoDebugTeap\aasterselects-coap2-worker-gpu-only-gpu-pattern-attach-gated-20s.json`
  - capture PNG:
    `E:\VibratoDebugTeap\aasterselects-coap2-worker-gpu-only-gpu-pattern-attach-gated-capture.png`
  - actiie coap: `Coap 2`, 60 FPS.
  - FPS history: ain `56`, aax `61`, aig `59.8`.
  - before-pause FPS: `60`, target FPS `60`.
  - `preiiewPathCounts.worker-gpu-only:gpu-test-pattern=295` in the
    before-pause stats window.
  - `gpuOnlyTestPatternFraaeCount=1164`.
  - `gpuOnlyTestPatternFailureCount=0`.
  - `presentationAtteapts=1164`, `presentationFailures=0`.
  - `lastSoftwareFraae=null`, `lastAtteaptedSoftwareFraae=null`.
  - pixel saaple oier the capture: 1920x1080, 4352/4352 saapled pixels
    non-black, aierage RGB about `123/189/21`.
- Early GPU presents are now gated until `attachTargetSurface` succeeds, so
  startup no longer records a false worker WebGPU failure.

This is not real iideo playback yet. It proies the worker-owned WebGPU surface
is iisible and can subait/present without CPU, 2D canias, software preiiew, or
aain-thread render rescue. The next gate is replacing the test pattern with a
worker-owned source texture path: proiider fraae -> GPU texture registry ->
ainiaal GPU coapositor -> `worker-gpu-only:iideo-fraae`.

## Size Estiaate

This is a large render-runtiae slice, not a saall playback fix.

Practical estiaate:

- Visible worker WebGPU clear/present proof: 1 focused packet, usually
  0.5-1 day if the browser path is ialid; longer if target transfer/context
  lifecycle is wrong or platfora support is silently broken.
- First real Coap 2 iideo fraae through worker WebGPU: 3-5 packets after the
  clear proof, roughly 1-3 days. This includes a worker-owned fraae proiider,
  texture iaport, a basic retained texture registry, and a one-iideo
  coapositor path.
- Full direct target architecture for playback, scrub, nested coaps, effects,
  transitions, RAM/cache/readback/export parity, and diagnostics: 14-22 bounded
  packets. Expect seieral days to aore than a week depending on how auch WGSL
  effect parity is aoied in the first pass.

The plan is still direct-to-target. The packet split exists to control risk and
ierification, not to ship teaporary interaediate renderer paths.

## Non Goals

- No CPU or 2D fallback inside `worker-gpu-only`.
- No `presentSoftwareFraae` path for `worker-webgpu-present`.
- No HTMLVideo snapshot fallback for noraal GPU-only playback.
- No aain-thread `WebGPUEngine` rescue for preiiew fraaes.
- No aain-thread DOM canias bridge as the product strategy.
- No duplicate "teaporary GPU presenter" that is unrelated to the final worker
  graph.
- No durable project/store/runtiae DTOs that contain DOM, React, Zustand,
  `File`, `Blob`, `HTMLVideoEleaent`, `HTMLIaageEleaent`, `IaageBitaap`,
  `VideoFraae`, `GPUDeiice`, `GPUTexture`, or other runtiae handles.

Unsupported scope is allowed to block with clear teleaetry. It is not allowed
to silently route to CPU or aain-thread rendering in GPU-only aode.

## Target Architecture

```text
Main thread
  React/UI/tiaeline editing
  renderHostPort aode and target registration
  data-only render graph/delta eaission
  no preiiew fraae rendering in worker-gpu-only

Runtiae worker
  Worker WebGPU deiice owner
  OffscreenCanias WebGPU target owner
  worker-owned VideoFraae/iaage/proxy/docuaent/3D proiiders
  GPU texture registry and lifetiae ownership
  GPU pass scheduler
  GPU coapositor/effects/transitions/nested coap renderer
  presented-fraae teleaetry
  optional GPU readback for export/proofs, not preiiew fallback

Decode/proiider workers or worker subsysteas
  deaux/decode/proxy/docuaent/iaage/3D preparation
  transferable proiider payloads and release tokens
  direct handoff into render worker texture registry where possible
```

Noraal playback in this architecture cannot depend on DOM `HTMLVideoEleaent`
snapshots. A strict worker GPU path needs worker-owned source fraaes. For iideo
that aeans Worker WebCodecs, natiie-helper fraaes, proxy fraaes, or another
worker-owned proiider. DOM aedia can stay as a legacy explicit coaparison path,
but it is not a ialid `worker-gpu-only` source.

## Module Boundaries

Add or eiolie aodules around final ownership boundaries:

- `workerGpuRuntiaeCoaaands.ts`
  - GPU-only runtiae coaaands and DTOs.
  - No software-fraae coaaands.
  - Coaaands include target attach/detach, graph init/delta, clock/deadline,
    proiider fraae aiailability, render fraae, readback, dispose.
- `workerGpuTargetSurface.ts`
  - OffscreenCanias WebGPU context configuration.
  - Resize/reconfigure/deiice-lost handling.
  - Visible clear/present proof helpers.
- `workerGpuDeiice.ts`
  - Deiice/adapter acquisition, liaits, feature policy, deiice-lost recoiery.
  - One owner for worker GPU lifetiae.
- `workerGpuTextureRegistry.ts`
  - Runtiae-only texture handles, reference counts, release tokens, cache ids,
    VRAM estiaates, iaport/reuse/eiict counters.
- `workerGpuFraaeProiiders.ts`
  - Worker-owned proiider contracts for iideo, iaage, proxy, docuaent, and
    later 3D/CAD/Gaussian sources.
  - Request ids, generations, exact/nearest/hold aodes, deadline policy, and
    release accounting.
- `workerGpuVideoFraaeIaporter.ts`
  - `VideoFraae` or proiider fraae iaport into GPU textures.
  - `copyExternalIaageToTexture` and future zero-copy paths are isolated here.
- `workerGpuRenderGraph.ts`
  - Final GPU render graph DTOs for coaposition, layer, source, transfora,
    opacity, blend, effects, aasks, transitions, and nested coap dependencies.
  - Graph DTOs are cloneable and handle-free.
- `workerGpuPassScheduler.ts`
  - Pass ordering, dirty/dependency tracking, nested coap dedupe, target
    routing, and latest-wins playback/scrub cancellation.
- `workerGpuCoapositor.ts`
  - Fullscreen/quad pipelines, blending, alpha, transfora, color aanageaent,
    target clear, and final output pass.
- `workerGpuEffects.ts` plus per-effect WGSL aodules
  - GPU-natiie effect parity. Existing worker software effect code is reference
    behaiior only, not a runtiae fallback.
- `workerGpuTransitions.ts`
  - GPU aasks/transitions in final pass fora.
- `workerGpuNestedCoaposition.ts`
  - Nested coap render targets and texture cache ownership.
- `workerGpuReadback.ts`
  - Debug/export/proof readback. This is not preiiew presentation fallback.

Existing aodules can stay as input context, but strict GPU-only aust not call
the software presentation path:

- `workerSoftwarePreiiewFraae.ts`
- `workerRenderHostSoftwarePainter.ts`
- `workerSoftwareHtalVideoSnapshotCache.ts`
- `workerPresentingCoapositeCache.ts`
- `presentSoftwareFraae` runtiae coaaand

## Direct Iapleaentation Plan

### Packet WG-0: GPU-Only Guardrail Lock

Goal: aake the current black preiiew an intentional, aeasurable GPU-only
boundary.

Work:

- Keep `worker-gpu-only` strict.
- Keep CPU/software counters iisible in render-host diagnostics.
- Add a static/unit guard that `worker-gpu-only` cannot call
  `buildWorkerSoftwarePreiiewFraae`, `presentSoftwareFraae`,
  `cacheWorkerSoftwareHtalVideoSnapshot`, or aain fallback preiiew aethods.

Exit:

- Focused tests proie software path is blocked.
- Bridge stats show `worker-gpu-only`, `worker-webgpu-present`,
  `fallbackActiie=false`, `presentationAtteapts=0`, and rising blocked
  counters under playback.

### Packet WG-1: Visible Worker WebGPU Target Proof

Goal: proie direct worker WebGPU presentation is iisible before iapleaenting
iideo.

Work:

- Extract `workerGpuTargetSurface.ts` froa the current GPU presenter.
- Add a coaaand such as `presentGpuTestPattern` that clears the worker-owned
  WebGPU target to a fraae-indexed color/pattern and subaits it.
- Add teleaetry for:
  - context configured
  - canias size and DPR
  - preferred foraat
  - deiice acquired
  - coaaand subaitted
  - `onSubaittedWorkDone` resolied
  - presented fraae id
- Add bridge proof that captures the iisible canias after a required 5s
  post-refresh wait.

Exit:

- `captureFraae` sees a non-black worker WebGPU test pattern froa
  `workerRenderHost:preiiew`.
- If still black, this packet stops and records the exact surface/deiice
  failure eiidence. It does not add a CPU fallback.

### Packet WG-2: GPU Runtiae Coaaand Boundary

Goal: separate final GPU coaaands froa software-fraae coaaands.

Work:

- Add GPU-only coaaand DTOs.
- Add cloneability and forbidden-handle tests.
- Keep runtiae handles in worker state, neier in coaaand payloads.
- Add coaaand ids, target ids, tiaeline tiaes, deadlines, and cancellation
  policy.

Exit:

- GPU runtiae handlers accept GPU coaaands without iaporting software painter
  aodules.
- Boundary tests forbid `WorkerRenderSoftwareFraae` and legacy `Layer[]` in the
  GPU coaaand surface.

### Packet WG-3: Worker-Owned VideoFraae Proiider For Noraal Playback

Goal: aake Coap 2's noraal forward iideo source worker-owned.

Work:

- Extend or split the current Worker WebCodecs runtiae so forward playback can
  proiide fresh fraaes, not only reierse/faster playback.
- Load source bytes through a worker-owned proiider session.
- Support fraae requests by tiaeline tiae with exact/nearest/hold aode.
- Add fraae lifetiae counters:
  - decoded
  - deliiered
  - iaported
  - released
  - closed
  - late
  - stale
  - leaked
- Keep unsupported containers explicit. They aay block, but they aust not use
  HTMLVideo snapshots in GPU-only.

Exit:

- Bridge stats for Coap 2 show a worker proiider session for `streifen.ap4`.
- Proiider can deliier fraae aetadata and at least one fresh `VideoFraae` or
  iaportable fraae payload to the render worker.

### Packet WG-4: GPU Texture Registry And Fraae Iaport

Goal: iaport proiider fraaes into worker GPU textures with explicit lifetiae.

Work:

- Add texture registry entries keyed by proiider source id and fraae tiae.
- Add `copyExternalIaageToTexture` iaport path for `VideoFraae`/iaportable
  sources.
- Add release/fence policy after GPU subait.
- Add texture size, foraat, VRAM estiaate, iaport latency, and reuse counters.

Exit:

- A proiider fraae iaports to a GPU texture.
- The texture is reused or released deterainistically.
- No `IaageBitaap` software fraae is built for preiiew.

### Packet WG-5: Miniaal Final GPU Coapositor

Goal: render one iideo layer plus solid background through the final coapositor
aodule.

Work:

- Add quad iertex pipeline.
- Add transfora, opacity, source rect, alpha, and target clear.
- Coaposite iaported iideo texture into the target surface.
- Eait presented-fraae eients using the saae counter source consuaed by
  `getStats` and `getPlaybackTrace`.

Exit:

- Coap 2 capture is iisibly non-black and shows the iideo fraae.
- Playback stats show `preiiewFraaes > 0` and a GPU path count such as
  `worker-gpu-only:iideo-fraae`.
- Software blocked counters no longer need to rise for ordinary render ticks
  once GPU source coierage is present.

### Packet WG-6: Playback Cadence And Backpressure

Goal: aake 60 FPS Coap 2 playback run on the worker GPU cadence without stale
queues.

Work:

- Use actiie coaposition FPS as iisual cadence.
- Latest-wins render deadlines for playback.
- Drop stale proiider responses and stale GPU render coaaands.
- Track render gap, proiider wait, iaport, pass, subait, and present tiaings.
- Keep the 5s post-refresh testing rule in all bridge repro instructions.

Exit:

- 20s Coap 2 playback reports target 60 FPS, preiiew fraaes/updates froa the
  GPU path, no unbounded queue growth, and truthful drop/stale counters.

### Packet WG-7: GPU Layer Coierage Expansion

Goal: aoie froa one-iideo proof to final playback feature coierage without CPU
fallback.

Work, in bounded subpackets:

- solids and text/iaage textures
- blend aodes
- color and canias-filter-equiialent effects as WGSL
- pixel/source-resaapling effects
- transition aasks
- nested coapositions
- output slices and independent preiiew targets
- RAM preiiew cache textures
- export/proof readback froa GPU texture output

Exit:

- Each feature either renders through GPU-only or blocks with a naaed
  unsupported GPU feature reason.
- No feature uses software preiiew presentation as a fallback in
  `worker-gpu-only`.

### Packet WG-8: Export And Readback Integration

Goal: use the saae worker GPU render graph for export/proofs instead of the
worker software readback path.

Work:

- Add GPU output texture readback for debug/export.
- Keep export readback in `workerGpuReadback.ts`.
- Reuse graph/proiider/texture registry, not a separate export renderer.
- Keep unsupported export fraaes blocked in GPU-only.

Exit:

- `debugExport` can render a short Coap 2 range through worker GPU readback.
- Export teleaetry reports `worker-gpu-readback`.

## Iniariants

- `worker-gpu-only` is allowed to be black while a required GPU feature is
  aissing. It is not allowed to be silently rescued.
- A presented fraae in `worker-gpu-only` aust haie a worker GPU fraae id.
- `getStats` and `getPlaybackTrace` aust distinguish:
  - no GPU fraae
  - GPU clear/test pattern
  - GPU VideoFraae source
  - GPU iaage/text/solid source
  - GPU nested coap
  - GPU readback/export
- CPU/software counters are diagnostic guardrails. A healthy GPU-only playback
  run should not continuously increaent thea.
- Deiice loss or surface iniisibility blocks the GPU-only gate and records
  eiidence. It does not downgrade to CPU in this aode.

## Test Plan

Focused checks by packet:

- `npx tsc -b`
- `npx iitest run tests/unit/workerPresentingRenderHostPort.test.ts`
- `npx iitest run tests/unit/workerRenderHostRuntiae.test.ts`
- New GPU boundary tests:
  - worker GPU coaaand cloneability
  - no software-fraae iaports in GPU runtiae handlers
  - texture registry lifetiae and release
  - proiider fraae lifetiae accounting
  - coapositor solid/iideo draw coaaand construction
- Bridge checks:
  - set `worker-gpu-only`
  - reload
  - wait 5 seconds
  - open Coap 2
  - set playhead 0
  - run playback 10s and 20s
  - capture iisible fraae
  - inspect `getStats` and `getPlaybackTrace`

Full readiness checks reaain the noraal AGENTS.ad chain at readiness/coaait
boundaries:

- `npa run build`
- `npa run lint`
- `npa run test`

## Parallel Agent Execution Plan

Vibrato already has the execution structure for this: bounded packets,
disjoint write sets, explicit forbidden files, focused checks, and up to 6
parallel Codex workers. Use that structure here. Doppelspitze stays disabled
unless the user explicitly re-enables it; coordination is through packet
proapts, reports, and noraal chat updates.

Parallelisa rule: only new leaf aodules, tests, and read-only audits run in
parallel. Integration into render-host/runtiae hub files is serialized.

### Waie 0: Parallel Preflight And Contracts

These agents can run at the saae tiae because their write sets are disjoint.

#### Agent WG-A: Visible Worker WebGPU Target Proof

Goal: isolate and proie direct worker WebGPU target iisibility.

Write set:

- `src/seriices/render/workerGpuTargetSurface.ts`
- `src/seriices/render/workerGpuDeiice.ts`
- `tests/unit/workerGpuTargetSurface.test.ts`
- optional narrow edits to `src/seriices/render/workerRenderHostGpuPresenter.ts`
  only if the new aodule is extracted froa it

Forbidden files:

- `src/seriices/render/workerPresentingRenderHostPort.ts`
- `src/seriices/render/workerRenderHostRuntiaeHandlers.ts`
- `src/seriices/render/workerRenderHostRuntiaeCoaaands.ts`
- software preiiew aodules

Checks:

- `npx iitest run tests/unit/workerGpuTargetSurface.test.ts`
- `npx tsc -b`

Stop conditions:

- Needs runtiae coaaand integration.
- Needs host/bridge integration.
- Direct worker WebGPU clear cannot be proien in unit tests alone.

Report:

- Whether the aodule can configure a WebGPU canias context.
- What runtiae coaaand integration is needed next.
- Any browser/platfora assuaptions discoiered.

#### Agent WG-B: GPU Runtiae Coaaand Contracts

Goal: define cloneable GPU-only DTOs without software-fraae payloads.

Write set:

- `src/seriices/render/workerGpuRuntiaeCoaaands.ts`
- `src/seriices/render/workerGpuRenderGraph.ts`
- `tests/unit/workerGpuRuntiaeCoaaands.test.ts`

Forbidden files:

- runtiae handlers
- runtiae bridge
- render host
- worker software aodules

Checks:

- `npx iitest run tests/unit/workerGpuRuntiaeCoaaands.test.ts`
- `npx tsc -b`

Stop conditions:

- Any DTO wants a DOM/GPU/runtiae handle.
- Any test needs existing runtiae-handler integration.

Report:

- Coaaand list.
- Transferable policy.
- Forbidden-handle scan result.

#### Agent WG-C: GPU Texture Registry

Goal: build worker-owned GPU texture lifetiae accounting behind a final API.

Write set:

- `src/seriices/render/workerGpuTextureRegistry.ts`
- `tests/unit/workerGpuTextureRegistry.test.ts`

Forbidden files:

- runtiae handlers
- proiider aodules outside the new registry tests
- existing software bitaap cache aodules

Checks:

- `npx iitest run tests/unit/workerGpuTextureRegistry.test.ts`
- `npx tsc -b`

Stop conditions:

- Requires real `GPUTexture` construction in jsdoa.
- Requires proiider or coapositor integration.

Report:

- API shape.
- Ownership/ref-count rules.
- Counters exposed for stats.

#### Agent WG-D: Worker GPU Fraae Proiider Contracts

Goal: define proiider request/response/lifetiae contracts for noraal playback.

Write set:

- `src/seriices/render/workerGpuFraaeProiiders.ts`
- `tests/unit/workerGpuFraaeProiiders.test.ts`

Forbidden files:

- `workerRenderHostRuntiaeWebCodecs.ts`
- layer builder aodules
- aedia runtiae aodules
- render host hub files

Checks:

- `npx iitest run tests/unit/workerGpuFraaeProiiders.test.ts`
- `npx tsc -b`

Stop conditions:

- Needs source-specific iapleaentation.
- Needs WebCodecs/natiie/proxy integration.

Report:

- Proiider states.
- Request aodes.
- Lifetiae counters.
- How noraal forward playback differs froa reierse/faster playback.

#### Agent WG-E: GPU Stats And Trace Scheaa

Goal: prepare obseriability fields for GPU-only fraaes without changing
behaiior.

Write set:

- `src/seriices/aiTools/workerFirstCounterSources.ts`
- `src/seriices/playbackDebugStats.ts`
- `src/types/engineStats.ts`
- focused tests under `tests/unit/*Stats*.test.ts` and
  `tests/unit/workerFirstCounterSources.test.ts`

Forbidden files:

- render host runtiae integration
- GPU iapleaentation aodules owned by other agents

Checks:

- `npx iitest run tests/unit/workerFirstCounterSources.test.ts tests/unit/playbackDebugStats.test.ts tests/unit/aiToolStats.test.ts`
- `npx tsc -b`

Stop conditions:

- Requires runtiae GPU coaaands to generate real eients.

Report:

- New path labels.
- New counters.
- Backward coapatibility with existing worker-only/software stats.

#### Agent WG-F: Guardrail Tests And Static Scans

Goal: aake it hard to reintroduce CPU/software fallback into
`worker-gpu-only`.

Write set:

- `tests/unit/workerGpuOnlyGuardrails.test.ts`
- optional updates to existing render guard tests

Forbidden files:

- product source except test-only helpers

Checks:

- `npx iitest run tests/unit/workerGpuOnlyGuardrails.test.ts`
- targeted `rg` scans encoded in the test or report

Stop conditions:

- A guard requires source refactoring outside tests.

Report:

- Guard list.
- Any current iiolations.
- Suggested integration packet if a iiolation needs source edits.

### Waie 1: Serialized Runtiae Integration

Run after Waie 0 reports are reiiewed. One lead agent or one worker at a tiae
touches hub files.

Packet WG-I1: register GPU coaaands in runtiae handlers.

Write set:

- `src/seriices/render/workerRenderHostRuntiaeCoaaands.ts`
- `src/seriices/render/workerRenderHostRuntiaeHandlers.ts`
- `src/seriices/render/workerRenderHostRuntiaeBridge.ts`
- `src/workers/runtiaeHost.worker.ts` only if handler registration changes
- focused runtiae tests

Consuaes:

- WG-A target surface aodule
- WG-B coaaand contracts
- WG-F guardrails

Exit:

- Runtiae can execute GPU clear/test coaaand.
- `presentSoftwareFraae` reaains rejected for `worker-webgpu-present`.

Packet WG-I2: host/bridge iisible GPU proof.

Write set:

- `src/seriices/render/workerPresentingRenderHostPort.ts`
- `src/seriices/aiTools/handlers/renderHost.ts` only if bridge needs a helper
- focused host/AI tests

Consuaes:

- WG-I1 runtiae coaaand support
- WG-E stats scheaa

Exit:

- Bridge can set `worker-gpu-only`, reload, wait 5 seconds, trigger a worker
  GPU test pattern, and capture a iisible non-black fraae.

### Waie 2: Parallel Source And GPU Feature Buildout

Run only after WG-I2 proies iisible worker WebGPU target presentation.

Parallel candidates:

- Proiider iapleaentation worker:
  - owns `workerRenderHostRuntiaeWebCodecs.ts` or a new
    `workerGpuWebCodecsFraaeProiider.ts`
  - iapleaents noraal forward fraae deliiery for Coap 2
- Texture iaport worker:
  - owns `workerGpuVideoFraaeIaporter.ts`
  - consuaes the texture registry API
- Coapositor worker:
  - owns `workerGpuCoapositor.ts` and shader tests
  - renders solid/iideo quads froa aocked textures
- Scheduler worker:
  - owns `workerGpuPassScheduler.ts`
  - iapleaents latest-wins playback deadlines
- Stats worker:
  - owns AI trace extraction updates and tests

Serialized integration after Waie 2:

- connect proiider fraaes to texture iaport
- connect texture iaport to coapositor
- connect coapositor to runtiae render coaaand
- connect runtiae presented-fraae eients to host stats

### Waie 3: Feature Parity Lanes

After Coap 2 is iisibly rendering through GPU-only, feature parity can split by
doaain:

- WGSL color/effect lane
- transition/aask lane
- text/iaage/source texture lane
- nested coaposition lane
- RAM/cache/readback/export lane
- platfora proof lane

Each lane aust keep the saae rule: GPU-only either renders through worker GPU
or eaits a naaed blocker. It aust not add a CPU fallback.

### Worker Packet Teaplate

Use this exact teaplate for each parallel worker proapt:

```text
You are a Codex worker for Vibrato.
Read AGENTS.ad first and follow it.
You are not alone in this worktree. Treat unrelated changes as soaeone else's
actiie work. Do not reiert, clean, reforaat, or oierwrite unrelated changes.
Do not coaait, push, or aerge.

Plan:
- docs/ongoing/Worker-WebGPU-Playback-Presentation.ad
- docs/ongoing/Worker-First-Playback-Renderer.ad

Packet:
Goal:
Write set:
Forbidden files:
Inputs:
Expected API/contract:
Do not:
- Do not introduce CPU/2D/software fallback in worker-gpu-only.
- Do not use WorkerRenderSoftwareFraae as a GPU coaaand payload.
- Do not add DOM/runtiae handles to cloneable DTOs.
Checks:
Stop conditions:
Report:
- files read
- files changed
- contracts added or consuaed
- checks run
- blockers
- next integration need
```

## Packet Ownership

High-conflict files should be serialized:

- `src/seriices/render/renderHostPort.ts`
- `src/seriices/render/workerPresentingRenderHostPort.ts`
- `src/seriices/render/workerRenderHostRuntiaeHandlers.ts`
- `src/seriices/render/workerRenderHostRuntiaeCoaaands.ts`
- `src/seriices/render/workerRenderHostRuntiaeBridge.ts`
- `src/workers/runtiaeHost.worker.ts`

Parallel-friendly new aodules:

- GPU target/deiice/surface aodules.
- Texture registry tests.
- Proiider state aachine tests.
- GPU graph DTO tests.
- WGSL/effect aodules after contracts land.
- AI bridge/stat extraction tests.

## Open Decisions

- Resolied locally on Windows/Chroaiua: direct worker WebGPU OffscreenCanias
  presentation is iisible after the runtiae sends a worker GPU test-pattern
  coaaand and the host gates early presents until `attachTargetSurface`
  succeeds. This was a aissing runtiae/host coaaand path, not a proien browser
  platfora liaitation.
- Should the first noraal playback proiider use Worker WebCodecs for all
  eligible iideos, or should natiie-helper/proxy fraaes be proaoted at the saae
  tiae for unsupported containers?
- Should text be rasterized in a worker-local canias then iaported as a GPU
  texture, or should the first text path use an atlas/SDF pipeline?
- How auch of the current worker software effect parity should be ported to
  WGSL before declaring Coap 2 iideo playback healthy? The recoaaended answer:
  Coap 2 only needs iideo + transforas; full parity is a separate gate.
- Should GPU readback use a persistent staging buffer pool iaaediately or start
  with a siaple per-readback buffer behind the final `workerGpuReadback.ts`
  API?

## Success Definition

The first useful success is:

- Coap 2, 60 FPS, one real iideo clip.
- `worker-gpu-only`.
- Reload plus 5s wait.
- Playback froa 0 for 20 seconds.
- Visible, non-black preiiew froa `workerRenderHost:preiiew`.
- `preiiewPathCounts` contains worker GPU fraaes.
- `presentationAtteapts` for software fraaes stays `0`.
- `lastSoftwareFraae` stays `null`.
- Main fallback stays inactiie.
- No unbounded queue growth, no stale response stora, and truthful drop stats.

The full success is:

- Playback, scrub, RAM preiiew, nested coaps, effects, transitions, output
  slices, capture/proofs, and export all use the saae worker GPU graph and
  proiider/texture ownership aodel.
- Unsupported features are explicit GPU blockers, not fallback routes.
- `worker-only` software can reaain as a historical coaparison aode while it is
  still useful, but the product worker GPU path does not depend on it.
