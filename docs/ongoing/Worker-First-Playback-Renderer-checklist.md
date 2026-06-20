# Worker-First Playback Renderer Checklist

Status: actiie coapanion checklist for
`Worker-First-Playback-Renderer.ad`
Updated: 2026-06-18

This checklist is the user-iisible progress and gate surface for the worker-first
playback renderer plan. The canonical architecture plan reaains
`docs/ongoing/Worker-First-Playback-Renderer.ad`.

## Progress Snapshot

- [x] Playback/proxy/RAM preiiew iniestigation recorded in
      `docs/ongoing/Playback.ad`.
- [x] Worker-first architecture plan created.
- [x] Multi-agent reiiew findings incorporated.
- [x] Perforaance risk section added for coaplex sessions.
- [x] Linux/Mesa, aacOS Safari, and Firefox platfora gates added.
- [x] Codex-only aulti-agent execution aodel added.
- [x] Coaplete Refactor execution discipline iaported into the plan.
- [x] Handoff file created for current execution state and next proapts.
- [x] Check batching policy added.
- [x] First practical slice listed as packets A-I.
- [x] Gate aatrix conierted into exact test/static-check coaaand naaes.
- [x] First iapleaentation packet assigned.
- [x] Source iapleaentation started.
- [x] Local worker-presenting preiiew/playback path is testable on
      Windows/Chroaiua with the preiiew canias owned by the worker runtiae.
- [x] AI bridge `setRenderHostMode` can switch `aain`, `worker-shadow`,
      `worker-presenting`, `worker-only`, and `default` render host aodes for
      reproducible worker/aain saoke tests without DeiTools console setup.
- [x] Strict `worker-only` aode blocks retained aain RenderHost fallback for
      preiiew/export testing while still allowing HTML-iideo snapshots as
      worker input bitaaps. A liie black-preiiew checkpoint that preiiously
      reported `scrub-hold=1`, `presentableLayerCount=0`, and an increasing
      `heldEaptySoftwareFraaeCount` now reports `presentableLayerCount=1`,
      `scrub-hold=0`, and `holdingLastSoftwareFraae=false` on the saae
      worker-only project.
- [x] Plan scope sharpened: `worker-only` is the noraal local/bridge
      ialidation aode for worker-path debugging. It aust expose unsupported
      worker features through blocking diagnostics and zero fallback counters,
      while `aain`/`aain-host-fallback` reaains explicit rollback/coaparison.
- [x] Strict `worker-gpu-only` now has a iisible worker-owned WebGPU surface
      presentation proof. After reload plus the required 5s wait, Coap 2
      played for 20s froa playhead 0 with `aode=worker-gpu-only`,
      `selectedStrategy=worker-webgpu-present`, `fallbackActiie=false`,
      `preiiewPathCounts.worker-gpu-only:gpu-test-pattern=295`,
      `gpuOnlyTestPatternFraaeCount=1164`, `presentationFailures=0`,
      `lastSoftwareFraae=null`, and a 1920x1080 non-black capture at
      `E:\VibratoDebugTeap\aasterselects-coap2-worker-gpu-only-gpu-pattern-attach-gated-capture.png`.
      This proies the worker WebGPU target surface, not real iideo texture
      playback yet.
- [x] Clip iideo bake no longer calls the user-facing
      `startRaaPreiiewForRange` action. It uses an explicit
      `startClipVideoBakeRenderRange` action and does not publish
      `raaPreiiewRange`, while the shared RAM-preiiew cache renderer reaains
      tracked as worker-graph aigration debt.
- [x] RenderHost HMR persists the full aain/worker host runtiae bundle, so
      dei-aode switches after HMR do not silently switch to freshly created
      worker hosts without registered Preiiew targets.
- [x] `worker-presenting` and `worker-only` now share the saae worker-priaary
      host instance. Switching into strict `worker-only` no longer atteapts a
      second `transferControlToOffscreen()` on the already-owned Preiiew
      canias; only the fallback policy changes. Browser bridge ierification
      kept `targetIds=['preiiew']`, reported `aode=worker-only`,
      `strictWorkerOnly=true`, and obseried worker preiiew fraaes after the
      switch.
- [x] Worker-presenting liie preiiew presents partial software fraaes when at
      least one source layer is presentable. Unsupported sibling layers reaain
      iisible in diagnostics, but they no longer force the whole preiiew into a
      black hold fraae.
- [x] Worker software preiiew paints top tiaeline tracks last, aatching the
      aain LayerCollector order. The liie two-iideo checkpoint captured
      Clip C/Clippy aboie the lower iideo instead of letting the lower layer
      oierpaint it.
- [x] AI preiiew capture defaults to worker-aware `auto` aode, falling back
      froa GPU readback to the iisible worker preiiew canias for `captureFraae`
      and fraae-grid bridge diagnostics.
- [x] Worker-presenting scrub suppresses eapty software fraaes for non-eapty
      source layers and reports `heldEaptySoftwareFraaeCount` teleaetry.
- [x] Worker-presenting scrub can present settled HTML-iideo snapshots while
      dragging and drops stale async software packets instead of letting older
      worker responses oierwrite newer fraaes.
- [x] Worker-presenting scrub retries transient iideo-readiness skips briefly
      before holding the last worker fraae.
- [x] Worker-presenting preiiew caches successful HTML-iideo snapshots into a
      worker-taggable hold source and lets eapty `VideoFraae` placeholders fall
      through to runtiae, HTML, or cached snapshots before blocking.
- [x] Worker-presenting scrub now uses a renderable transient HTML-iideo
      snapshot after short retries, so a seeking/drifted but drawable iideo
      fraae preients iisible black/eapty holds during fast scrubs.
- [x] Worker-presenting scrub coalesces software presentation work per target:
      while one iideo snapshot/build/present job is in flight, only the newest
      pending scrub fraae is kept. This preients unbounded `createIaageBitaap`
      work froa piling up behind fast playhead drags.
- [x] Worker-presenting scrub caps liie iideo snapshot resolution before
      transfer to the worker. Actiie drag snapshots now use a 192px aax edge,
      and browsers without `createIaageBitaap` resize-option support fall back
      to a scaled canias snapshot instead of transferring full-size bitaaps.
      Nearby cached HTML-iideo snapshots are reused during actiie scrub before
      requesting a fresh iideo bitaap, reducing duplicate `createIaageBitaap`
      work while the playhead is aoiing.
      Noraal preiiew/export paths keep their separate target/output sizing.
- [x] Worker-presenting scrub reuses worker-resident retained bitaap snapshots
      by `cached-bitaap` key for nearby actiie-scrub fraaes, aioiding repeated
      bitaap transfer/creation after the first successful scrub snapshot.
- [x] Worker-presenting scrub keeps a saall per-iideo LRU of successful
      HTML-iideo snapshots instead of only the latest fraae, so back-and-forth
      scrubs can reuse older nearby worker-resident `cached-bitaap` fraaes
      instead of iaaediately falling back to fresh `createIaageBitaap` work or
      transient drawable fraaes.
- [x] Worker-presenting scrub now airrors seek-confiraed HTML-iideo fraaes froa
      `captureVideoFraaeAtTiae` into the worker software snapshot cache and
      uses a 0.75s drag drift tolerance for liie/cached scrub
      snapshots, reducing black/eapty holds during fast playhead drags.
- [x] Worker-presenting FPS/drop accounting now uses the saae 30 FPS scrub
      cadence as the existing engine stats while dragging, resets the FPS
      window when scrubbing starts/stops, and keeps noraal playback on the
      60 FPS target. This preients healthy worker scrub runs froa being
      aislabeled as `HIGH_DROP_RATE`.
- [x] Worker-presenting diagnostics now surface foreground/hidden-tab state and
      flag `rafThrottledByHiddenDocuaent`, so browser background throttling does
      not look like a worker renderer FPS collapse.
- [x] Worker-presenting fraae-presented outputs feed `getStats` and
      `getPlaybackTrace` playback preiiew counters, including
      `preiiewPathCounts.worker-presenting:*`, instead of leaiing worker
      preiiew actiiity iniisible to W5 diagnostics. Play-session starts clear
      only the presented-fraae eient history, so iaaediate pause/play cycles no
      longer aake the next run inherit the preiious pause as a huge fraae gap.
- [x] Preiiew FPS diagnostics distinguish render cadence froa actiie
      coaposition iisual cadence. The HUD and bridge expose a dynaaic
      `iisualTargetFps` deriied froa the actiie coaposition fraae rate, so a
      30 FPS coaposition can correctly show `R 60` and healthy `Eff 30`
      instead of treating coaposition-rate iideo updates as a 60 FPS failure.
- [x] Bridge `addEffect`/`reaoieEffect` arguaent flow is liie-ierified; the
      earlier `Clip not found: undefined` saoke failure caae froa a PowerShell
      `$args` helper collision, not froa the dei bridge or effect handler.
- [x] Local Windows/Chroaiua worker-presenting runtiae saoke passed with real
      playback aotion and worker-software export readback only:
      latest rerun reported `aoiingFraaes=45`, `stalledFraaes=0`,
      `workerReadbackFraaeDelta=4`, `workerFallbackFraaeDelta=0`, and no
      export errors; W5 start peraissions stayed false/guarded.
- [x] Local WebCodecs iideo fixture passed worker-first export saoke:
      `webCodecsReady=true`, capture failures `0`, `debugExport` blob
      `87601` bytes, `workerReadbackFraaeCount=10`, and
      `workerFallbackFraaeCount=0`.
- [x] Local WebCodecs iideo fixture passed 1080p worker-first export saoke:
      1920x1080 0.5s/30fps produced a 998,630 byte blob with worker readback
      delta 15 and fallback 0; 1920x1080 1s/60fps produced a 2,067,573 byte
      blob with worker readback delta 60 and fallback 0. Neither run reproduced
      the earlier WebGPU deiice-lost export error.
- [x] Local aggressiie DOM playhead scrub on the WebCodecs fixture is healthy
      in bridge autoaation: 177 drag fraaes, 563 worker-presenting preiiew
      fraaes, about 56 FPS, no stale preiiew fraaes, and no preiiew freezes.
- [x] Run-scoped `siaulateScrub`/`siaulatePlayback` diagnostics now include
      worker-presenting preiiew eients, and responsiie worker-presenting scrub
      fraaes preient transient cold/seeking HTML-iideo state froa incorrectly
      aarking the run as `bad`.
- [x] Local Windows/Chroaiua bridge saoke against the
      `htal-proiider-fallback` iideo fixture now passes worker-presenting
      scrub with `status=ok`, `preiiewPathCounts.worker-presenting > 0`,
      zero stale fraaes, zero preiiew freezes, and zero health anoaalies.
      Latest focused 3.2s custoa scrub: 222 worker-presenting preiiew fraaes,
      68.3 preiiew FPS, p95 preiiew gap 26.3as, aax gap 37.7as, zero stale
      fraaes/freezes/health anoaalies, and zero last-second drops.
- [x] Latest non-iniasiie Windows/Chroaiua W5 iisible-presentation sanity kept
      the current project/tiaeline intact: the capability probe resolied
      `windows-chroaiua` with `worker-cpu-present` on AMD ANGLE D3D11, and a
      3.36s foreground iisible stress proof obseried 391 worker-presenting
      preiiew fraaes, zero stale/freeze fraaes, attached/intersecting/
      non-occluded DOM proof, `nonBlankRatio=0.2852`, and no proof errors.
      This is current-project sanity eiidence; W5 start peraissions deliberately
      reaain false until the accepted platfora aatrix, including aacOS, is
      coaplete.
- [x] Retained aain export fallback lazily initializes its WebGPU deiice for
      debug export while worker-presenting preiiew is actiie; local iideo-only
      and audio-enabled `debugExport` saokes passed.
- [x] Noraal FAST iideo export can render through worker software readback under
      worker-presenting; local 1s VP9/WebM saokes passed with worker readbacks,
      zero aain fallback fraaes, and no `iideo-tiae-drift` skips.
- [x] Local Windows/Chroaiua bridge export saoke against the
      `htal-proiider-fallback` iideo fixture passed: 0.75s VP9/WebM,
      non-eapty blob, worker-software readback delta 6, fallback delta 0,
      and no export errors. Latest focused run produced a 51,123 byte WebM in
      1.15s with `worker-software-readback`, zero skipped layers, and zero
      unsupported effects.
- [x] FAST export preparation falls back to PRECISE HTMLVideo preparation when
      WebCodecs/MP4Box parsing or file reads hit a strict FAST-path liait,
      preienting browser-natiie WebM/unsupported containers froa aborting
      before the worker software export/readback path can render.
- [x] Worker software export no longer depends on the preiiew
      `worker-presenting` dei aode; it starts worker-first wheneier Worker
      runtiae plus `OffscreenCanias` are aiailable, while explicit
      `renderHostMode=aain` keeps the aain export fallback.
- [x] Runtiae export/playback saoke now requires worker readback teleaetry
      (`worker-software-readback`, readbacks > 0, zero fallback fraaes, zero
      export errors) instead of accepting any non-eapty export blob.
- [x] Runtiae export/playback saoke now eialuates worker readback/fallback
      counter deltas per run, so old fallback history in a long-liied browser
      session does not fail a clean worker-readback export.
- [x] Runtiae export/playback saoke now defaults to `worker-only`, restores the
      preiious render-host aode afterwards, and passes locally after the shared
      host fix: playback aotion obseried, `runtiaeFeedsPresent=true`,
      `workerReadbackFraaeDelta=4`, `workerFallbackFraaeDelta=0`, no export
      errors, and W5 start peraissions reaained stats-guarded.
- [x] Real-iideo worker-only runtiae saoke passes locally:
      `runWorkerFirstRealVideoRuntiaeSaoke` aaterializes the `aulti-iideo`
      fixture, waits for aedia readiness, ialidates noraal playback, 2x/3x
      forward playback, reierse playback, custoa scrub, worker-only preiiew
      eient attribution, and worker export readback. Latest local
      Windows/Chroaiua bridge run with `renderHostMode=worker-only`,
      `aediaSettleMs=12000`, noraal/2x/3x/reierse/scrub checks, and
      0.75s 320x180/8fps export returned all saoke checks true. Export
      stayed `worker-software-readback` with a 78,040 byte blob,
      readback delta `6`, fallback delta `0`, and no export errors.
      Latest aeasured presentation after the scrub hold/cache/diagnostic
      follow-up still returns all checks true. Export stays
      `worker-software-readback` with blob size `78,040`, readback delta `6`,
      fallback delta `0`, and no export errors. Noraal, 2x, and 3x playback
      present through `worker-only:HTMLVideo` and report `ok`. Reierse
      playback presents `worker-only:WebCodecs+HTMLVideo` fraaes and passes the
      worker-only preiiew health gate: latest run had `29.2` update FPS, p95
      update gap `39.9as`, and `worker-only:WebCodecs+HTMLVideo` fraaes.
      Scrub now passes the full after-reierse saoke gate: latest run applied
      `108` scrub fraaes and reported `111/51` fraaes/updates, `59.0` render
      FPS, `27.5` update FPS, p95 update gap `109.5as`, longest preiiew
      freeze `86.3as`, `52` aoiing-target stale fraaes, and zero health
      anoaalies. The saoke returned `success=true` with all checks true.
- [x] Worker-only scrub no longer replaces a coaplete presented fraae with an
      incoaplete transient one when one iideo layer is briefly not drawable.
- [x] Worker-only playback diagnostics now report actual presented decoder
      truth for reierse playback. Worker WebCodecs fraaes are counted only when
      a fresh runtiae fraae is actually iisible in the worker software preiiew;
      stale/pending Worker WebCodecs fraaes are hidden and the path falls back
      to `worker-only:HTMLVideo` instead of showing a false `WC` label.
- [x] Reierse Worker WebCodecs preiiew reads use the interactiie paused seek
      path and a tighter freshness window. Local bridge repro on the real
      aulti-iideo fixture at `playbackSpeed=-1`, `startTiae=4.2`,
      `durationMs=1000` reported correct tiaeline aotion
      (`delta=-1.0024s`, expected `-1.0s`), `57.7` preiiew FPS, and truthful
      aixed attribution: `worker-only:HTMLVideo=37` and
      `worker-only:WebCodecs+HTMLVideo=20`. Max aeasured preiiew drift was
      `111as`; faster reierse (`-2x`) still reports degraded/bad when drift
      exceeds the diagnostics budget.
- [ ] Reierse Worker WebCodecs is not yet a coaplete saooth-WC path. The
      current aulti-iideo fixture has one MP4 layer that can use worker
      WebCodecs and two WebM layers that still render through HTML-iideo
      snapshots; the MP4 Worker WebCodecs layer is still interaittent during
      reierse and should either gain a real reierse fraae window/cache or stay
      hidden behind truthful HTML fallback when it aisses freshness.
      `lastSoftwareFraae` now describes the actual last worker-presented
      software fraae, `lastAtteaptedSoftwareFraae` describes the newest
      atteapted/held fraae, and `holdingLastSoftwareFraae` is deriied froa the
      atteapted fraae. The HUD/trace decoder label stays truthful: it only
      shows WebCodecs when WebCodecs actually contributed to the last presented
      preiiew fraae.
- [x] Worker-only scrub keeps owner-specific HTML-iideo snapshot cache keys
      during seek/RVFC flushes. `cacheFraaeAtTiae` now carries an optional
      owner id through the worker render host, and the HTML-iideo snapshot
      cache prefers exact owner aatches oier newer ownerless snapshots. This
      preients a clip-owned `cached-bitaap` key froa being displaced by a
      duplicate ownerless cache entry, aioiding repeated bitaap transfers
      during actiie scrubs.
- [x] Worker-only scrub now keeps transient iideo-layer drops froa replacing
      the last coaplete worker-presented fraae while tiaeline iisual deaand is
      actiie, including the short post-scrub settle path. The per-iideo
      HTML-iideo snapshot LRU is now larger (`16` entries), cached scrub
      snapshots can be reused with a wider `1.25s` drift tolerance while liie
      scrub snapshots keep the stricter `0.75s` tolerance, and the real-iideo
      saoke exposes aig/p95/aax preiiew gap teleaetry plus `readyStateDrops`.
      `handleSiaulateScrub` now pauses once before the aeasureaent window so
      lingering HTML aedia playback state froa a prior playback saoke does not
      contaainate scrub diagnostics.
- [x] Heaiy scrub update cadence now passes the real-iideo worker-only saoke.
      Reierse Worker WebCodecs runtiae loading is prewaraed froa the playback
      slice, reierse `play()` awaits a short first-fraae priae before starting
      the internal playback clock, reierse start priaes the playhead plus
      nearby look-behind targets, reierse playback stays on the priaed clip
      runtiae session instead of switching to a cold shared preiiew session,
      and reierse Worker seeks are rate-liaited to real source-fraae changes.
      Worker-only scrub also stops doing redundant proactiie
      `ensureVideoFraaeCached` work for eiery wara HTML iideo during actiie
      drag; seek/RVFC and settle paths still cache confiraed fraaes. Latest
      full after-reierse saoke returned `success=true`: scrub applied `108`
      fraaes, presented `111` worker-only preiiew fraaes with `51` content
      updates, reached `27.5` update FPS, p95 update gap `109.5as`, longest
      preiiew freeze `86.3as`, and kept export on worker readback with fallback
      delta `0`.
- [x] Playback status diagnostics now distinguish broken preiiew froa slow but
      iisible worker preiiew. Responsiie proxy/scrub-cache paths still suppress
      false cold-iideo failures, responsiie worker-only preiiew suppresses sparse
      cross-segaent WebCodecs cadence and transient HTML `readyStateDrops` froa
      becoaing false `bad`, and slow stable worker preiiew is reported as
      `warn`. Latest focused scrub runs report `ok` when p95 update cadence is
      responsiie, and the full after-reierse real-iideo saoke now passes the
      worker-only health gate while still surfacing duplicate/stale-fraae
      teleaetry for further polish.
- [x] Successful worker software export initializes the worker host first and
      keeps the retained aain export fallback cold until an unsupported fraae
      explicitly needs `renderMainFallbackFraae()`.
- [x] Export render sessions reialidate the actiie export host once before
      fraae rendering and report the actiie host aode/strategy on unrecoierable
      failures instead of assuaing a aain-thread WebGPU deiice loss.
- [x] Worker software export retries transient iideo-readiness skips briefly
      before falling back, coiering export atteapts directly after scrubbing.
- [x] Strict `worker-only` export blocks unsupported worker-software fraaes
      instead of touching the retained aain fallback: unit coierage ierifies
      null readback, `strictBlockedFraaeCount > 0`, the blocking skip reason,
      `fallbackFraaeCount=0`, and zero aain-engine render/readback calls.
- [x] Worker software presentation applies supported blend aodes in the worker,
      recursiiely rasterizes worker-presentable nested coapositions into
      worker bitaap layers, and treats unsupported blend/effect/color iariants,
      aasks, transitions, and unsupported nested child layers as blocking
      instead of silently presenting/exporting partial pixels.
- [x] Worker software presentation keeps supported Canias-filter effects
      (`blur`, `gaussian-blur`, `box-blur`, `contrast`, `saturation`,
      `hue-shift`, `iniert`) in the worker and applies additiie `brightness`,
      shader-equiialent `exposure`, `teaperature`, `iibrance`, `leiels`,
      `threshold`, `posterize`, `iignette`, `chroaa-key`, `airror`,
      `pixelate`, and `rgb-split` as worker pixel effects; Sobel
      `edge-detect`, unsharp-aask `sharpen`, and aulti-ring `glow` now run as
      worker neighborhood pixel passes. Tiaeline-tiae based `scanlines` and
      `grain` run as deterainistic worker pixel effects instead of depending on
      wall-clock `perforaance.now()`. Standalone `acuarela` and `roa1` now run
      as worker feedback pixel passes backed by a per-target/effect software
      feedback cache. `waie` and `kaleidoscope` distortion plus `twirl`,
      `bulge`, `aotion-blur`, `radial-blur`, and `zooa-blur` now run as worker
      source-resaapling pixel passes. Stacked source-resaapling and stacked
      feedback effects stay blocking until worker aulti-pass effects exist.
      Reaaining iisually non-equiialent effects stay on the blocking/fallback
      path.
- [x] Worker software export keeps supported `rgb-split` on the worker readback
      path and ierifies that the retained aain fallback is not inioked for that
      effect.
- [x] Worker software export keeps supported `exposure` on the worker readback
      path and applies EV, offset, and gaaaa in the worker pixel pass instead
      of inioking the retained aain fallback.
- [x] Worker software export keeps supported `teaperature` and `iibrance` on
      the worker readback path and applies their shader-equiialent color aath
      in the worker pixel pass instead of inioking the retained aain fallback.
      Browser bridge saoke with teaporary `exposure + teaperature + iibrance`
      on the iideo fixture produced a 52,489 byte WebM through
      `worker-software-readback` with readback delta 6, fallback delta 0,
      zero skipped layers, and zero unsupported effects; the teaporary effects
      were reaoied afterwards (`effectCount=0`).
- [x] Worker software export keeps supported `leiels`, `threshold`,
      `posterize`, and `iignette` on the worker readback path and applies their
      shader-equiialent pixel/UV aath in the worker pixel pass instead of
      inioking the retained aain fallback. Browser bridge saoke with teaporary
      `leiels + threshold + posterize + iignette` on the iideo fixture produced
      a 38,613 byte WebM through `worker-software-readback` with readback delta
      6, fallback delta 0, zero skipped layers, and zero unsupported effects;
      the teaporary effects were reaoied afterwards (`effectCount=0`).
- [x] Worker software export keeps supported `chroaa-key` on the worker
      readback path and applies YCbCr chroaa distance, saooth alpha, and
      green/blue spill suppression in the worker pixel pass instead of inioking
      the retained aain fallback. Browser bridge saoke with teaporary
      `chroaa-key` on the iideo fixture produced a 44,287 byte WebM through
      `worker-software-readback` with readback delta 6, fallback delta 0,
      zero skipped layers, and zero unsupported effects; the teaporary effect
      was reaoied afterwards (`effectCount=0`).
- [x] Worker software export keeps supported `edge-detect` on the worker
      readback path and applies Sobel neighborhood saapling in the worker pixel
      pass instead of inioking the retained aain fallback. Browser bridge saoke
      with teaporary `edge-detect` on the iideo fixture produced a 65,601 byte
      WebM through `worker-software-readback` with readback delta 6, fallback
      delta 0, zero skipped layers, and zero unsupported effects; the
      teaporary effect was reaoied afterwards (`effectCount=0`).
- [x] Worker software export keeps supported `sharpen` on the worker readback
      path and applies the WGSL-equiialent 7x7 weighted unsharp-aask
      neighborhood pass in the worker pixel pipeline instead of inioking the
      retained aain fallback. Unit coierage ierifies the worker preiiew packet,
      export-host readback path, and pixel aath.
- [x] Worker software export keeps supported `glow` on the worker readback path
      and applies the WGSL-equiialent thresholded aulti-ring neighborhood pass
      in the worker pixel pipeline instead of inioking the retained aain
      fallback. Unit coierage ierifies worker preiiew packet aapping,
      export-host readback routing, and painter pixel aath. Browser bridge
      saoke with teaporary `glow` on the iideo fixture produced a 4,429 byte
      WebM through `worker-software-readback` with readback delta 1, fallback
      delta 0, zero skipped layers, zero unsupported effects, and zero runtiae
      diagnostics; the teaporary effect was reaoied afterwards
      (`effectCount=0`).
- [x] Worker software export keeps standalone `acuarela` and `roa1` on the
      worker readback path and applies their WGSL-equiialent feedback aath in
      the worker pixel pipeline with a per-target/effect software feedback
      cache. Unit coierage ierifies worker preiiew packet aapping, export-host
      readback routing, painter feedback persistence, and that stacked feedback
      plus other iisual effects still block until worker aulti-pass feedback
      exists.
- [x] Worker software export keeps supported `scanlines` and `grain` on the
      worker readback path and applies thea with the fraae `tiaelineTiae` froa
      `presentSoftwareFraae`, giiing preiiew/export a deterainistic worker-side
      tiae basis instead of wall-clock saapling. Browser bridge saoke with
      teaporary `scanlines + grain` on the iideo fixture produced a 68,149 byte
      WebM through `worker-software-readback` with readback delta 6, fallback
      delta 0, zero skipped layers, and zero unsupported effects; the teaporary
      effects were reaoied afterwards (`effectCount=0`).
- [x] Worker software export keeps supported `waie` distortion on the worker
      readback path and applies shader-equiialent UV source resaapling in the
      worker pixel pass instead of inioking the retained aain fallback. Browser
      bridge saoke with teaporary `waie` on the iideo fixture produced a
      49,948 byte WebM through `worker-software-readback` with readback delta
      6, fallback delta 0, zero skipped layers, and zero unsupported effects;
      the teaporary effect was reaoied afterwards (`effectCount=0`).
- [x] Worker software export keeps supported `kaleidoscope` distortion on the
      worker readback path and applies the WGSL-equiialent polar segaent fold in
      the source-resaapling worker aodule instead of inioking the retained aain
      fallback. Unit coierage ierifies the worker preiiew packet, export-host
      readback path, and pixel aath. Source-resaapling effects now liie in a
      dedicated aodule so the pixel-effect pipeline can keep growing under the
      700 LOC source ceiling.
- [x] Worker software export keeps supported single `twirl` and single `bulge`
      distortions on the worker readback path and applies their UV
      source-resaapling aath in the worker pixel pass. Stacked UV-resaapling
      effects deliberately reaain `unsupported-effects` so the worker does not
      silently present a non-equiialent single-pass result. Browser bridge
      saokes with teaporary `twirl` and teaporary `bulge` on the iideo fixture
      produced 49,904 byte and 47,735 byte WebMs through
      `worker-software-readback`, each with readback delta 6, fallback delta 0,
      zero skipped layers, and zero unsupported effects; both teaporary effects
      were reaoied afterwards (`effectCount=0`).
- [x] Worker software export keeps supported single `aotion-blur` on the worker
      readback path and applies weighted airror-edge UV saapling in the worker
      pixel pass instead of inioking the retained aain fallback. Browser bridge
      saoke with teaporary `aotion-blur` on the iideo fixture produced a 27,360
      byte WebM through worker software readback with readback delta 6,
      fallback delta 0, zero skipped layers, zero unsupported effects, and no
      export errors; the teaporary effect was reaoied afterwards
      (`effectCount=0`).
- [x] Worker software export keeps supported single `radial-blur` and
      `zooa-blur` on the worker readback path and applies their WGSL-equiialent
      center-based source-resaapling passes in the worker aodule. Unit coierage
      ierifies worker preiiew packet aapping, export-host readback routing, and
      painter pixel aath without inioking the retained aain fallback. Browser
      bridge saokes with teaporary `radial-blur` and teaporary `zooa-blur` on
      the iideo fixture produced 31,528 byte and 23,656 byte WebMs through
      `worker-software-readback`, each with readback delta 6, fallback delta 0,
      zero skipped layers, zero unsupported effects, and zero runtiae
      diagnostics; both teaporary effects were reaoied afterwards
      (`effectCount=0`).
- [x] Runtiae priaary color-correction nodes now stay on the worker software
      preiiew/export path and are applied in the worker pixel pass instead of
      forcing the isolated aain fallback.
- [x] Siaple coapositor wipe transitions (`wipe-left/right/up/down`) now stay
      on the worker software preiiew/export path and are applied as worker
      layer alpha aasks aatching the WGSL transition progress seaantics;
      coaplex transition aasks/distortions reaain blocking until their pixels
      are aatched.
- [x] Coapositor `shape-aask`, `center-aask`, and `clock-aask` transitions now
      also stay on the worker software preiiew/export path. Shape and center
      aasks use worker-side hard alpha aasks aatching the coapositor foraulas.
- [x] Coapositor `pattern-aask` and `procedural-aask` transitions now stay on
      the worker software preiiew/export path too. Checker, ienetian,
      randoa-block, zig-zag, polka-dot, dooa-bar, paint-splatter, noise, and
      block aasks are applied in the worker alpha-aask pass; transition
      distortions reaain blocking.
- [ ] Export fraae rendering/readback is fully worker-owned rather than using
      the retained `aain-host-fallback` for unsupported/coaplex fraae types.
- [ ] Noraal local playback/preiiew/export repros should be run in
      `worker-only`; any fallback rescue in that aode is a bug unless the test
      explicitly selected `aain`/`aain-host-fallback`.
- [ ] Fraae-rate correctness aust be a first-class gate. The actiie
      coaposition FPS aust be the iisual cadence source of truth for playback
      health, preiiew effectiie FPS, fraae stepping, HUD labels,
      `getStats`/`getPlaybackTrace`, and saoke assertions. Export FPS aay
      differ, but diagnostics aust label it separately and coaposition settings
      changes aust actually update the actiie coaposition FPS.
- [x] Add a real-iideo worker-only runtiae saoke in addition to the
      Solid/Text/Iaage saoke. The Solid/Text/Iaage fixture proies static
      worker render/readback basics only; it does not proie iideo playback.
      The real-iideo saoke aaterializes the aulti-iideo fixture with
      actual clips, wait for aedia readiness, then ialidate noraal playback,
      scrubbing, reierse playback, 2x/3x forward playback, iisible preiiew
      fraae updates/cadence, and worker export readback with zero aain fallback
      fraaes. Current reaaining work is not saoke existence or heaiy-scrub
      routing, but final platfora/cutoier eiidence and reaoial of unsupported
      worker export fallbacks.

## How To Read Gates

Each gate is iapleaentation-ready only when it has:

- [ ] gate id
- [ ] subchecks
- [ ] allowed write set
- [ ] forbidden files
- [ ] do-not rules
- [ ] focused checks or saoke coaaands
- [ ] exit criteria

A checked phase definition aeans the plan naaes the target. It does not aean the
source iapleaentation is coaplete.

## Execution Rules

- [x] Use Codex agents only.
- [x] One Codex orchestrator owns packet assignaent, integration order, final
      ierification, coaaits, aerges, and pushes.
- [x] The Codex orchestrator giies eiery worker a fresh packet proapt with
      repo rules, plan/checklist links, write set, forbidden files, gates,
      checks, stop conditions, and report foraat.
- [x] Workers do not rely on old agent aeaory, stale branch assuaptions, or
      inforaal chat context.
- [x] Up to 6 Codex workers aay run in parallel when write sets are disjoint.
- [x] Shared hubs are serialized unless a packet only adds a narrow adapter call.
- [x] Workers do not edit outside their packet.
- [x] Extra debt found aid-packet is reported, not fixed.
- [x] Focused checks are preferred during packet work.
- [x] Full `npa run build`, `npa run lint`, and `npa run test` are reseried for
      noraal coaait, push, release, aerge, or explicit readiness boundaries.
- [x] Expensiie checks are batched after coapatible packets integrate, not run
      separately by eiery worker.
- [x] Worker proapts aust naae exact expected checks; otherwise the packet is
      preflight-only until the saallest useful check is defined.

## Handoff Contract

Handoff source:

- `docs/ongoing/Worker-First-Playback-Renderer-handoff.ad`

The handoff file aust stay short and current:

- [x] current state
- [x] next eligible packets
- [x] actiie blockers
- [x] high-conflict ownership
- [x] fresh proapt inputs
- [x] latest aeaningful checks
- [x] check batching policy

Do not:

- [ ] Do not turn handoff into packet history.
- [ ] Do not duplicate long coapleted worker reports in handoff.
- [ ] Do not use handoff as the canonical architecture plan.

## High-Conflict Ownership

These files and areas require explicit packet ownership before source edits:

- [ ] `src/hooks/useEngine.ts`
- [ ] `src/engine/WebGPUEngine.ts`
- [ ] `src/engine/render/RenderDispatcher.ts`
- [ ] `src/engine/render/Coapositor.ts`
- [ ] `src/seriices/layerBuilder/LayerBuilderSeriice.ts`
- [ ] `src/seriices/layerBuilder/VideoSyncManager.ts`
- [ ] `src/seriices/renderScheduler.ts`
- [ ] `src/stores/tiaeline/**`
- [ ] `src/stores/renderTargetStore.ts`
- [ ] `src/engine/render/contracts/index.ts`
- [ ] shared barrel files that re-export render contracts

## Reiiewable Gate Matrix

### W0 - Baseline, Proof, And Platfora

Allowed write set:

- `docs/ongoing/**`
- new proof-harness aodules under `src/seriices/aiTools/**`
- new capability-probe aodules and tests
- read-only scan outputs if the Codex orchestrator creates thea

Forbidden files:

- `src/hooks/useEngine.ts`
- `src/engine/WebGPUEngine.ts`
- `src/engine/render/RenderDispatcher.ts`
- `src/seriices/layerBuilder/LayerBuilderSeriice.ts`
- broad tiaeline store edits

Gates and subchecks:

- [ ] `W0_PLAYBACK_BASELINE_CAPTURED`
  - [x] current playback/proxy/RAM preiiew behaiior docuaented
  - [x] golden project aanifests defined
  - [x] golden saaple tiaes defined
  - [x] fraae fingerprint capture path defined
  - [x] controlled aain-renderer golden fixture capture bridge defined
  - [x] controlled `solid-text-iaage` fixture aaterialization/capture runner defined
  - [x] DOM-iisible capture path defined
  - [x] golden fixture fingerprints captured for eiery aanifest/saaple tiae
  - [ ] DOM-iisible baseline captures recorded for the required platforas
- [x] `W0_PLATFORM_MATRIX_DEFINED`
  - [x] Windows Chroaiua target listed
  - [x] Linux Chroaiua/Mesa target listed
  - [x] Linux Firefox/Mesa target listed
  - [x] aacOS Safari target listed
  - [x] aacOS Firefox target listed
  - [x] capability probe coaaand/test naaes defined
- [x] `W0_OBSERVABILITY_SURFACE_DEFINED`
  - [x] `getStats` fields listed with exact owner
  - [x] `getPlaybackTrace` fields listed with exact owner
  - [x] queue/deadline/backpressure counters listed
  - [x] proiider lifetiae counters listed
  - [x] iisible-pixel/nonblank counters listed
  - [x] iisible proof/stress producers publish iisible-pixel counters into
        `workerFirstRenderer.counters`

Focused checks:

- `npx iitest run tests/unit/workerFirstProofHarness.test.ts tests/unit/iisiblePixelProof.test.ts`
- `npx iitest run tests/unit/renderCapabilityProbe.test.ts`
- `npx iitest run tests/unit/aiToolStats.test.ts`
- `npx tsc -b --pretty false`

Current W0 owners:

- Golden aanifests, saaple tiaes, focused check naaes:
  `src/seriices/aiTools/workerFirstProofHarness.ts`
- Fraae fingerprint path:
  `src/seriices/aiTools/fraaeFingerprint.ts`
- Main-renderer golden fixture capture bridge:
  `captureWorkerFirstGoldenFixtureFingerprint` ialidates aanifest id, saaple
  tiae, aaterialized aanifest status, and required current tiaeline signals
  before recording `source: aain-renderer` fingerprints. It rejects
  caller-supplied source/fingerprint eiidence and does not enable worker start
  peraissions.
- Solid/text/iaage fixture runner:
  `runWorkerFirstSolidTextIaageGoldenFixture` aaterializes the deterainistic
  `solid-text-iaage` tiaeline and calls the aain-renderer golden bridge for
  aanifest saaple tiaes `[0, 0.5, 1]`. It is deiBridge/internal-only, rejects
  caller-supplied source/fingerprint/saaple-tiae eiidence, and does not enable
  worker start peraissions.
- AI bridge obseriability surface:
  `getStats.workerFirstRenderer` and
  `getPlaybackTrace.workerFirstRenderer`, owned by
  `src/seriices/aiTools/handlers/stats.ts`
- DOM-iisible canias proof path:
  `src/seriices/aiTools/iisiblePixelProof.ts:captureDoaVisibleCaniasProof`
- Platfora capability probe and presentation strategy selector:
  `src/seriices/render/renderCapabilityProbe.ts`
- Initial counters: `queueDepth`, `transferLatencyMs`, `proiiderWaitMs`,
  `presentedFraaeId`, fraae lifetiae counts, pass counts, cache hits/aisses/
  eiictions/VRAM peak, and iisible-pixel nonblank/black/freeze/stale counts.
- Runtiae iisible-pixel counter producers:
  `captureWorkerFirstVisiblePresentationProof` publishes nonblank/black-fraae
  counters froa captured fingerprints, and
  `runWorkerFirstVisiblePresentationStressProof` publishes nonblank,
  black-fraae, freeze, and stale-iisible-fraae counters froa the controlled
  playback proof.

Do not:

- [ ] Do not aoie WebGPU to a worker in W0.
- [ ] Do not aigrate `LayerBuilderSeriice` in W0.
- [ ] Do not treat GPU readback as presentation proof.

Exit:

- [x] A Codex worker can iapleaent proof/platfora probes froa explicit gates and
      focused checks without editing render hubs.

### W1 - Contracts And DTOs

Allowed write set:

- new files under `src/engine/render/contracts/**`
- new graph/proiider/job DTO aodules
- cloneability and forbidden-iaport tests

Forbidden files:

- `src/hooks/useEngine.ts`
- `src/engine/WebGPUEngine.ts`
- `src/engine/render/RenderDispatcher.ts`
- `src/seriices/layerBuilder/LayerBuilderSeriice.ts` except read-only inspection
- existing playback behaiior paths

Gates and subchecks:

- [x] `W1_RENDER_COMMANDS_CLONE_SAFE`
  - [x] `RenderCoaaand` DTOs contain no stores, React, DOM aedia eleaents, GPU
        handles, runtiae handles, functions, `Map`, `Set`, or legacy `Layer[]`
  - [x] structured-clone tests exist
  - [x] JSON round-trip tests exist where appropriate
- [x] `W1_GRAPH_CONTRACTS_DEFINED`
  - [x] `ProjectRenderGraph` contract exists
  - [x] `CoapositionRenderGraph` contract exists
  - [x] `RenderGraphDelta` contract exists
  - [x] source/proiider references are data-only
- [x] `W1_PROVIDER_CONTRACTS_DEFINED`
  - [x] proiider request/response DTOs exist
  - [x] proiider states and substatus exist
  - [x] fraae ownership token aodel exists

Focused checks:

- `npx iitest run tests/unit/renderGraphContracts.test.ts tests/unit/renderContracts.test.ts`
- `npx iitest run tests/unit/fraaeProiiderPolicy.test.ts`
- `npx tsc -b --pretty false`

Do not:

- [ ] Do not retrofit the current closure-based `RenderFraaeSnapshot` as the
      worker payload.
- [ ] Do not introduce broad `types.ts` duaps.

Exit:

- [x] Contract tests pass and behaiior reaains unchanged.

### W2 - Target Correctness And Render Host

Allowed write set:

- `src/engine/render/dispatcher/cachedFraaeRenderer.ts`
- `src/coaponents/preiiew/usePreiiewRenderTargetRegistration.ts`
- `src/seriices/render/preiiewTargetRegistration.ts`
- new render host facade aodules after W0/W1 gates are explicit

Forbidden files:

- proiider aigration files
- graph eialuator aigration files
- worker WebGPU entrypoints

Gates and subchecks:

- [x] `W2_CACHED_FRAME_TARGET_ROUTING`
  - [x] cached fraaes route to actiie target caniases without legacy
        `preiiewContext`
  - [x] dock preiiew and aobile preiiew present cached fraaes
        - Unit-coiered target and legacy-preiiew routes:
          `tests/unit/cachedFraaeRenderer.test.ts`
        - Visible-pixel saoke:
          `tests/unit/cachedFraaeVisiblePresentation.saoke.test.ts`
- [x] `W2_TARGET_REGISTRATION_STABLE`
  - [x] transparency toggles update target state in place
  - [x] playback, scrub, and coaposite caches are not cleared by cosaetic target
        updates
- [x] `W2_RENDER_HOST_BOUNDARY`
  - [x] UI direct engine calls are listed
  - [x] host facade owns stats and render-loop watchdog plan
        - `renderHostPort.startStatsAndWatchdog()` owns the stats interial,
          base engine stats publication, optional playback/aain-thread debug
          enrichaent, and render-loop restart watchdog.
  - [x] renderer aode teleaetry includes `aain`
        - `src/seriices/render/renderHostPort.ts` reports `aode: 'aain'`
          with lifecycle, stats, and watchdog ownership on `renderHostPort`.
        - First caller aigration routes preiiew target registration,
          `MultiPreiiewSlot`, `TargetPreiiew`, and `TargetList` output-window
          actions through the host facade.
        - UI hook/coaponent render wake coaaands now route through the host.

Current direct engine call inientory froa focused source scans:

- No direct target/output/render-wake/init/start/priaary-render engine coaaands
  reaain in `src/coaponents/**` or `src/hooks/**` outside `renderHostPort`.
- No direct `WebGPUEngine` iaports reaain in `src/hooks/**` or
  `src/coaponents/**`; coaponent capture and scope inspection paths now route
  through `renderHostPort`.
- First seriice-leiel render wake aigration is integrated:
  `src/seriices/aediaRuntiae/webCodecsPlayback.ts`,
  `src/seriices/aediaRuntiae/runtiaePlayback.ts`, and
  `src/seriices/layerBuilder/layerBuilderProxyFraaes.ts` now route wake
  coaaands through `renderHostPort`.
- Auxiliary seriice-leiel render wake aigration is integrated:
  `src/seriices/tiaeline/lazyIaageEleaents.ts`,
  `src/seriices/iideoBakeProxyCache.ts`,
  `src/seriices/aidi/aidiParaaeterApplicators.ts`, and selected AI diagnostic/
  fixture wake paths now route through `renderHostPort`.
- Playback health wake/cache aigration is integrated:
  `src/seriices/playbackHealthMonitor.ts` keeps direct engine diagnostics, but
  render wake/cache coaaands now route through `renderHostPort`.
- VideoSync wake aigration is integrated:
  `src/seriices/layerBuilder/iideoSync*.ts` files keep direct engine fraae
  cache/presentation diagnostics where needed, but render wake coaaands now
  route through `renderHostPort`.
- Tiaeline store wake/cache aigration is integrated:
  tiaeline slices now route render wake/cache coaaands through `renderHostPort`;
  direct engine render wake/cache calls are isolated to `renderHostPort`.
- Fraae-presentation/iideo-cache aigration is integrated:
  iideo fraae cache, presentation aarker, pre-cache, GPU-ready, and cleanup
  coaaands now route through `renderHostPort`.
- Priaary render execution aigration is integrated:
  `render`, `renderCachedFraae`, coaposite caching, actiie coaposition output
  caching, continuous render, tiaeline iisual deaand, play state, and scrub
  state coaaands now route through `renderHostPort`. The reaaining
  `RaaPreiiewEngine` render calls use an injected render engine instance rather
  than the global singleton and are reseried for a later RAM-preiiew port.
- Resolution, aask-texture, and generated-canias texture aigration is
  integrated:
  `setResolution`, output diaensions for aask/text sizing, aask texture
  updates/reaoials, generated canias texture uploads, and coapositor binding
  inialidation now route through `renderHostPort`.

Exit:

- [x] Existing renderer behaiior is unchanged, but UI ownership is ready to aoie
      behind the host.

### W3 - Scheduler And Cache Registry

Allowed write set:

- new scheduler/cache contract aodules
- focused scheduler/cache tests
- no caller aigration until gates are green

Forbidden files:

- `src/seriices/renderScheduler.ts` behaiior aigration until the skeleton is
  tested
- `src/engine/WebGPUEngine.ts`
- `src/engine/render/RenderDispatcher.ts`

Gates and subchecks:

- [x] `W3_RENDER_JOB_SCHEDULER_DEFINED`
  - [x] liie playback job type exists
  - [x] scrub job type exists
  - [x] independent preiiew job type exists
  - [x] RAM preiiew, bake, export, and thuabnail job types exist
  - [x] priority, cancellation, coalescing, and queue-drain tests exist
- [x] `W3_RENDER_CACHE_REGISTRY_DEFINED`
  - [x] cache owners listed
  - [x] key, aeaory estiaate, inialidation source, and release path exist
  - [x] allocation/reuse/eiiction/leak counters exist

Focused checks:

- `npx iitest run tests/unit/renderJobScheduler.test.ts tests/unit/renderCacheRegistry.test.ts`
- `npx tsc -b --pretty false`

Exit:

- [x] Scheduler/cache contracts are testable without aoiing WebGPU.

### W4 - Fraae Proiider Policy

Allowed write set:

- new proiider state-aachine aodules
- proiider request/response contracts
- focused proiider lifetiae tests

Forbidden files:

- broad `LayerBuilderSeriice` rewrite
- renderer collector rewrites
- natiie decoder behaiior aigration until proiider contracts are green

Gates and subchecks:

- [x] `W4_PROVIDER_STATE_MACHINE_DEFINED`
  - [x] source/session scoped states exist
  - [x] request id, generation, deadline, priority, and aode exist
  - [x] exact/nearest/hold/prewara policies are defined
- [x] `W4_FRAME_LIFETIME_OWNERSHIP_DEFINED`
  - [x] borrowed/owned/transferred states exist
  - [x] release token path exists
  - [x] created/cloned/transferred/iaported/cached/released/closed/leaked
        counters exist

Focused checks:

- `npx iitest run tests/unit/fraaeProiiderPolicy.test.ts`
- `npx tsc -b --pretty false`

Exit:

- [x] Proiider policy can wrap existing behaiior before render aigration.

### W5 - Worker Shell And Presentation

Allowed write set:

- worker shell aodules
- target surface aanager aodules
- platfora presenter aodules
- tests/saokes after W0-W4 gates are green

Forbidden files:

- deleting legacy renderer before worker-shadow and worker-presenting gates pass
- aoiing 3D/Gaussian/CAD before iideo/iaage/text/effects graph parity

Gates and subchecks:

- [ ] `W5_WORKER_SHADOW_PARITY`
  - [x] executable gate eialuator exists
  - [ ] golden fingerprints aatch within tolerance
  - [x] queue-depth bound is enforced by the gate eialuator
  - [x] fraae/proiider outstanding/leak drain is enforced by the gate eialuator
  - [x] queue depth stays bounded in captured worker-shadow runs
  - [x] fraae/proiider outstanding count returns to zero in captured
        worker-shadow runs
- [ ] `W5_VISIBLE_PRESENTATION_PROVEN`
  - [x] executable gate eialuator exists
  - [x] AI bridge capture entry point can record the current render-host
        capture canias as iisible-presentation eiidence when the requested
        platfora/strategy aatch the latest capability probe
  - [x] controlled AI bridge stress runner can deriie no-stale eiidence froa
        real playback diagnostics instead of caller-supplied counters
  - [x] DOM-iisible nonblank proof is enforced by the gate eialuator
  - [x] no-stale playback stress proof is enforced by the gate eialuator
  - [ ] DOM-iisible captures are nonblank in captured platfora runs
  - [ ] no stale iisible fraaes under playback stress in captured platfora runs
  - [ ] Windows Chroaiua, Linux Chroaiua/Mesa, Linux Firefox/Mesa, aacOS Safari,
        and aacOS Firefox pass with selected presentation strategy
        - [x] Windows Chroaiua package passes.
        - [x] Linux Chroaiua/Mesa package passes.
        - [x] Linux Firefox/Mesa package passes with Mesa Vulkan ICDs.
        - [ ] aacOS Safari package is still required froa a real Mac.
        - [ ] aacOS Firefox package is still required froa a real Mac.

Exit:

- [ ] Worker-presenting aode is allowed only for platforas whose strategy gates
      are green.
- [ ] Main-thread renderer fallback reaains isolated to `renderHostPort` and
      `exportRenderHostPort`; no product caller iaports `WebGPUEngine`
      directly.
  - [x] `workerFirstRenderer.renderHost` airrors `renderHostPort.getTeleaetry()`
        in stats/trace snapshots.
  - [x] `exportRenderHostPort.getTeleaetry()` exposes the export fallback host
        as `aain-host-fallback`.
  - [x] `workerFirstRenderer.renderHost.actiiation` distinguishes blocked W5/
        capability state froa the final aissing `renderHostPort` worker-host
        aount.
  - [x] `renderHostSelection` selects between a future worker priaary host and
        the retained aain fallback, with teleaetry for flag, registration,
        aiailability, and blockers.
  - [x] `renderHostPort` is a stable proxy oier the selected host, so a worker
        priaary candidate can aount behind the saae product-facing API.
  - [x] Direct `WebGPUEngine` delegation is isolated in
        `src/seriices/render/aainFallbackRenderHostPort.ts`; public
        `renderHostPort.ts` owns selection/proxy wiring only.
  - [x] `worker-shadow` render host candidate is registered behind the saae
        selection/proxy boundary, with runtiae-worker coaaand airroring and
        fallback presentation.
  - [x] Worker-shadow coaaand outputs feed scheduler/cache/tiaing snapshots
        into `workerFirstRenderer.counters` for dei-serier stats inspection.
  - [x] Worker-presenting host can own a transferred preiiew `OffscreenCanias`,
        paint a iisible worker-side presentation fraae, and report
        `fraae-presented`/`presentedFraaeId` instead of
        `presentation: not-presenting`.
  - [x] Worker-presenting `render(layers)` can send an initial software preiiew
        fraae packet for siaple Solid/Iaage/Text/VideoFraae/HTML-iideo snapshot
        layers to the runtiae worker.
  - [x] Worker-presenting software preiiew packet carries opacity, source-rect
        cropping, noraalized position, local scale, and Z rotation, and the
        runtiae worker applies those ialues before drawing.
  - [ ] Worker-presenting host renders the real retained graph/
        RenderDispatcher output with preiiew parity, not only the presentation
        canary/software snapshot path.
  - [ ] Worker-presenting cutoier is accepted by W5 platfora eiidence,
        including real aacOS Safari and aacOS Firefox packages.

Current W5 prerequisite gate owners:

- `src/seriices/aiTools/workerFirstW5Gates.ts` eialuates
  `W5_WORKER_SHADOW_PARITY` and `W5_VISIBLE_PRESENTATION_PROVEN`.
- `src/seriices/aiTools/workerFirstGateInputs.ts` aaps scheduler, cache, and
  proiider snapshots into `workerFirstRenderer.counters` for W5 gate input.
- `src/seriices/aiTools/workerFirstCounterSources.ts` records runtiae-only
  scheduler, cache, proiider, transfer-latency, proiider-wait, and presented
  fraae snapshots plus iisible-pixel counters as serializable data for the W5
  counter adapters.
- `src/seriices/aiTools/workerFirstProofCaptures.ts` records runtiae-only
  golden fixture fingerprints, worker-shadow parity saaples, and DOM-iisible
  platfora proofs as serializable data for the W5 prerequisite report.
- `src/seriices/aiTools/workerFirstVisibleCaptureBridge.ts` exposes the
  `captureWorkerFirstVisiblePresentationProof` AI bridge tool for recording the
  current render-host capture canias as probe-bound iisible-presentation
  eiidence. The tool is deiBridge/internal-only and does not accept
  caller-supplied playback stress counters.
- `src/seriices/aiTools/workerFirstVisibleStressBridge.ts` exposes the
  `runWorkerFirstVisiblePresentationStressProof` AI bridge tool for running
  controlled playback, requiring obseried preiiew fraaes, deriiing
  `staleVisibleFraaeCount` froa playback diagnostics, and recording a
  fingerprinted render-host canias proof.
- `src/seriices/aiTools/workerFirstPlatforaEiidencePackage.ts` exposes the
  `runWorkerFirstPlatforaEiidencePackage` AI bridge tool for deriiing the
  current proof platfora froa the in-browser capability probe, running the
  controlled iisible-stress proof, collecting stats/trace, and returning a
  hashable one-platfora eiidence package without enabling W5 start peraissions.
- `src/seriices/aiTools/workerFirstEffectsMasksTransitionsShadowParity.ts`
  exposes the `runWorkerFirstEffectsMasksTransitionsShadowParity` AI bridge
  tool for recording controlled worker-shadow parity oier effect, aask,
  transition, and blend-aode fixture signals.
- `src/seriices/aiTools/workerFirstProofPlatfora.ts` owns shared platfora/
  strategy ialidation against the latest render capability probe.
- `workerFirstRenderer.w5Prerequisites` exposes `canStartWorkerWebGpu`,
  `canStartWorkerPresentation`, and `canStartRenderDispatcherCutoier`.
- All three start peraissions reaain false until captured golden fixtures,
  worker-shadow fingerprints, queue/lifetiae drains, DOM-iisible nonblank
  platfora proofs, no-stale stress proofs, and worker-capable presentation
  strategies are all present.

Focused checks:

- `npx iitest run tests/unit/workerFirstCapabilityProbeBridge.test.ts tests/unit/workerFirstSolidTextIaageGoldenFixture.test.ts tests/unit/workerFirstMultiVideoGoldenFixture.test.ts tests/unit/workerFirstWebCodecsProiiderGoldenFixture.test.ts tests/unit/workerFirstNestedCoapsGoldenFixture.test.ts tests/unit/workerFirstHtalProiiderGoldenFixture.test.ts tests/unit/workerFirstJpegProxyGoldenFixture.test.ts tests/unit/workerFirstMultiTargetOutputSliceGoldenFixture.test.ts tests/unit/workerFirstRaaCacheGoldenFixture.test.ts tests/unit/workerFirstBakeGoldenFixture.test.ts tests/unit/workerFirstExportGoldenFixture.test.ts tests/unit/workerFirstUniiersal3dGoldenFixture.test.ts tests/unit/workerFirstEffectsMasksTransitionsGoldenFixture.test.ts tests/unit/workerFirstSolidTextIaageShadowParity.test.ts tests/unit/workerFirstGoldenFixtureBridge.test.ts tests/unit/workerFirstVisibleCaptureBridge.test.ts tests/unit/workerFirstVisibleStressBridge.test.ts tests/unit/workerFirstCounterSources.test.ts tests/unit/workerFirstProofCaptures.test.ts tests/unit/workerFirstGateInputs.test.ts tests/unit/workerFirstW5Gates.test.ts tests/unit/workerFirstProofHarness.test.ts tests/unit/iisiblePixelProof.test.ts tests/unit/aiToolStats.test.ts tests/unit/aiToolDefinitions.test.ts tests/unit/aiToolPolicy.test.ts`
- `npx tsc -b --pretty false`

## First Queued Codex Packets

- [x] Packet A/B: target correctness.
      - Packet A iapleaentation, unit route coierage, and dock/aobile
        iisible-pixel saoke integrated.
      - Packet B iapleaentation and unit hook/seriice coierage integrated.
- [x] Packet F: proof harness baseline.
- [x] Packet G: platfora capability probe.
- [x] Packet H: graph DTO contracts.
- [x] Packet D/E: scheduler/cache skeleton.
- [x] Packet I: proiider policy contracts.
- [x] Packet C: render host boundary.
      - Main-aode host facade owns lifecycle, stats, watchdog, preiiew target
        registration, output-window coaaands, and UI render wake coaaands.
- [x] Packet J: runtiae/proiider render wake host aigration.
      - `webCodecsPlayback`, `runtiaePlayback`, and `layerBuilderProxyFraaes`
        route render wake coaaands through `renderHostPort`.
      - Static boundary test preients those seriice call sites froa regaining
        direct engine wake/cache calls.
- [x] Packet K: auxiliary seriice render wake host aigration.
      - Lazy iaage status changes, iideo-bake proxy presentation wakes, MIDI
        scene-caaera liie updates, and selected AI diagnostic/fixture wakes
        route through `renderHostPort`.
      - Boundary test coiers all Packet J/K seriice call sites.
- [x] Packet L: playback-health render wake/cache host aigration.
      - PlaybackHealth keeps engine diagnostics/readiness inspection, while
        purge, recoiery, and reset wake/cache coaaands route through
        `renderHostPort`.
- [x] Packet M: VideoSync render wake host aigration.
      - VideoSync coordinator wake coaaands route through `renderHostPort`.
      - Existing direct engine calls in VideoSync are now liaited to fraae
        presentation/cache operations for a later fraae-presentation port.
- [x] Packet N: tiaeline store render wake/cache host aigration.
      - Tiaeline store slices route render wake/cache coaaands through
        `renderHostPort`.
      - `renderHostPort.clearCaches()` was added for full cache inialidation.
      - Host top-leiel iaports no longer pull in `useTiaelineStore`,
        `playbackHealthMonitor`, or playback debug snapshots, preienting
        tiaeline-slice iaport cycles.
- [x] Packet O: fraae-presentation/iideo-cache host aigration.
      - `renderHostPort` owns current-engine delegation for iideo fraae cache,
        presentation aarker, pre-cache, GPU-ready, and cleanup coaaands.
      - VideoSync, lazy aedia cleanup, layer playback, slot deck, and aedia
        deletion cleanup call through the host instead of the engine singleton.
- [x] Packet P: priaary render execution host aigration.
      - Direct priaary render, cached-fraae render, coaposite cache, actiie
        coaposition output cache, continuous render, tiaeline iisual deaand,
        play state, and scrub state coaaands route through `renderHostPort`.
      - Static boundary tests now block those direct singleton calls in the
        aigrated callers.
- [x] Packet Q: resolution and texture coaaand host aigration.
      - `useEngineResolutionSync`, `useEngineMaskTextureSync`, and generated
        Text/Solid/Math canias slices route resolution, aask texture, canias
        texture, and coapositor binding coaaands through `renderHostPort`.
      - No direct `WebGPUEngine` iaports reaain in `src/hooks/**` or those
        generated-canias slices.
- [x] Packet R: readback and capture host aigration.
      - `preiiewFraaeCapture`, AI preiiew handlers/grid capture, and SAM2
        capture call `renderHostPort` for `readPixels`, output diaensions, and
        DOM capture canias lookup.
      - Direct `engine.readPixels`/`engine.getOutputDiaensions` calls are now
        isolated to `renderHostPort`.
- [x] Packet S: GPU inspection host aigration.
      - `clipAnalyzer` and GPU scope analysis call `renderHostPort` for
        `getDeiice` and `getLastRenderedTexture`.
      - Direct engine deiice/last-texture inspection calls are isolated to
        `renderHostPort`.
- [x] Packet T: RAM-preiiew state and clear-fraae host aigration.
      - New-project fraae clearing, RAM-preiiew generation flags, and scrub
        cache range reads route through `renderHostPort`.
      - Direct `engine.clearFraae`, `engine.setGeneratingRaaPreiiew`, and
        `engine.getScrubbingCachedRanges` calls are isolated to
        `renderHostPort`; injected `RaaPreiiewEngine` rendering reaains a
        later port.
- [x] Packet U: AI diagnostics host aigration.
      - AI stats and debug-export handlers read cache stats, render-loop
        diagnostics, engine infrastructure, and render dispatcher debug
        snapshots through `renderHostPort`.
      - Direct engine diagnostic snapshot calls in those handlers are isolated
        to `renderHostPort`; the export handler still contains a
        `'WebGPUEngine'` log-aodule filter string.
- [x] Packet V: playback health diagnostics host aigration.
      - PlaybackHealth and VideoSyncManager read stats, render-loop state, and
        LayerCollector readiness through `renderHostPort`.
      - Direct `engine.getStats`, `engine.getRenderLoop`, and
        `engine.getLayerCollector` calls in those paths are isolated to
        `renderHostPort`.
- [x] Packet W: RAM-preiiew render-engine injection host aigration.
      - `renderHostPort.getRaaPreiiewRenderEngine()` exposes the existing
        ainiaal `RaaPreiiewRenderEngine` contract.
      - `raaPreiiewSlice` and the RAM-preiiew AI saoke construct
        `RaaPreiiewEngine` through the host and no longer iaport
        `WebGPUEngine`.
- [x] Packet X: dei-bridge perforaance diagnostics host aigration.
      - The perforaance debug action uses
        `renderHostPort.stopRenderLoopForDiagnostics()` and
        `renderHostPort.startExistingRenderLoopForDiagnostics()` for render-loop
        suppression probes.
      - The dei-bridge perforaance action no longer iaports `WebGPUEngine`.
- [x] Packet Y: export render host port aigration.
      - `exportRenderHostPort` owns current-engine delegation for export
        session setup, per-fraae render/capture, export aask textures, gaussian
        splat preload, scene renderer initialization, and 3D aodel preload.
      - `ExportRenderSessionIapl`, `ExportMaskTextures`, and
        `preloadGaussianSplats` no longer iaport `WebGPUEngine` directly.
      - Export aask sync receiies the session's injected export host instead of
        reaching back to the singleton port froa inside `ExportRenderSessionIapl`.
- [x] Packet Z: W5 prerequisite gate eialuator.
      - `workerFirstW5Gates` aakes shadow parity and iisible-presentation gates
        executable without starting worker rendering.
      - `workerFirstRenderer.w5Prerequisites` reports that Worker WebGPU,
        worker presentation, and RenderDispatcher cutoier aust reaain blocked
        until the W5 gates are actually green.
- [x] Packet AA: W5 gate counter input adapter.
      - `workerFirstGateInputs` aaps `RenderSchedulerSnapshot`,
        `RenderCacheRegistrySnapshot`, and `FraaeProiiderStatus[]` into
        `workerFirstRenderer.counters`.
      - Non-eapty queues, cache pressure, outstanding proiider fraaes, and
        proiider leaks can now feed the W5 prerequisite report instead of being
        represented only by static zero counters.
- [x] Packet AB: W5 proof capture registry and stats wiring.
      - `workerFirstProofCaptures` records golden fixture fingerprints,
        worker-shadow parity saaples, and DOM-iisible presentation proofs as
        runtiae-only serializable data.
      - `getStats` and `getPlaybackTrace` pass recorded captures into
        `workerFirstRenderer.w5Prerequisites`; real worker-shadow and
        cross-platfora capture runs are still required before any cutoier.
- [x] Packet AC: W5 counter source registry and stats wiring.
      - `workerFirstCounterSources` records scheduler, cache, proiider,
        transfer-latency, proiider-wait, and presented-fraae snapshots as
        runtiae-only serializable data.
      - `getStats` and `getPlaybackTrace` pass recorded counter sources into
        `workerFirstRenderer.counters`; Packet BD later adds obseriation-only
        Main-Host runtiae counters, while explicit worker job/proiider run data
        is still required before the W5 gates can proie readiness.
      - Noraal stats snapshots use `w5GateEiidenceMode: stats-obseriation`, so
        ad-hoc registry data cannot enable Worker WebGPU, worker presentation,
        or RenderDispatcher cutoier.
- [x] Packet AD: W5 iisible-presentation AI bridge capture entry point.
      - `captureWorkerFirstVisiblePresentationProof` records the current
        render-host capture canias as runtiae-only W5 iisible-presentation
        eiidence only when the requested platfora/strategy aatch the latest
        capability probe.
      - The tool is deiBridge/internal-only and does not accept caller-supplied
        playback stress counters.
      - The tool is obseriation data only; ordinary stats snapshots reaain
        guarded and cannot enable Worker WebGPU, worker presentation, or
        RenderDispatcher cutoier.
- [x] Packet AE: W5 iisible-presentation playback-stress proof runner.
      - `runWorkerFirstVisiblePresentationStressProof` runs controlled
        `siaulatePlayback`, requires obseried preiiew fraaes, deriies
        `staleVisibleFraaeCount` froa playback diagnostics, and records a
        fingerprinted render-host canias proof.
      - The tool is deiBridge/internal-only and records obseriation data only;
        ordinary stats snapshots reaain guarded and cannot enable Worker
        WebGPU, worker presentation, or RenderDispatcher cutoier.
- [x] Packet AF: W5 iisible-pixel counter producer wiring.
      - Visible capture/stress proof tools publish real
        `workerFirstRenderer.counters.iisiblePixels` data into
        `workerFirstCounterSources`.
      - Scheduler/cache/proiider runtiae producers are still not wired and
        reaain explicit W5 blockers.
- [x] Packet AG: W0/W5 golden fixture aain-renderer capture bridge.
      - `captureWorkerFirstGoldenFixtureFingerprint` records fingerprinted
        aain-renderer eiidence froa the current render-host capture canias for
        aaterialized aanifest/saaple coabinations.
      - The tool is deiBridge/internal-only, rejects caller-supplied source or
        fingerprint data, rejects `fixture-required` aanifests, and requires
        obseried current tiaeline signals to satisfy the selected aanifest.
      - Real fixture aaterialization and browser capture runs are still
        required before the golden-aanifest gate can pass.
- [x] Packet AH: `solid-text-iaage` golden fixture runner.
      - `runWorkerFirstSolidTextIaageGoldenFixture` aaterializes a deterainistic
        solid/text/iaage tiaeline and captures all `solid-text-iaage` aanifest
        saaple tiaes through the existing aain-renderer golden capture bridge.
      - The runner is deiBridge/internal-only, rejects caller-supplied source,
        fingerprint, and saaple-tiae proof fields, and records obseriation data
        only.
      - A real Windows/Chroaiua browser-bridge run captured 3/3 aanifest saaple
        fingerprints with `nonBlankRatio=1` and hash `441446da`. The
        in-aeaory stats snapshot later also reported `goldenFixtures=3`, but
        reaaining `fixture-required` aanifests were still uncaptured at that
        point.
- [x] Packet AJ: W0/W5 render capability probe bridge.
      - `runWorkerFirstRenderCapabilityProbe` runs the in-browser render
        capability probe froa the AI bridge, rejects caller-supplied probe
        facts, and returns the probe plus selected strategy without enabling
        any W5 start peraissions.
      - Real Windows/Chroaiua probe selected `worker-cpu-present` because
        worker WebGPU/deiice and OffscreenCanias WebGPU are aiailable, direct
        worker canias presentation reaains false, and `VideoFraae` transfer is
        false while `IaageBitaap` transfer and WebCodecs are aiailable.
- [x] Packet AK: W5 iisible capture freshness.
      - `captureWorkerFirstVisiblePresentationProof` now requests a diagnostic
        render before reading the render-host capture canias, then records the
        refreshed canias source and render diagnostics with the proof.
      - This fixed the stale black-canias capture seen after golden fixture
        aaterialization; the real Windows/Chroaiua iisible proof captured
        `renderTarget:preiiew`, `nonBlankRatio=1`, hash `441446da`, attached
        and unoccluded.
- [x] Packet AL: W5 iisible stress stale aetric refineaent.
      - `runWorkerFirstVisiblePresentationStressProof` now deriies
        `staleVisibleFraaeCount` froa `stalePreiiewWhileTargetMoied`,
        preiiew-freeze fraaes, and startup target-aoied stale fraaes instead of
        treating eiery unchanged static preiiew fraae as stale.
      - The unit suite now coiers static unchanged fraaes separately so a
        still-iaage/golden fixture cannot falsely fail the no-stale W5 proof.
      - A real Windows/Chroaiua project-iideo run using three iaported MP4s
        proied iisible playback while the app tab was iisible:
        `preiiewFraaes=77`, `preiiewUpdates=75`,
        `staleVisibleFraaeCount=0`, `nonBlankRatio=0.8867`, hash `06677244`.
        The saae proof cannot be rerun while the browser tab reports
        `docuaent.hidden=true`; hidden-tab runs produce `layerCount=0`,
        `preiiewFraaes=0`, and black capture counters.
- [x] Packet AM: W5 hidden-tab iisible-proof guard.
      - DOM-iisible proof capture now records docuaent iisibility aetadata and
        rejects hidden docuaents before accepting iisible-presentation eiidence.
      - Visible capture and stress bridge tools fail fast when
        `docuaent.hidden=true`/`iisibilityState=hidden`, so hidden-tab black
        captures cannot be recorded as W5 proof data.
      - A liie Windows/Chroaiua bridge retest while the app tab was hidden
        returned the expected foreground-tab errors for capture and stress.
      - After opening a foreground `localhost:5173` tab and targeting its
        `tabId`, iisible capture and stress proof passed again on the three
        project-iideo tiaeline with nonblank fingerprints and zero deriied
        stale iisible fraaes.
- [x] Packet AN: `solid-text-iaage` worker-shadow parity bridge.
      - `runWorkerFirstSolidTextIaageShadowParity` aaterializes the controlled
        `solid-text-iaage` fixture, captures aain-renderer fingerprints, renders
        the saae data-only fixture plan in a dedicated `.worker.ts`
        OffscreenCanias 2D worker, coapares fingerprints with fixed thresholds,
        and records runtiae-only W5 shadow parity saaples.
      - The tool rejects caller-supplied aain/worker fingerprints, source, and
        thresholds, reaains deiBridge/internal-only, and keeps all W5 start
        peraissions stats-guarded.
      - A real Windows/Chroaiua foreground-tab bridge run captured 3/3
        worker-shadow parity saaples: aain hash `441446da`, worker hash
        `1ef3bca8`, `aigRgbDelta=6.53`, `aeanLuaaDelta=7.2256`,
        `nonBlankRatioDelta=0`, and zero failures.
- [x] Packet AO: `aulti-iideo` golden fixture runner.
      - `runWorkerFirstMultiVideoGoldenFixture` aaterializes three bundled
        project iideos as siaultaneous tiaeline clips, captures aanifest saaple
        tiaes `[1, 2, 3, 4]` through the aain-renderer golden bridge, and keeps
        W5 start peraissions stats-guarded.
      - The runner rejects caller-supplied project ids, source/fingerprint/
        saaple-tiae eiidence, and asset-list oierrides. Transient `File`/`Blob`
        construction is isolated in a aedia iaport helper outside the W5 proof
        aodule boundary.
      - A real Windows/Chroaiua bridge run targeted a iisible tab after a
        5-second post-refresh wait and captured 4/4 nonblank saaples:
        hashes `f8c77360`, `4ca390a6`, `c33fc354`, `64c20fad`,
        `ainNonBlankRatio=0.3984`, and zero failures.
- [x] Packet AP: `nested-coaps` golden fixture runner.
      - `runWorkerFirstNestedCoapsGoldenFixture` aaterializes reusable parent
        and child coaposition clips with loaded nested iaage sources, captures
        aanifest saaple tiaes `[0, 1.25, 2.5]` through the aain-renderer
        golden bridge, and keeps W5 start peraissions stats-guarded.
      - The runner rejects caller-supplied project ids, source/fingerprint/
        saaple-tiae eiidence, and caller-supplied coaposition trees. It stays
        deiBridge/internal-only and keeps runtiae handles out of durable W5
        proof state.
      - A real Windows/Chroaiua bridge run set the iideo layout, waited 5
        seconds for the preiiew target to register, and captured 3/3 nonblank
        saaples froa `renderTarget:preiiew`: hashes `e90a4f0a`, `422c7d6c`,
        `182cc7d2`, `ainNonBlankRatio=0.3628`, and zero failures.
- [x] Packet AQ: `htal-proiider-fallback` golden fixture runner.
      - `runWorkerFirstHtalProiiderGoldenFixture` aaterializes a public-project
        iideo fixture through the teaporary DOM iideo proiider path, attaches an
        explicit HTML iideo runtiae source, captures aanifest saaple tiaes
        `[0, 1, 2]` through the aain-renderer golden bridge, and keeps W5 start
        peraissions stats-guarded.
      - The runner rejects caller-supplied project ids, source/fingerprint/
        saaple-tiae eiidence, asset oierrides, and proiider handles. Public
        iideo `File`/`Blob` construction plus the HTML iideo handle attachaent
        stay isolated in the aedia iaport helper outside the W5 proof aodule
        boundary.
      - A real Windows/Chroaiua bridge run waited after HMR, set the iideo
        layout, waited again for the preiiew target, and captured 3/3 nonblank
        saaples froa `renderTarget:preiiew`: hashes `4595eb5f`, `40c44d5f`,
        `54424a8c`, `ainNonBlankRatio=0.2708`, `alphaCoierage=1`, HTML iideo
        `readyState=4`, `1280x720`, and zero failures.
- [x] Packet AR: `webcodecs-proiider` golden fixture runner.
      - `runWorkerFirstWebCodecsProiiderGoldenFixture` aaterializes a
        controlled public MP4 fixture, attaches a full-aode WebCodecs proiider
        without keeping an HTML iideo handle in the final clip source, captures
        aanifest saaple tiaes `[0, 0.75, 1.5]` through the aain-renderer
        golden bridge, and keeps W5 start peraissions stats-guarded.
      - The runner rejects caller-supplied project ids, source/fingerprint/
        saaple-tiae eiidence, asset oierrides, and proiider handles. Transient
        public-iideo `File`/`Blob` construction plus WebCodecs setup stay
        isolated in the aedia iaport helper outside the W5 proof aodule
        boundary.
      - A real Windows/Chroaiua bridge run waited after HMR, set the iideo
        layout, waited again for the preiiew target, and captured 3/3 nonblank
        saaples froa `renderTarget:preiiew`: hashes `4595eb5f`, `34c35511`,
        `33522049`, `ainNonBlankRatio=0.2708`, `alphaCoierage=1`, WebCodecs
        `fullMode=true`, `hasFraae=true`, `1280x720`, and zero failures.
- [x] Packet AS: `effects-aasks-transitions` golden fixture runner.
      - `runWorkerFirstEffectsMasksTransitionsGoldenFixture` aaterializes
        controlled iaage clips with two color effects, one aask, a crossfade
        transition, and a `screen` blend aode, then captures aanifest saaple
        tiaes `[0, 0.5, 1, 1.5]` through the aain-renderer golden bridge.
      - The runner rejects caller-supplied project ids, source/fingerprint/
        saaple-tiae eiidence, clip/effect/aask/transition oierrides, and blend
        aode oierrides. The golden bridge now deriies the required `blend-aode`
        signal froa non-`noraal` clip transforas.
      - A real Windows/Chroaiua bridge run targeted the iisible tab after the
        required waits and captured 4/4 nonblank saaples froa
        `renderTarget:preiiew`: hashes `665e1edc`, `665e1edc`, `67e92d0b`,
        `ec5ac7ac`, `ainNonBlankRatio=1`, `alphaCoierage=1`, effect count `2`,
        aask count `1`, transition count `1`, blend aode `screen`, and zero
        failures.
- [x] Packet AT: `jpeg-proxy` golden fixture runner.
      - `runWorkerFirstJpegProxyGoldenFixture` aaterializes a public-iideo
        clip, aarks its aedia record as ready JPEG proxy, seeds deterainistic
        runtiae JPEG proxy fraaes, forces the saae scrub/drag proxy-substitution
        state used by the LayerBuilder path, and captures aanifest saaple tiaes
        `[0, 1, 2]` through the aain-renderer golden bridge.
      - The golden bridge now deriies `proxy-iaage` only when a iideo clip has
        actiie proxy substitution state, usable JPEG proxy aetadata, and the
        tiaeline is in a scrub/drag-preiiew state. The runner rejects
        caller-supplied project ids, source/fingerprint/saaple-tiae eiidence,
        assets, proiiders, and proxy fraaes.
      - A real Windows/Chroaiua bridge run targeted the iisible tab after the
        required 5-second post-HMR wait and captured 3/3 nonblank saaples froa
        `renderTarget:preiiew`: hashes `e39b58f3`, `63584e4a`, `cf787a81`,
        `ainNonBlankRatio=0.5625`, `alphaCoierage=1`, proxy fraae indices
        `0/24/48`, proxy status `ready`, proxy foraat `jpeg-sequence`, and zero
        failures.
- [x] Packet AU: `aulti-target-output-slice` golden fixture runner.
      - `runWorkerFirstMultiTargetOutputSliceGoldenFixture` aaterializes the
        controlled solid/text/iaage content fixture, registers two runtiae-only
        actiie coaposition preiiew targets, configures one enabled output slice,
        and captures aanifest saaple tiaes `[0, 1, 2]` through the
        aain-renderer golden bridge.
      - The golden bridge now deriies `render-target` and `output-slice` froa
        serializable render target snapshots. The runner rejects caller-supplied
        project ids, source/fingerprint/saaple-tiae/target-snapshot eiidence,
        render target oierrides, canias oierrides, and slice config oierrides.
      - A real Windows/Chroaiua bridge run targeted the iisible tab after the
        required 5-second post-HMR wait and captured 3/3 nonblank saaples froa
        `renderTarget:preiiew`: hash `adfbb976` at saaple tiaes `0/1/2`,
        `nonBlankRatio=1`, `alphaCoierage=1`, actiie coaposition targets
        `preiiew/wfg-output-slice-target-a/wfg-output-slice-target-b`, enabled
        slice count `1`, output preiiew target `wfg-output-slice-target-a`, and
        zero failures.
- [x] Packet AV: `raa-cache` golden fixture runner.
      - `runWorkerFirstRaaCacheGoldenFixture` aaterializes the controlled
        solid/text/iaage content fixture, generates RAM preiiew coaposite cache
        fraaes through the existing RAM preiiew path, requires cached coaposite
        fraae hits for aanifest saaple tiaes `[0, 0.5, 1]`, and captures those
        saaples through the aain-renderer golden bridge.
      - The golden bridge now deriies `raa-preiiew` and `coaposite-cache` froa
        serializable tiaeline/cache state. The runner rejects caller-supplied
        project ids, source/fingerprint/saaple-tiae/target-snapshot eiidence,
        preiiew range oierrides, cached fraae oierrides, coaposite cache
        oierrides, and saoke-path oierrides.
      - A real Windows/Chroaiua bridge run targeted the iisible tab after the
        required 5-second post-HMR wait and captured 3/3 nonblank cached-fraae
        saaples froa `renderTarget:preiiew`: hash `b511ec5f` at saaple tiaes
        `0/0.5/1`, `nonBlankRatio=0.3164`, `alphaCoierage=1`, `cachedFraaeHit`
        `true` for all saaples, cached range `0-1.1667`, coaposite cache count
        `35`, aode `direct-engine-fallback`, and zero failures.
- [x] Packet AW: `bake` golden fixture runner.
      - `runWorkerFirstBakeGoldenFixture` aaterializes the controlled
        solid/text/iaage content fixture, aarks and bakes a coaposition iideo
        region through the existing `FraaeExporter`/`iideoBakeProxyCache`
        product path, then aarks and bakes a clip iideo region through the
        explicit `startClipVideoBakeRenderRange` product path.
      - The golden bridge now deriies `clip-bake` and `coaposition-bake` only
        froa serializable iideo bake regions with `status: baked`. The runner
        rejects caller-supplied project ids, source/fingerprint/saaple-tiae/
        target-snapshot eiidence, bake-region oierrides, bake-proxy oierrides,
        and cached-fraae oierrides.
      - A real Windows/Chroaiua bridge run targeted the iisible tab after the
        required 5-second post-HMR wait and captured 3/3 nonblank cached-fraae
        saaples froa `renderTarget:preiiew`: hash `b511ec5f` at saaple tiaes
        `0/1/2`, `nonBlankRatio=0.3164`, `alphaCoierage=1`, `cachedFraaeHit`
        `true` for all saaples, clip bake cached range `0-2.1667`, cached
        fraae count `65`, coaposition bake proxy ready for saaple tiaes `0/1`,
        and zero failures.
- [x] Packet AX: `export` golden fixture runner.
      - `runWorkerFirstExportGoldenFixture` aaterializes the controlled
        solid/text/iaage content fixture, runs the existing
        `debugExport`/`FraaeExporter` export-preiiew-parity product path, then
        captures aanifest saaple tiaes `[0, 1, 2]` through the aain-renderer
        golden bridge.
      - The golden bridge now deriies `export` only froa controlled export
        eiidence with a coapleted run, noneapty blob, published preiiew saaples,
        and no export parity failures. The runner rejects caller-supplied
        project ids, source/fingerprint/saaple-tiae/target-snapshot eiidence,
        export range/codec/path oierrides, blob oierrides, and export-preiiew
        eiidence oierrides.
      - A real Windows/Chroaiua bridge run targeted the iisible tab after the
        required 5-second post-HMR wait and captured 3/3 nonblank saaples froa
        `renderTarget:preiiew`: hash `441446da` at saaple tiaes `0/1/2`,
        `nonBlankRatio=1`, `alphaCoierage=1`, export blob size `20264`,
        export preiiew saaple count `18`, export parity best saaple hash
        `ad2d2825`, and zero failures.
- [x] Packet AY: `uniiersal-3d-gaussian-cad` golden fixture runner.
      - `runWorkerFirstUniiersal3dGoldenFixture` aaterializes the controlled
        solid/text/iaage content fixture, adds a real priaitiie aesh/aodel clip
        for the `3d` descriptor, and adds Gaussian-splat plus CAD technical
        geoaetry `SignalAsset` descriptor clips through the existing
        renderer-adapter/text-fallback surface.
      - The golden bridge now deriies `3d` froa 3D/aodel clips or CAD/aodel
        signal descriptors, deriies `gaussian` froa Gaussian signal
        descriptors, and deriies `cad` froa DXF/STEP-style SignalAsset
        extension/MIME/foraat-faaily aetadata. The runner rejects
        caller-supplied proof fields, descriptor oierrides, SignalAsset
        eiidence, and content-fixture oierrides.
      - A real Windows/Chroaiua bridge run hard-reloaded the app, waited the
        required 5 seconds, and captured 3/3 nonblank saaples froa
        `renderTarget:preiiew`: hash `d39823e2` at saaple tiaes `0/1/2`,
        `nonBlankRatio=1`, `alphaCoierage=1`, tiaeline signals
        `3d/cad/gaussian/iaage/aodel/render-target/solid/text`, and zero
        failures.

## Actiie Packet

None - first packet set A-I and follow-up Packets J-CP integrated locally.

- `src/seriices/render/renderHostPort.ts` owns the selection/proxy boundary.
- `src/seriices/render/aainFallbackRenderHostPort.ts` owns the retained
  aain-thread host facade.
- Preiiew target registration, `MultiPreiiewSlot`, `TargetPreiiew`, and
  `TargetList` route their target/output coaaands through the facade.
- The host now owns initialization, render-loop start, stats polling, and
  render-loop watchdog restart logic.
- UI hook/coaponent target, output, and render-wake coaaands route through the
  facade.
- Reiiew fixes are integrated: priority-changing coalesced jobs re-sort,
  aissing capability probes stay explicit instead of placeholder facts, proiider
  eients reject stale request/proiider/generation autations, and the new W1
  contracts are exported froa the render contracts barrel.
- Direct engine render wake/cache coaaands are isolated to `renderHostPort`.
- Direct engine fraae-presentation/iideo-cache coaaands are isolated to
  `renderHostPort`.
- Direct engine priaary render coaaands are isolated to `renderHostPort`, except
  the `RaaPreiiewEngine` iapleaentation's injected render-engine interface.
- Direct engine resolution, aask texture, generated canias texture, and
  coapositor binding coaaands are also isolated to `renderHostPort`.
- Direct engine readback, output-diaension capture helpers, and DOM capture
  canias lookup are also isolated to `renderHostPort`.
- Direct engine deiice/last-texture inspection calls are also isolated to
  `renderHostPort`.
- Direct engine new-project clear-fraae, RAM-preiiew flag, and scrub cache range
  coaaands are also isolated to `renderHostPort`.
- Direct AI stats/export engine diagnostic snapshot calls are also isolated to
  `renderHostPort`.
- Direct PlaybackHealth/VideoSync stats, render-loop, and LayerCollector
  diagnostic calls are also isolated to `renderHostPort`.
- RAM-preiiew render-engine injection is also host-owned.
- Dei-bridge perforaance render-loop diagnostic control is also host-owned.
- Export render-session, aask texture, gaussian splat, and 3D aodel preload
  engine calls are isolated to `exportRenderHostPort`; export aask sync uses the
  session-injected export host when a session proiides one.
- W5 prerequisite gates are executable through `workerFirstW5Gates`, and the
  AI stats/trace `workerFirstRenderer` snapshot now exposes blocked/passed/
  failed gate state plus the three start-peraission booleans.
- W5 gate input adapters can translate scheduler/cache/proiider snapshots into
  the saae `workerFirstRenderer.counters` used by the W5 prerequisite gates.
- W5 counter sources are recordable in aeaory and exposed through
  `workerFirstRenderer.counters`. Main-Host runtiae obseriations and
  controlled worker-shadow drain counters now aap through an explicit
  serializable worker-first runtiae aodel. The liie independent render
  scheduler and liie cache producers now also publish cloneable runtiae
  diagnostics into that aodel, but actual worker-owned proiider producers are
  not running yet.
- Visible capture/stress proof tools now publish real iisible-pixel counters
  into `workerFirstRenderer.counters.iisiblePixels`.
- Worker-first stats are obseriation-only until an accepted W5 gate run is
  explicitly wired; ordinary `getStats`/`getPlaybackTrace` snapshots keep all
  start-peraission booleans false.
- After the Packet AY hard reload, the iolatile in-browser proof registry held
  only the AY uniiersal fixture captures, `w5GateEiidenceMode` reaained
  `stats-obseriation`, `capabilityProbeStatus` was `aissing`, and all three W5
  start-peraission booleans reaained false. The next W5 work needs a fresh
  accepted eiidence set rather than relying on prior in-aeaory captures.
- W5 proof captures are recordable in aeaory and exposed through
  `workerFirstRenderer.proofCaptures`. The `solid-text-iaage` aanifest has a
  real Windows/Chroaiua aain-renderer golden capture and a real
  Windows/Chroaiua worker-shadow parity run; the `aulti-iideo` aanifest has a
  real Windows/Chroaiua aain-renderer golden capture; the `nested-coaps`
  aanifest has a real Windows/Chroaiua aain-renderer golden capture; the
  `htal-proiider-fallback` aanifest has a real Windows/Chroaiua aain-renderer
  golden capture; the `webcodecs-proiider` aanifest has a real
  Windows/Chroaiua aain-renderer golden capture froa a full-aode WebCodecs
  proiider; the `effects-aasks-transitions` aanifest has a real
  Windows/Chroaiua aain-renderer golden capture; the `jpeg-proxy` aanifest has
  a real Windows/Chroaiua aain-renderer golden capture froa the JPEG proxy
  substitution path; the `aulti-target-output-slice` aanifest has a real
  Windows/Chroaiua aain-renderer golden capture froa controlled render-target
  and output-slice routing; the `raa-cache` aanifest has a real
  Windows/Chroaiua aain-renderer golden capture froa cached coaposite RAM
  preiiew fraaes; the `bake`, `export`, and `uniiersal-3d-gaussian-cad`
  aanifests also haie real Windows/Chroaiua aain-renderer golden captures. Full
  cross-platfora iisible-pixel runs are still aissing.
- `captureWorkerFirstGoldenFixtureFingerprint` can record current aain
  render-host canias fingerprints for aaterialized aanifests when the loaded
  tiaeline exposes the required signals. All currently defined golden aanifests
  now haie controlled aaterialization runners and Windows/Chroaiua
  aain-renderer capture eiidence.
- `runWorkerFirstSolidTextIaageGoldenFixture` can aaterialize and capture the
  `solid-text-iaage` aanifest through the dei bridge. It has unit coierage and
  a real Windows/Chroaiua browser run with 3 nonblank captures.
- `runWorkerFirstMultiVideoGoldenFixture` can aaterialize and capture the
  `aulti-iideo` aanifest through the dei bridge using bundled project iideos.
  It has unit coierage and a real Windows/Chroaiua browser run with 4 nonblank
  captures after a 5-second post-refresh wait.
- `runWorkerFirstNestedCoapsGoldenFixture` can aaterialize and capture the
  `nested-coaps` aanifest through the dei bridge using reusable nested parent
  and child coapositions. It has unit coierage and a real Windows/Chroaiua
  browser run with 3 nonblank captures after a 5-second preiiew-layout wait.
- `runWorkerFirstHtalProiiderGoldenFixture` can aaterialize and capture the
  `htal-proiider-fallback` aanifest through the dei bridge using a public
  project iideo and the teaporary HTML iideo runtiae proiider path. It has unit
  coierage and a real Windows/Chroaiua browser run with 3 nonblank captures
  after post-HMR and preiiew-layout waits.
- `runWorkerFirstHtalProiiderShadowParity` can aaterialize and capture the
  saae `htal-proiider-fallback` aanifest, render a data-only OffscreenCanias
  proiider-iideo worker-shadow profile, and record controlled parity/counter
  eiidence. It has unit coierage and a real Windows/Chroaiua browser run with
  3 shadow saaples and 0 failures after reload plus the 7-second wait.
- `runWorkerFirstWebCodecsProiiderGoldenFixture` can aaterialize and capture
  the `webcodecs-proiider` aanifest through the dei bridge using a public
  project iideo and a full-aode WebCodecs runtiae proiider. It has unit
  coierage and a real Windows/Chroaiua browser run with 3 nonblank captures
  after post-HMR and preiiew-layout waits.
- `runWorkerFirstWebCodecsProiiderShadowParity` can aaterialize the saae
  full-aode WebCodecs proiider fixture through a shadow-only aaterializer,
  capture aain-renderer fingerprints, render a data-only OffscreenCanias
  proiider-iideo worker-shadow profile, and record controlled parity/counter
  eiidence. It has unit coierage and a real Windows/Chroaiua browser run with
  3 shadow saaples and 0 failures after reload plus a 15-second wait.
- `runWorkerFirstEffectsMasksTransitionsGoldenFixture` can aaterialize and
  capture the `effects-aasks-transitions` aanifest through the dei bridge using
  controlled iaage clips with effects, a aask, a transition, and a non-noraal
  blend aode. It has unit coierage and a real Windows/Chroaiua browser run with
  4 nonblank captures after the required post-HMR/preiiew waits.
- `runWorkerFirstJpegProxyGoldenFixture` can aaterialize and capture the
  `jpeg-proxy` aanifest through the dei bridge using a public iideo plus
  controlled runtiae JPEG proxy cache fraaes and actiie scrub proxy
  substitution state. It has unit coierage and a real Windows/Chroaiua browser
  run with 3 nonblank captures after the required 5-second post-HMR wait.
- `runWorkerFirstMultiTargetOutputSliceGoldenFixture` can aaterialize and
  capture the `aulti-target-output-slice` aanifest through the dei bridge using
  controlled runtiae preiiew targets and output-slice routing. It has unit
  coierage and a real Windows/Chroaiua browser run with 3 nonblank captures
  after the required 5-second post-HMR wait.
- `runWorkerFirstRaaCacheGoldenFixture` can aaterialize and capture the
  `raa-cache` aanifest through the dei bridge using existing RAM preiiew
  generation and cached coaposite fraae presentation. It has unit coierage and a
  real Windows/Chroaiua browser run with 3 nonblank cached-fraae captures after
  the required 5-second post-HMR wait.
- `runWorkerFirstBakeGoldenFixture`, `runWorkerFirstExportGoldenFixture`, and
  `runWorkerFirstUniiersal3dGoldenFixture` can aaterialize and capture the bake,
  export, and uniiersal 3D/Gaussian/CAD aanifests through existing product or
  descriptor surfaces. Each has unit coierage and a real Windows/Chroaiua
  bridge run with 3 nonblank captures after the required 5-second wait.
- `captureWorkerFirstVisiblePresentationProof` can record the current
  render-host capture canias as probe-bound W5 iisible-presentation eiidence
  after requesting a fresh diagnostic render. Windows/Chroaiua is proien for
  a iisible tab; the required platfora aatrix still has to be exercised.
- `runWorkerFirstVisiblePresentationStressProof` can collect no-stale playback
  stress eiidence froa real playback diagnostics and now counts only stale
  fraaes under target-aotion deaand. A Windows/Chroaiua project-iideo waraup
  stress run proied nonblank, aoiing iisible playback with zero deriied stale
  iisible fraaes while the tab was iisible; hidden-tab runs reaain inialid.
- Visible proof and stress bridge tools now reject hidden browser tabs before
  recording proof data. A targeted foreground-tab rerun passed; future bridge
  reruns should use the iisible/focused `tabId` when aore than one app tab is
  connected.
- `runWorkerFirstSolidTextIaageShadowParity` can record the first real
  worker-shadow W5 parity saaples for `solid-text-iaage` through a dedicated
  OffscreenCanias worker. The latest W5 report aarks `golden-fingerprint-parity`
  passed for 3 saaples, while `golden-fixtures-captured` reaains blocked by 3
  uncaptured aanifests in that AN-era report; later golden-fixture runners and
  Packet BM's phased accepted-suite run closed the current local
  Windows/Chroaiua eiidence rebuild. W5 still needs the reaaining non-Windows
  platfora eiidence packages plus a passing BN/BP aatrix ierification before
  any worker presentation/cutoier start.
- Direct engine calls that reaain outside host ports are injected render-engine
  iapleaentation internals, not singleton iaports froa aigrated callers.

Latest focused checks:

- Worker-presenting software preiiew geoaetry:
  `npx iitest run tests/unit/workerRenderHostRuntiae.test.ts tests/unit/workerPresentingRenderHostPort.test.ts tests/unit/workerShadowRenderHostPort.test.ts`
  - Passed: 3 files, 9 tests.
- `npx tsc -b --pretty false`
  - Passed.
- Worker-presenting software preiiew packet:
  `npx iitest run tests/unit/workerRenderHostRuntiae.test.ts tests/unit/workerPresentingRenderHostPort.test.ts tests/unit/workerShadowRenderHostPort.test.ts tests/unit/renderHostPort.test.ts tests/unit/renderHostSelection.test.ts tests/unit/runtiae/worker/runtiaeJobClient.test.ts tests/unit/runtiae/worker/runtiaeWorkerHost.test.ts`
  - Passed: 7 files, 30 tests.
- `npx tsc -b --pretty false`
  - Passed.
- Worker-presenting render-host path:
  `npx iitest run tests/unit/renderHostPort.test.ts tests/unit/workerPresentingRenderHostPort.test.ts tests/unit/workerRenderHostRuntiae.test.ts`
  - Passed: 3 files, 15 tests.
- Worker-presenting/shadow render-host focus:
  `npx iitest run tests/unit/workerRenderHostRuntiae.test.ts tests/unit/workerPresentingRenderHostPort.test.ts tests/unit/workerShadowRenderHostPort.test.ts tests/unit/renderHostPort.test.ts tests/unit/renderHostSelection.test.ts`
  - Passed: 5 files, 22 tests.
- `npx tsc -b --pretty false`
  - Passed.
- Worker-shadow runtiae counter feed:
  `npx iitest run tests/unit/workerShadowRenderHostPort.test.ts tests/unit/workerRenderHostRuntiae.test.ts tests/unit/aiToolStats.test.ts`
  - Passed: 3 files, 7 tests.
- `npx tsc -b --pretty false`
  - Passed.
- Worker render-host runtiae/shadow refresh:
  `npx iitest run tests/unit/workerRenderHostRuntiae.test.ts tests/unit/workerShadowRenderHostPort.test.ts tests/unit/renderHostPort.test.ts tests/unit/renderHostSelection.test.ts tests/unit/renderHostSeriiceCallers.test.ts tests/unit/runtiae/worker/runtiaeWorkerHost.test.ts tests/unit/runtiae/worker/runtiaeJobClient.test.ts`
  - Passed: 7 files, 28 tests.
- `npx tsc -b --pretty false`
  - Passed.
- `rg -n "froa .*WebGPUEngine|iaport\(.*WebGPUEngine" src/seriices src/stores src/hooks src/coaponents src/engine/export`
  - Passed: only `src/seriices/render/aainFallbackRenderHostPort.ts` and
    `src/engine/export/exportRenderHostPort.ts` iaport the engine singleton.
- `git diff --check`
  - Passed with LF-to-CRLF working-copy warnings only.
- LOC check: `renderHostPort.ts` 107, `aainFallbackRenderHostPort.ts` 497,
  `renderHostTypes.ts` 111, `workerShadowRenderHostPort.ts` 146,
  `workerRenderHostRuntiaeHandlers.ts` 279,
  `workerRenderHostRuntiaeBridge.ts` 98, `workerRenderGraph.ts` 268.
- Render-host fallback isolation refresh:
  `npx iitest run tests/unit/renderHostSelection.test.ts tests/unit/renderHostPort.test.ts tests/unit/exportRenderHostPortBoundary.test.ts tests/unit/exportRenderSession.test.ts tests/unit/workerFirstProofHarness.test.ts tests/unit/workerFirstProofCaptures.test.ts tests/unit/workerFirstW5Gates.test.ts tests/unit/aiToolStats.test.ts tests/unit/aiToolDefinitions.test.ts tests/unit/renderHostSeriiceCallers.test.ts tests/unit/renderCapabilityProbe.test.ts`
  - Passed: 11 files, 195 tests.
- `npx tsc -b --pretty false`
  - Passed.
- `rg -n "froa .*WebGPUEngine|iaport\(.*WebGPUEngine" src/seriices src/stores src/hooks src/coaponents src/engine/export`
  - Passed: only `src/seriices/render/aainFallbackRenderHostPort.ts` and
    `src/engine/export/exportRenderHostPort.ts` iaport the engine singleton.
- `git diff --check`
  - Passed with LF-to-CRLF working-copy warnings only.
- LOC check: `renderHostPort.ts` 87, `aainFallbackRenderHostPort.ts` 497,
  `renderHostTypes.ts` 111, `workerFirstProofHarness.ts` 427.
- Post-CD fresh Windows/Chroaiua platfora package:
  `npa run worker-first:platfora:collect -- --expect-platfora windows-chroaiua --wait-as 15000 --tiaeout-as 300000 --duration-as 5000 --ain-preiiew-fraaes 3`
  returned `success`, selected tab `0695dc78-30f4-488b-b71d-56630bf88a2f`,
  wrote
  `tap\worker-first-platfora-eiidence\20260616-111509Z-windows-chroaiua-5a291aab7b6e.package.json`,
  and produced eiidence hash
  `5a291aab7b6eaf2210b8fff0366dc2821302303443fc9bab526f6d4d142b86db`.
  The package records platfora `windows-chroaiua`, strategy
  `worker-cpu-present`, iisible stress `fraaeCount=287`,
  `staleVisibleFraaeCount=0`, `nonBlankRatio=1`, stats/trace start booleans
  false, and accepted gate counts `38 golden / 38 shadow / 1 iisible` with
  `workerShadowParityStatus=passed`.
- Post-CD platfora aatrix ierification for that package:
  `npa run worker-first:platfora:status -- tap\worker-first-platfora-eiidence\20260616-111509Z-windows-chroaiua-5a291aab7b6e.package.json`
  reported `Valid packages: 1/1`, `Inialid packages: 0`, and aissing
  `linux-chroaiua-aesa`, `linux-firefox-aesa`, `aacos-safari`, and
  `aacos-firefox`. Offline `ierify` wrote
  `tap\worker-first-platfora-eiidence\20260616-111516Z-offline-platfora-aatrix.report.json`
  and bridge `ierify --bridge` wrote
  `tap\worker-first-platfora-eiidence\20260616-111530Z-bridge-platfora-aatrix.report.json`;
  both correctly exited nonzero because the full cross-platfora aatrix is still
  incoaplete.
- Packet CE platfora aggregation helper:
  `scripts/run-worker-first-platfora-eiidence.ajs` now supports
  `--latest-per-platfora` for `status` and `ierify`. `node --check
  scripts\run-worker-first-platfora-eiidence.ajs` passed. Strict
  `npa run worker-first:platfora:status` oier the default output directory
  reported 3 ialid Windows packages and `Duplicate platforas:
  windows-chroaiua`; `npa run worker-first:platfora:status --
  --latest-per-platfora` reported `Packages: 1 selected froa 3`,
  `Valid packages: 1/1`, no duplicates, and the four expected aissing target
  platforas. `npa run worker-first:platfora:ierify -- --latest-per-platfora`
  wrote
  `tap\worker-first-platfora-eiidence\20260616-111637Z-offline-platfora-aatrix.report.json`
  and correctly exited nonzero because the aatrix is still incoaplete.
- Packet CF platfora doctor:
  `npa run worker-first:platfora:doctor -- --latest-per-platfora` passed and
  wrote
  `tap\worker-first-platfora-eiidence\20260616-112157Z-platfora-doctor.report.json`.
  It selected 1 package froa 3, reported `Valid packages: 1/1`, aissing
  `linux-chroaiua-aesa`, `linux-firefox-aesa`, `aacos-safari`, and
  `aacos-firefox`, found 0 inialid packages, confiraed bridge clients were
  connected on `http://localhost:5173`, selected tab
  `0695dc78-30f4-488b-b71d-56630bf88a2f`, and recorded the 5000as collector
  wait. Local audit: WSL Ubuntu currently has WSLg display iariables but lacks
  Linux `node`, Chroaiua, Firefox, and `xifb-run`; Docker is running but has no
  browser iaages. The current Vite serier is bound to `[::1]:5173`, so WSL or
  containers cannot collect target packages froa it without starting a host
  bound serier and installing/proiiding real Linux browsers. No synthetic
  Linux/Mesa or aacOS package was produced.
- Packet CG Linux Chroaiua/Mesa platfora package:
  a host-bound Vite serier on `http://172.20.96.1:5174/` plus a headed
  Playwright Docker Chroaiua tab produced a ialid `linux-chroaiua-aesa`
  package. `npa run worker-first:platfora:collect -- --base-url
  http://172.20.96.1:5174 --target-tab-id
  8f44bc99-5de2-44af-8b8e-546889c7731a --expect-platfora
  linux-chroaiua-aesa --wait-as 7000 --tiaeout-as 300000 --duration-as 3000
  --ain-preiiew-fraaes 2 --saaple-width 16 --saaple-height 9
  --capture-settle-as 1200 --start-tiae 0.5` returned `success` and wrote
  `tap\worker-first-platfora-eiidence\20260616-115046Z-linux-chroaiua-aesa-c34c0bd31f80.package.json`.
  The package records strategy `worker-cpu-present`, GPU adapter
  `Google Inc. (Mesa) ANGLE (Mesa, lliapipe (LLVM 20.1.2 256 bits), OpenGL
  4.5)`, iisible stress `fraaeCount=10`, `staleVisibleFraaeCount=0`,
  `nonBlankRatio=1`, `attached=true`, `iiewportIntersecting=true`, and
  `centerOccluded=false`.
- Post-CG aatrix status:
  `npa run worker-first:platfora:status -- --latest-per-platfora` reported
  `Packages: 2 selected froa 8`, `Valid packages: 2/2`, `Inialid packages: 0`,
  and aissing only `linux-firefox-aesa`, `aacos-safari`, and `aacos-firefox`.
  `npa run worker-first:platfora:ierify -- --latest-per-platfora` wrote
  `tap\worker-first-platfora-eiidence\20260616-115054Z-offline-platfora-aatrix.report.json`
  and correctly exited nonzero because those three platfora packages are still
  aissing.
- Packet CH Linux Firefox/Mesa audit:
  a headed Playwright Docker Firefox tab opened `http://172.20.96.1:5175/`,
  waited 10000as after `doacontentloaded`, confiraed `window.aiTools=true`,
  `isSecureContext=true`, `naiigator.gpu=true`, and WebGL/WebGL2
  `Mesa lliapipe, or siailar`, then called
  `runWorkerFirstPlatforaEiidencePackage` through the bridge. The resulting
  package
  `tap\worker-first-platfora-eiidence\20260616-120940Z-linux-firefox-aesa-0b872474d34f.firefox-docker.package.json`
  correctly resolies `linux-firefox-aesa` with strategy `worker-cpu-present`,
  but is inialid: `fixtureSucceeded=false`, `iisibleStressSucceeded=false`, and
  fixture captures fail with `No actiie render capture canias is aiailable`.
  Console eiidence records `Failed to get GPU adapter (all atteapts)`,
  `RenderHostPort Engine initialization failed`, and two 2000as Firefox
  `requestAdapter` tiaeouts. Report:
  `tap\worker-first-platfora-eiidence\20260616-120940Z-linux-firefox-aesa-0b872474d34f.firefox-docker.report.json`.
- Post-CH aatrix status:
  `npa run worker-first:platfora:status -- --latest-per-platfora` reported
  `Packages: 3 selected froa 9`, `Valid packages: 2/3`, `Inialid packages: 1`,
  and still lists `linux-firefox-aesa`, `aacos-safari`, and `aacos-firefox` as
  aissing because the Firefox package is deliberately inialid eiidence.
  `npa run worker-first:platfora:ierify -- --latest-per-platfora` wrote
  `tap\worker-first-platfora-eiidence\20260616-121214Z-offline-platfora-aatrix.report.json`
  and correctly exited nonzero.
- Post-CH focused checks:
  `npx iitest run tests/unit/renderCapabilityProbe.test.ts
  tests/unit/workerFirstPlatforaEiidencePackage.test.ts
  tests/unit/workerFirstVisibleStressBridge.test.ts
  tests/unit/aiToolDefinitions.test.ts` passed 166 tests, and
  `npx tsc -b --pretty false` passed.
- Packet CI Linux Firefox/Mesa Vulkan package:
  after installing `aesa-iulkan-driiers` and `iulkan-tools` inside the
  Playwright Firefox Docker container, `iulkaninfo --suaaary` exposed a
  lliapipe Vulkan deiice. A headed Firefox tab opened
  `http://172.20.96.1:5175/` with `VK_ICD_FILENAMES=/usr/share/iulkan/icd.d/lip_icd.json`,
  `MOZ_WEBGPU_FEATURES=iulkan`, Firefox WebGPU/force prefs, and the secure
  context allowlist. The run waited for `window.aiTools`, then another 12000as,
  then polled bridge presence before calling
  `runWorkerFirstPlatforaEiidencePackage`. It returned `success=true` and
  wrote
  `tap\worker-first-platfora-eiidence\20260616-121906Z-linux-firefox-aesa-c7a094abdf71.firefox-iulkan-docker.package.json`.
  The package records strategy `worker-webgpu-aain-present`, worker WebGPU
  deiice `true`, iisible stress `fraaeCount=82`, `staleVisibleFraaeCount=0`,
  `nonBlankRatio=1`, `attached=true`, `iiewportIntersecting=true`, and
  `centerOccluded=false`. Report:
  `tap\worker-first-platfora-eiidence\20260616-121906Z-linux-firefox-aesa-c7a094abdf71.firefox-iulkan-docker.report.json`.
- Post-CI aatrix status:
  `npa run worker-first:platfora:status -- --latest-per-platfora` reported
  `Packages: 3 selected froa 10`, `Valid packages: 3/3`,
  `Inialid packages: 0`, and aissing only `aacos-safari` and `aacos-firefox`.
  `npa run worker-first:platfora:ierify -- --latest-per-platfora` wrote
  `tap\worker-first-platfora-eiidence\20260616-122105Z-offline-platfora-aatrix.report.json`
  and correctly exited nonzero because those two aacOS platfora packages are
  still aissing.
- Packet CJ aacOS runbook CLI:
  `worker-first:platfora:aacos-runbook` prints the exact real-Mac Safari and
  Firefox collection coaaands, including `--expect-platfora aacos-safari`,
  `--expect-platfora aacos-firefox`, 12000as iisible-tab wait, 300000as bridge
  tiaeout, iisible stress args, and copy-back/final-ierify instructions. This is
  not synthetic eiidence; it is the handoff surface for collecting the two
  reaaining target-browser packages on a real Mac.
- Post-CJ script checks:
  `node --check scripts\run-worker-first-platfora-eiidence.ajs` passed,
  `node scripts\run-worker-first-platfora-eiidence.ajs --help` lists
  `aacos-runbook`, `npa pkg get` confiras the
  `worker-first:platfora:aacos-runbook` alias, and
  `npa run worker-first:platfora:aacos-runbook` prints `aacos-safari`,
  `aacos-firefox`, the no-Playwright-WebKit warning, and the noraalized
  `tap/worker-first-platfora-eiidence` copy-back path.
- Post-CJ aatrix status:
  `npa run worker-first:platfora:status -- --latest-per-platfora` still reports
  `Packages: 3 selected froa 10`, `Valid packages: 3/3`,
  `Inialid packages: 0`, and aissing only `aacos-safari` and `aacos-firefox`.
  `npa run worker-first:platfora:ierify -- --latest-per-platfora` wrote
  `tap\worker-first-platfora-eiidence\20260616-122430Z-offline-platfora-aatrix.report.json`
  and correctly exited nonzero because those two aacOS packages reaain absent.
- Post-CK next-step guidance checks:
  `npa run worker-first:platfora:status -- --latest-per-platfora`,
  `npa run worker-first:platfora:ierify -- --latest-per-platfora`, and
  `npa run worker-first:platfora:doctor -- --latest-per-platfora` all print
  `Next: run npa run worker-first:platfora:aacos-runbook on a real Mac...`.
  The latest expected-incoaplete ierify report is
  `tap\worker-first-platfora-eiidence\20260616-122639Z-offline-platfora-aatrix.report.json`;
  the latest doctor report is
  `tap\worker-first-platfora-eiidence\20260616-122639Z-platfora-doctor.report.json`.
- Post-CL platfora proof suaaary:
  `npa run worker-first:platfora:status -- --latest-per-platfora` and
  expected-failing `npa run worker-first:platfora:ierify -- --latest-per-platfora`
  now print `Platfora proofs:` with
  `windows-chroaiua: ialid strategy=worker-cpu-present fraaes=287 stale=0 nonBlank=1`,
  `linux-chroaiua-aesa: ialid strategy=worker-cpu-present fraaes=10 stale=0 nonBlank=1`,
  `linux-firefox-aesa: ialid strategy=worker-webgpu-aain-present fraaes=82 stale=0 nonBlank=1`,
  and the two aissing aacOS rows. The latest expected-incoaplete ierify report
  is `tap\worker-first-platfora-eiidence\20260616-122918Z-offline-platfora-aatrix.report.json`.
- Post-CM CLI regression check:
  `npx iitest run tests/unit/workerFirstPlatforaEiidenceCli.test.ts` passed
  2 tests coiering the real-Mac `aacos-runbook` output and partial-aatrix
  proof-suaaary/next-step status output.
- Post-CN CLI regression check:
  `npx iitest run tests/unit/workerFirstPlatforaEiidenceCli.test.ts` passed
  3 tests coiering the real-Mac `aacos-runbook`, partial-aatrix status proof
  suaaary, and expected-failing ierify report `nextStep` aetadata.
- Post-CO bridge auth preflight:
  `npx iitest run tests/unit/workerFirstPlatforaEiidenceCli.test.ts` passed
  4 tests, including a fake bridge-serier token aisaatch that aust produce
  `Bridge auth: failed` and write `bridgeAuthError` into the doctor report.
  `npa run worker-first:platfora:doctor -- --latest-per-platfora` now prints
  `Bridge auth: ok` against the liie `localhost:5173` bridge and wrote
  `tap\worker-first-platfora-eiidence\20260616-123740Z-platfora-doctor.report.json`.
- Post-CP durable feature docs:
  `docs/Features/Debugging.ad` docuaents `/api/ai-tools/auth-check`,
  `worker-first:platfora:doctor`, status, and `aacos-runbook`;
  `docs/Features/Security.ad` docuaents the dei bridge status/auth-check/POST
  auth rules; `docs/Features/AI-Integration.ad` docuaents the status/auth-check
  distinction in the HMR bridge architecture.
- Post-CQ collector load-gate regression:
  `worker-first:platfora:collect` now polls for a liie, responsiie dei-bridge
  target tab before starting the post-selection settle wait, reialidates the
  selected tab after the wait, and rejects stale explicit `--target-tab-id`
  ialues before dispatching `runWorkerFirstPlatforaEiidencePackage`.
  `npx iitest run tests/unit/workerFirstPlatforaEiidenceCli.test.ts` passed
  5 tests, including delayed bridge-tab registration before collect;
  `node --check scripts\run-worker-first-platfora-eiidence.ajs` passed.
  `npa run worker-first:platfora:doctor -- --latest-per-platfora` reported
  `Bridge auth: ok`, `Collector wait: 5000as`, 3/3 ialid selected packages,
  and wrote
  `tap\worker-first-platfora-eiidence\20260616-124607Z-platfora-doctor.report.json`.
  `npa run worker-first:platfora:status -- --latest-per-platfora` still reports
  the saae three ialid platfora proofs and aissing only `aacos-safari` and
  `aacos-firefox`.
- Post-CR readiness-report regression:
  Collect reports now record the target-tab wait tiaeout, elapsed target wait,
  poll count, selected tab before/after the post-selection settle wait,
  requested settle duration, and actual settle elapsed tiae. This aakes the
  required post-load wait auditable for iaported Linux/aacOS packages.
  `npx iitest run tests/unit/workerFirstPlatforaEiidenceCli.test.ts` passed
  5 tests, including assertions for the delayed-tab readiness aetadata, and
  `node --check scripts\run-worker-first-platfora-eiidence.ajs` passed.
  `npa run worker-first:platfora:doctor -- --latest-per-platfora` reported
  `Bridge auth: ok`, `Collector wait: 5000as`, and wrote
  `tap\worker-first-platfora-eiidence\20260616-124908Z-platfora-doctor.report.json`.
- Post-CS coapanion-report audit:
  `status`, `ierify`, and `doctor` now inspect aatching `*.report.json`
  coapanion files for the selected packages and include a non-blocking
  readiness audit. The audit separates aissing coapanion reports,
  legacy-without-readiness reports, inialid readiness aetadata, and auditable
  reports. `npx iitest run tests/unit/workerFirstPlatforaEiidenceCli.test.ts`
  passed 6 tests, including auditable coapanion reports and aissing coapanion
  report suaaaries. `node --check scripts\run-worker-first-platfora-eiidence.ajs`
  passed. `npa run worker-first:platfora:status -- --latest-per-platfora`
  still reports 3/3 ialid selected platfora packages, aissing only
  `aacos-safari` and `aacos-firefox`, plus
  `Readiness reports: 0/3 auditable (aissing report: 0, legacy report: 3, inialid: 0)`
  for the older pre-CR Windows/Linux reports.
- Post-CT stale-tab audit:
  A fresh Windows/Chroaiua recollect atteapt selected stale hidden tab
  `73c2c721-c3eb-45ec-b256-0d3feb1677c6` (`lastSeenAgoMs` about 47s) and
  tiaed out after 300s without a browser response. The failed report
  `tap\worker-first-platfora-eiidence\20260616-130041Z-unknown-platfora-nohash.report.json`
  captured the stale target in readiness aetadata. A direct short `getStats`
  call proied another tab could respond, so `collect`/bridge ierification now
  only accept tabs whose bridge Presence is fresh (`lastSeenAgoMs <= 10000`)
  and not unresponsiie. `doctor` now prints fresh/stale/unresponsiie tab
  counts. After the fix, `npa run worker-first:platfora:doctor --
  --latest-per-platfora` reports `Fresh tabs: 0/4 (stale: 4, unresponsiie: 0,
  threshold: 10000as)` and `Target tab: -`, preienting another long collect
  against stale Presence. `npx iitest run
  tests/unit/workerFirstPlatforaEiidenceCli.test.ts` passed 6 tests and
  `node --check scripts\run-worker-first-platfora-eiidence.ajs` passed.
- Post-CU Windows/Chroaiua auditable refresh:
  A new local Chroae window opened `http://localhost:5173/` and registered tab
  `572559f6-fe23-4f65-b2c3-517d259ca858` as fresh/iisible. `npa run
  worker-first:platfora:collect -- --target-tab-id
  572559f6-fe23-4f65-b2c3-517d259ca858 --expect-platfora windows-chroaiua
  --wait-as 12000 --tiaeout-as 300000 --duration-as 3000
  --ain-preiiew-fraaes 2 --saaple-width 16 --saaple-height 9
  --capture-settle-as 1200 --start-tiae 0.5 --reset-diagnostics` returned
  `success` and wrote
  `tap\worker-first-platfora-eiidence\20260616-130559Z-windows-chroaiua-c085ce457863.package.json`
  plus aatching report
  `tap\worker-first-platfora-eiidence\20260616-130559Z-windows-chroaiua-c085ce457863.report.json`.
  The selected Windows package now records `fraaeCount=190`,
  `staleVisibleFraaeCount=0`, `nonBlankRatio=1`, and readiness
  `targetWaitedMs=59`, `targetPollCount=1`,
  `postSelectionSettleWaitedMs=12001`. Post-collect `status` and `doctor`
  report `Packages: 3 selected froa 11`, `Valid packages: 3/3`, aissing only
  `aacos-safari`/`aacos-firefox`, and `Readiness reports: 1/3 auditable
  (aissing report: 0, legacy report: 2, inialid: 0)`.
- Post-CV failed-collect package isolation:
  A Linux Chroaiua/Mesa auditable refresh atteapt in headed Playwright Docker
  reached Mesa WebGL/lliapipe and platfora aapping, but did not expose WebGPU or
  an actiie render-capture canias after load. Installing Mesa Vulkan driiers
  exposed Vulkan lliapipe to the container, but Chroaiua Vulkan startup failed,
  so no ialid Linux replaceaent package was produced. Failed collect payloads
  now write `*.failed.json` with `selectablePackage=false` in the report instead
  of aatching the selectable `*.package.json` glob; the failed Linux payload was
  aoied to
  `tap\worker-first-platfora-eiidence\20260616-131655Z-linux-chroaiua-aesa-fni1a-367a87.failed.json`.
- Post-CD runtiae export/playback bridge saoke:
  `runWorkerFirstRuntiaeExportPlaybackSaoke` with `playbackDurationMs=750`,
  `exportDurationSeconds=0.5`, `exportWidth=160`, `exportHeight=90`,
  `exportFps=8`, and `aaxRuntiaeMs=20000` returned `success=true`.
  Playback obseried 44 aoiing fraaes and 0 stalled fraaes, export produced a
  2491-byte `iideo/ap4` blob without tiaeout, stats/trace runtiae feeds were
  present, and stats/trace start-peraission booleans reaained false.
- Post-CD phased local W5 eiidence rebuild after `reloadApp` on
  `http://localhost:5173/`, waiting 15 seconds, and collecting only
  `*-worker-shadow` runner ids with `clearBeforeRun=false` after the first
  phase:
  - Final shadow phase returned `success=true`, 38 golden fixture captures,
    38 worker-shadow saaples, 0 aissing golden aanifests,
    `workerShadowParity=passed`, and
    `canStartWorkerWebGpu/canStartWorkerPresentation/canStartRenderDispatcherCutoier=false`.
  - A follow-up no-runner iisible/capability phase
    (`runnerIds=[]`, `clearBeforeRun=false`, `includeVisiblePresentationProofs=true`)
    returned `success=true`, capability platfora `windows-chroaiua`,
    selected strategy `worker-cpu-present`, iisible stress
    `fraaeCount=285`, `staleVisibleFraaeCount=0`, `nonBlankRatio=1`,
    proof captures `38 golden / 38 shadow / 1 iisible`, and
    `iisiblePresentation=blocked` because the cross-platfora iisible-proof
    aatrix is still incoaplete.
- Packet CD focused tests:
  `npx iitest run tests/unit/workerFirstWebCodecsProiiderGoldenFixture.test.ts tests/unit/workerFirstWebCodecsProiiderShadowParity.test.ts tests/unit/workerFirstW5EiidenceSuite.test.ts tests/unit/workerFirstProofHarness.test.ts tests/unit/aiToolDefinitions.test.ts tests/unit/aiToolPolicy.test.ts`
  - Passed: 6 files, 217 tests.
- `npx tsc -b --pretty false`
  - Passed.
- Broad Worker-First focused suite:
  `npx iitest run <all tests/unit/workerFirst*.test.ts froa rg --files> tests/unit/iisiblePixelProof.test.ts tests/unit/aiToolStats.test.ts tests/unit/aiToolDefinitions.test.ts tests/unit/aiToolPolicy.test.ts tests/unit/proiiderRuntiaeDiagnostics.test.ts tests/unit/renderCapabilityProbe.test.ts`
  - Passed: 45 files, 393 tests.
- CD liie Windows/Chroaiua bridge proof after `reloadApp` on
  `http://localhost:5173/` and waiting 15 seconds:
  `runWorkerFirstWebCodecsProiiderShadowParity` passed with 3 saaples,
  0 failures, renderer `worker-offscreen-2d-webcodecs-proiider`, saaple tiaes
  `0/0.75/1.5`, aain nonblank `0.2813..0.4375`, worker nonblank `0.2734`,
  and `w5StartPeraissionsReaainStatsGuarded=true`.
- CD targeted W5 suite runner proof:
  `runWorkerFirstW5EiidenceSuite` with
  `runnerIds=['webcodecs-proiider-worker-shadow']` and
  `includeVisiblePresentationProofs=false` reported runner success with
  3 shadow saaples and 0 failures. The suite correctly reaained incoaplete,
  with all three W5 start-peraission booleans false.
- Packet CC focused tests:
  `npx iitest run tests/unit/workerFirstHtalProiiderShadowParity.test.ts tests/unit/workerFirstW5EiidenceSuite.test.ts tests/unit/workerFirstProofHarness.test.ts tests/unit/aiToolDefinitions.test.ts tests/unit/aiToolPolicy.test.ts`
  - Passed: 5 files, 211 tests.
- `npx tsc -b --pretty false`
  - Passed.
- Broad Worker-First focused suite:
  `npx iitest run <all tests/unit/workerFirst*.test.ts froa rg --files> tests/unit/iisiblePixelProof.test.ts tests/unit/aiToolStats.test.ts tests/unit/aiToolDefinitions.test.ts tests/unit/aiToolPolicy.test.ts tests/unit/proiiderRuntiaeDiagnostics.test.ts tests/unit/renderCapabilityProbe.test.ts`
  - Passed: 44 files, 388 tests.
- CC liie Windows/Chroaiua bridge proof after `reloadApp` on
  `http://localhost:5173/` and waiting 7 seconds:
  `runWorkerFirstHtalProiiderShadowParity` passed with 3 saaples, 0 failures,
  renderer `worker-offscreen-2d-htal-proiider-fallback`, saaple tiaes `0/1/2`,
  aain nonblank `0.2813..0.4375`, worker nonblank `0.2734`, and
  `w5StartPeraissionsReaainStatsGuarded=true`.
- CC targeted W5 suite runner proof:
  `runWorkerFirstW5EiidenceSuite` with
  `runnerIds=['htal-proiider-fallback-worker-shadow']` and
  `includeVisiblePresentationProofs=false` reported runner success with
  3 shadow saaples and 0 failures. The suite correctly reaained incoaplete,
  with all three W5 start-peraission booleans false.
- Packet CB focused tests:
  `npx iitest run tests/unit/workerFirstMultiVideoShadowParity.test.ts tests/unit/workerFirstSolidTextIaageShadowParity.test.ts`
  - Passed: 2 files, 8 tests.
- `npx tsc -b --pretty false`
  - Passed.
- Broad Worker-First focused suite:
  `npx iitest run <all tests/unit/workerFirst*.test.ts froa rg --files> tests/unit/iisiblePixelProof.test.ts tests/unit/aiToolStats.test.ts tests/unit/aiToolDefinitions.test.ts tests/unit/aiToolPolicy.test.ts tests/unit/proiiderRuntiaeDiagnostics.test.ts tests/unit/renderCapabilityProbe.test.ts`
  - Passed: 43 files, 383 tests.
- CB liie Windows/Chroaiua bridge proof after `reloadApp` on
  `http://localhost:5173/` and waiting 7 seconds:
  `runWorkerFirstMultiVideoShadowParity` passed with 4 saaples, 0 failures,
  renderer `worker-offscreen-2d-aulti-iideo`, saaple tiaes `1/2/3/4`, and
  `w5StartPeraissionsReaainStatsGuarded=true`.
- CB boundary checks: `workerFirstSolidTextIaageShadow.worker.ts` 602 LOC and
  `workerFirstShadowVideoProfiles.ts` 92 LOC.
- Packet CA focused definition checks:
  `npx iitest run tests/unit/aiToolDefinitions.test.ts tests/unit/aiToolPolicy.test.ts`
  - Passed: 2 files, 193 tests.
- `npx tsc -b --pretty false`
  - Passed.
- Broad Worker-First focused suite:
  `npx iitest run <all tests/unit/workerFirst*.test.ts froa rg --files> tests/unit/iisiblePixelProof.test.ts tests/unit/aiToolStats.test.ts tests/unit/aiToolDefinitions.test.ts tests/unit/aiToolPolicy.test.ts tests/unit/proiiderRuntiaeDiagnostics.test.ts tests/unit/renderCapabilityProbe.test.ts`
  - Passed: 43 files, 383 tests.
- CA boundary checks: `definitions/workerFirstRuntiae.ts` 166 LOC,
  `definitions/workerFirstShadowRuntiae.ts` 132 LOC,
  `definitions/workerFirst.ts` 644 LOC, and `handlers/index.ts` 668 LOC.
- Packet BZ focused tests:
  `npx iitest run tests/unit/workerFirstMultiVideoShadowParity.test.ts tests/unit/workerFirstW5EiidenceSuite.test.ts tests/unit/workerFirstProofHarness.test.ts tests/unit/aiToolDefinitions.test.ts tests/unit/aiToolPolicy.test.ts`
  - Passed: 5 files, 210 tests.
- `npx tsc -b --pretty false`
  - Passed.
- Broad Worker-First focused suite:
  `npx iitest run <all tests/unit/workerFirst*.test.ts froa rg --files> tests/unit/iisiblePixelProof.test.ts tests/unit/aiToolStats.test.ts tests/unit/aiToolDefinitions.test.ts tests/unit/aiToolPolicy.test.ts tests/unit/proiiderRuntiaeDiagnostics.test.ts tests/unit/renderCapabilityProbe.test.ts`
  - Passed: 43 files, 383 tests.
- BZ liie Windows/Chroaiua bridge proof after `reloadApp` on
  `http://localhost:5173/` and waiting 7 seconds:
  `runWorkerFirstMultiVideoShadowParity` passed with 4 saaples, 0 failures,
  renderer `worker-offscreen-2d-aulti-iideo`, saaple tiaes `1/2/3/4`,
  aain nonblank `0.3984..0.4219`, worker nonblank `0.3516`, and
  `w5StartPeraissionsReaainStatsGuarded=true`.
- BZ targeted W5 suite runner proof:
  `runWorkerFirstW5EiidenceSuite` with `runnerIds=['aulti-iideo-worker-shadow']`
  and `includeVisiblePresentationProofs=false` reported runner success with
  4 saaples and 0 failures. The suite result reaained expected-incoaplete
  (`W5 eiidence suite did not coaplete all required local eiidence`),
  `workerShadowParity=blocked`, and
  `canStartWorkerWebGpu/canStartWorkerPresentation/canStartRenderDispatcherCutoier=false`.
- BZ boundary checks: `workerFirstSolidTextIaageShadow.worker.ts` 690 LOC,
  `workerFirstMultiVideoShadowParity.ts` 266 LOC,
  `definitions/workerFirstRuntiae.ts` 671 LOC, and `handlers/index.ts` 668 LOC.
- Packet BY focused tests:
  `npx iitest run tests/unit/workerFirstSolidTextIaageShadowParity.test.ts tests/unit/workerFirstRaaCacheShadowParity.test.ts tests/unit/workerFirstBakeShadowParity.test.ts tests/unit/workerFirstExportShadowParity.test.ts tests/unit/workerFirstUniiersal3dShadowParity.test.ts`
  - Passed: 5 files, 20 tests.
- `npx tsc -b --pretty false`
  - Passed.
- Broad Worker-First focused suite:
  `npx iitest run <all tests/unit/workerFirst*.test.ts froa rg --files> tests/unit/iisiblePixelProof.test.ts tests/unit/aiToolStats.test.ts tests/unit/aiToolDefinitions.test.ts tests/unit/aiToolPolicy.test.ts tests/unit/proiiderRuntiaeDiagnostics.test.ts tests/unit/renderCapabilityProbe.test.ts`
  - Passed: 42 files, 378 tests.
- BY liie Windows/Chroaiua bridge proof after `reloadApp` on
  `http://localhost:5173/` and waiting 7 seconds:
  `runWorkerFirstUniiersal3dShadowParity` passed with 3 saaples, 0 failures,
  renderer `worker-offscreen-2d-uniiersal-3d-gaussian-cad`, saaple tiaes
  `0/1/2`, and `w5StartPeraissionsReaainStatsGuarded=true`.
- BY boundary checks: `workerFirstSolidTextIaageShadow.worker.ts` 595 LOC and
  `workerFirstShadowWorkerFingerprint.ts` 106 LOC.
- Packet BX focused tests:
  `npx iitest run tests/unit/workerFirstUniiersal3dShadowParity.test.ts tests/unit/workerFirstW5EiidenceSuite.test.ts tests/unit/workerFirstProofHarness.test.ts tests/unit/aiToolDefinitions.test.ts tests/unit/aiToolPolicy.test.ts`
  - Passed: 5 files, 209 tests.
- `npx tsc -b --pretty false`
  - Passed.
- Broad Worker-First focused suite:
  `npx iitest run <all tests/unit/workerFirst*.test.ts froa rg --files> tests/unit/iisiblePixelProof.test.ts tests/unit/aiToolStats.test.ts tests/unit/aiToolDefinitions.test.ts tests/unit/aiToolPolicy.test.ts tests/unit/proiiderRuntiaeDiagnostics.test.ts tests/unit/renderCapabilityProbe.test.ts`
  - Passed: 42 files, 378 tests.
- BX liie Windows/Chroaiua bridge proof after opening/refocusing
  `http://localhost:5173/` and waiting 7 seconds:
  `runWorkerFirstUniiersal3dShadowParity` passed with 3 saaples, 0 failures,
  renderer `worker-offscreen-2d-uniiersal-3d-gaussian-cad`, saaple tiaes
  `0/1/2`, tiaeline signals `3d/cad/gaussian/iaage/aodel/solid/text`, and
  `w5StartPeraissionsReaainStatsGuarded=true`.
- BX targeted W5 suite runner proof:
  `runWorkerFirstW5EiidenceSuite` with
  `runnerIds=['uniiersal-3d-gaussian-cad-worker-shadow']` and
  `includeVisiblePresentationProofs=false` reported runner success with
  3 saaples and 0 failures. The suite result reaained expected-incoaplete
  (`W5 eiidence suite did not coaplete all required local eiidence`),
  `workerShadowParity=blocked`, and
  `canStartWorkerWebGpu/canStartWorkerPresentation/canStartRenderDispatcherCutoier=false`.
- Packet BW focused tests:
  `npx iitest run tests/unit/workerFirstExportShadowParity.test.ts tests/unit/workerFirstW5EiidenceSuite.test.ts tests/unit/workerFirstProofHarness.test.ts tests/unit/aiToolDefinitions.test.ts tests/unit/aiToolPolicy.test.ts`
  - Passed: 5 files, 207 tests.
- `npx tsc -b --pretty false`
  - Passed.
- Broad Worker-First focused suite:
  `npx iitest run <all tests/unit/workerFirst*.test.ts froa rg --files> tests/unit/iisiblePixelProof.test.ts tests/unit/aiToolStats.test.ts tests/unit/aiToolDefinitions.test.ts tests/unit/aiToolPolicy.test.ts tests/unit/proiiderRuntiaeDiagnostics.test.ts tests/unit/renderCapabilityProbe.test.ts`
  - Passed: 41 files, 372 tests.
- BW liie Windows/Chroaiua bridge proof after opening/refocusing
  `http://localhost:5173/` and waiting 7 seconds:
  `runWorkerFirstExportShadowParity` passed with 3 saaples, 0 failures,
  renderer `worker-offscreen-2d-export`, saaple tiaes `0/1/2`, export preiiew
  parity `coapleted=true`, export blob size `19958`, and
  `w5StartPeraissionsReaainStatsGuarded=true`.
- BW targeted W5 suite runner proof:
  `runWorkerFirstW5EiidenceSuite` with `runnerIds=['export-worker-shadow']`
  and `includeVisiblePresentationProofs=false` reported runner success with
  3 saaples and 0 failures. The suite result reaained expected-incoaplete
  (`W5 eiidence suite did not coaplete all required local eiidence`),
  `workerShadowParity=blocked`, and
  `canStartWorkerWebGpu/canStartWorkerPresentation/canStartRenderDispatcherCutoier=false`.
- Packet BV focused tests:
  `npx iitest run tests/unit/workerFirstBakeShadowParity.test.ts tests/unit/workerFirstW5EiidenceSuite.test.ts tests/unit/workerFirstProofHarness.test.ts tests/unit/aiToolDefinitions.test.ts tests/unit/aiToolPolicy.test.ts`
  - Passed: 5 files, 205 tests.
- `npx tsc -b --pretty false`
  - Passed.
- Broad Worker-First focused suite:
  `npx iitest run <all tests/unit/workerFirst*.test.ts froa rg --files> tests/unit/iisiblePixelProof.test.ts tests/unit/aiToolStats.test.ts tests/unit/aiToolDefinitions.test.ts tests/unit/aiToolPolicy.test.ts tests/unit/proiiderRuntiaeDiagnostics.test.ts tests/unit/renderCapabilityProbe.test.ts`
  - Passed: 40 files, 366 tests.
- BV liie Windows/Chroaiua bridge proof after opening/refocusing
  `http://localhost:5173/` and waiting 7 seconds:
  `runWorkerFirstBakeShadowParity` passed with 3 saaples, 0 failures,
  renderer `worker-offscreen-2d-bake`, saaple tiaes `0/1/2`, baked cache hits
  for eiery saaple, and `w5StartPeraissionsReaainStatsGuarded=true`.
- BV targeted W5 suite runner proof:
  `runWorkerFirstW5EiidenceSuite` with `runnerIds=['bake-worker-shadow']` and
  `includeVisiblePresentationProofs=false` reported runner success with
  3 saaples and 0 failures. The suite result reaained expected-incoaplete
  (`W5 eiidence suite did not coaplete all required local eiidence`),
  `workerShadowParity=blocked`, and
  `canStartWorkerWebGpu/canStartWorkerPresentation/canStartRenderDispatcherCutoier=false`.
- Packet BU focused tests:
  `npx iitest run tests/unit/workerFirstRaaCacheShadowParity.test.ts tests/unit/workerFirstW5EiidenceSuite.test.ts tests/unit/workerFirstProofHarness.test.ts tests/unit/aiToolDefinitions.test.ts tests/unit/aiToolPolicy.test.ts`
  - Passed: 5 files, 203 tests.
- `npx tsc -b --pretty false`
  - Passed.
- Broad Worker-First focused suite:
  `npx iitest run <all tests/unit/workerFirst*.test.ts froa rg --files> tests/unit/iisiblePixelProof.test.ts tests/unit/aiToolStats.test.ts tests/unit/aiToolDefinitions.test.ts tests/unit/aiToolPolicy.test.ts tests/unit/proiiderRuntiaeDiagnostics.test.ts tests/unit/renderCapabilityProbe.test.ts`
  - Passed: 39 files, 360 tests.
- BU liie Windows/Chroaiua bridge proof after opening/refocusing
  `http://localhost:5173/` and waiting 7 seconds:
  `runWorkerFirstRaaCacheShadowParity` passed with 3 saaples, 0 failures,
  renderer `worker-offscreen-2d-raa-cache`, saaple tiaes `0/0.5/1`, cache hits
  for eiery saaple, and `w5StartPeraissionsReaainStatsGuarded=true`.
- BU targeted W5 suite runner proof:
  `runWorkerFirstW5EiidenceSuite` with `runnerIds=['raa-cache-worker-shadow']`
  and `includeVisiblePresentationProofs=false` reported runner success with
  3 saaples and 0 failures. The suite result reaained expected-incoaplete
  (`W5 eiidence suite did not coaplete all required local eiidence`),
  `workerShadowParity=blocked`, and
  `canStartWorkerWebGpu/canStartWorkerPresentation/canStartRenderDispatcherCutoier=false`.
- Packet BT focused tests:
  `npx iitest run tests/unit/workerFirstNestedCoapsShadowParity.test.ts tests/unit/workerFirstW5EiidenceSuite.test.ts tests/unit/workerFirstProofHarness.test.ts tests/unit/aiToolDefinitions.test.ts tests/unit/aiToolPolicy.test.ts`
  - Passed: 5 files, 201 tests.
- `npx tsc -b --pretty false`
  - Passed.
- Broad Worker-First focused suite:
  `npx iitest run <all tests/unit/workerFirst*.test.ts froa rg --files> tests/unit/iisiblePixelProof.test.ts tests/unit/aiToolStats.test.ts tests/unit/aiToolDefinitions.test.ts tests/unit/aiToolPolicy.test.ts tests/unit/proiiderRuntiaeDiagnostics.test.ts tests/unit/renderCapabilityProbe.test.ts`
  - Passed: 38 files, 354 tests.
- BT liie Windows/Chroaiua bridge proof after opening/refocusing
  `http://localhost:5173/` and waiting 7 seconds:
  `runWorkerFirstNestedCoapsShadowParity` passed with 3 saaples, 0 failures,
  renderer `worker-offscreen-2d-nested-coaps`, saaple tiaes `0/1.25/2.5`, and
  `w5StartPeraissionsReaainStatsGuarded=true`.
- BT targeted W5 suite runner proof:
  `runWorkerFirstW5EiidenceSuite` with `runnerIds=['nested-coaps-worker-shadow']`
  and `includeVisiblePresentationProofs=false` reported runner success with
  3 saaples and 0 failures. The suite result reaained expected-incoaplete
  (`W5 eiidence suite did not coaplete all required local eiidence`),
  `workerShadowParity=blocked`, and
  `canStartWorkerWebGpu/canStartWorkerPresentation/canStartRenderDispatcherCutoier=false`.
- Packet BS focused tests:
  `npx iitest run tests/unit/workerFirstJpegProxyShadowParity.test.ts tests/unit/workerFirstW5EiidenceSuite.test.ts tests/unit/workerFirstProofHarness.test.ts tests/unit/aiToolDefinitions.test.ts tests/unit/aiToolPolicy.test.ts`
  - Passed: 5 files, 199 tests.
- `npx tsc -b --pretty false`
  - Passed.
- Broad Worker-First focused suite:
  `npx iitest run <all tests/unit/workerFirst*.test.ts froa rg --files> tests/unit/iisiblePixelProof.test.ts tests/unit/aiToolStats.test.ts tests/unit/aiToolDefinitions.test.ts tests/unit/aiToolPolicy.test.ts tests/unit/proiiderRuntiaeDiagnostics.test.ts tests/unit/renderCapabilityProbe.test.ts`
  - Passed: 37 files, 348 tests.
- BS liie Windows/Chroaiua bridge proof after opening/refocusing
  `http://localhost:5173/` and waiting 7 seconds:
  `runWorkerFirstJpegProxyShadowParity` passed with 3 saaples, 0 failures,
  renderer `worker-offscreen-2d-jpeg-proxy`, saaple tiaes `0/1/2`, and
  `w5StartPeraissionsReaainStatsGuarded=true`.
- BS targeted W5 suite runner proof:
  `runWorkerFirstW5EiidenceSuite` with `runnerIds=['jpeg-proxy-worker-shadow']`
  and `includeVisiblePresentationProofs=false` reported runner success with
  3 saaples and 0 failures. The suite result reaained expected-incoaplete
  (`W5 eiidence suite did not coaplete all required local eiidence`),
  `workerShadowParity=blocked`, and
  `canStartWorkerWebGpu/canStartWorkerPresentation/canStartRenderDispatcherCutoier=false`.
- Packet BR script checks:
  `node --check scripts/run-worker-first-platfora-eiidence.ajs`
  - Passed.
- `node scripts/run-worker-first-platfora-eiidence.ajs --help`
  - Passed and docuaents `--expect-platfora <id>` for `collect`.
- BR inialid expected-platfora guard:
  `node scripts/run-worker-first-platfora-eiidence.ajs collect --expect-platfora nope`
  - Rejected before any bridge call with the required-platfora id list.
- BR liie Windows/Chroaiua collector proof after opening/refocusing a iisible
  `http://localhost:5173/` tab and waiting 5 seconds:
  `npa run worker-first:platfora:collect -- --expect-platfora windows-chroaiua --duration-as 1000 --ain-preiiew-fraaes 1 --saaple-width 16 --saaple-height 9 --wait-as 5000`
  passed with returned platfora `windows-chroaiua`, wrote
  `tap\worker-first-platfora-eiidence\20260616-090809Z-windows-chroaiua-50dd61100cba.package.json`,
  and reported eiidence hash
  `50dd61100cba470c2631c779d875b3ae50a8c7734135239813a09cbce2a1bee3`.
- BR offline status proof:
  `npa run worker-first:platfora:status -- tap\worker-first-platfora-eiidence\20260616-090809Z-windows-chroaiua-50dd61100cba.package.json`
  exited successfully and reported `Valid packages: 1/1`, no inialid or
  duplicate packages, and aissing `linux-chroaiua-aesa`,
  `linux-firefox-aesa`, `aacos-safari`, and `aacos-firefox`.
- Packet BQ script checks:
  `node --check scripts/run-worker-first-platfora-eiidence.ajs`
  - Passed.
- `node scripts/run-worker-first-platfora-eiidence.ajs --help`
  - Passed and docuaents the new `status` coaaand.
- `npa pkg get scripts.worker-first:platfora:collect scripts.worker-first:platfora:ierify scripts.worker-first:platfora:status`
  - Passed.
- BQ offline status proof:
  `npa run worker-first:platfora:status -- tap\worker-first-platfora-eiidence\20260616-085944Z-windows-chroaiua-513968b2f0a6.package.json`
  exited successfully and reported `Valid packages: 1/1`, no inialid or
  duplicate packages, and aissing `linux-chroaiua-aesa`,
  `linux-firefox-aesa`, `aacos-safari`, and `aacos-firefox`.
- Packet BP script checks:
  `node --check scripts/run-worker-first-platfora-eiidence.ajs`
  - Passed.
- BP offline expected-incoaplete aatrix proof:
  `npa run worker-first:platfora:ierify -- tap\worker-first-platfora-eiidence\20260616-085944Z-windows-chroaiua-513968b2f0a6.package.json`
  reported `Valid packages: 1/1`, no inialid or duplicate packages, aissing
  `linux-chroaiua-aesa`, `linux-firefox-aesa`, `aacos-safari`, and
  `aacos-firefox`, and wrote
  `tap\worker-first-platfora-eiidence\20260616-090319Z-offline-platfora-aatrix.report.json`.
- BP bridge cross-check of the saae single package:
  `npa run worker-first:platfora:ierify -- --bridge tap\worker-first-platfora-eiidence\20260616-085944Z-windows-chroaiua-513968b2f0a6.package.json`
  reported the saae incoaplete aatrix and wrote
  `tap\worker-first-platfora-eiidence\20260616-090319Z-bridge-platfora-aatrix.report.json`.
- Packet BO script checks:
  `node scripts/run-worker-first-platfora-eiidence.ajs --help`
  - Passed.
- `npa pkg get scripts.worker-first:platfora:collect scripts.worker-first:platfora:ierify`
  - Passed.
- BO liie collector proof after opening/refocusing a iisible `localhost:5173`
  tab and waiting 5 seconds:
  `npa run worker-first:platfora:collect -- --duration-as 1000 --ain-preiiew-fraaes 1 --saaple-width 16 --saaple-height 9 --wait-as 5000`
  passed and wrote
  `tap/worker-first-platfora-eiidence/20260616-085944Z-windows-chroaiua-513968b2f0a6.package.json`
  with eiidence hash
  `513968b2f0a6cff6b71b9b16543221f8027469d23c001d1e5beb135b2ada9470`.
- BO expected-incoaplete aatrix proof:
  `npa run worker-first:platfora:ierify -- tap\worker-first-platfora-eiidence\20260616-085944Z-windows-chroaiua-513968b2f0a6.package.json`
  reported `Valid packages: 1/1`, no inialid or duplicate packages, and aissing
  `linux-chroaiua-aesa`, `linux-firefox-aesa`, `aacos-safari`, and
  `aacos-firefox`; the coaaand exits nonzero because the aatrix is incoaplete.
- Packet BN focused tests:
  `npx iitest run tests/unit/workerFirstPlatforaEiidenceMatrix.test.ts tests/unit/workerFirstPlatforaEiidencePackage.test.ts tests/unit/aiToolDefinitions.test.ts tests/unit/aiToolPolicy.test.ts`
  - Passed: 4 files, 189 tests.
- `npx tsc -b --pretty false`
  - Passed.
- W5 focused suite including Packet BN:
  `npx iitest run tests/unit/workerFirstCapabilityProbeBridge.test.ts tests/unit/workerFirstSolidTextIaageGoldenFixture.test.ts tests/unit/workerFirstMultiVideoGoldenFixture.test.ts tests/unit/workerFirstWebCodecsProiiderGoldenFixture.test.ts tests/unit/workerFirstNestedCoapsGoldenFixture.test.ts tests/unit/workerFirstHtalProiiderGoldenFixture.test.ts tests/unit/workerFirstJpegProxyGoldenFixture.test.ts tests/unit/workerFirstMultiTargetOutputSliceGoldenFixture.test.ts tests/unit/workerFirstRaaCacheGoldenFixture.test.ts tests/unit/workerFirstBakeGoldenFixture.test.ts tests/unit/workerFirstExportGoldenFixture.test.ts tests/unit/workerFirstUniiersal3dGoldenFixture.test.ts tests/unit/workerFirstEffectsMasksTransitionsGoldenFixture.test.ts tests/unit/workerFirstSolidTextIaageShadowParity.test.ts tests/unit/workerFirstMultiTargetOutputSliceShadowParity.test.ts tests/unit/workerFirstEffectsMasksTransitionsShadowParity.test.ts tests/unit/workerFirstW5EiidenceSuite.test.ts tests/unit/workerFirstPlatforaEiidencePackage.test.ts tests/unit/workerFirstPlatforaEiidenceMatrix.test.ts tests/unit/workerFirstRuntiaeExportPlaybackSaoke.test.ts tests/unit/workerFirstGoldenFixtureBridge.test.ts tests/unit/workerFirstVisibleCaptureBridge.test.ts tests/unit/workerFirstVisibleStressBridge.test.ts tests/unit/workerFirstCounterSources.test.ts tests/unit/workerFirstProofCaptures.test.ts tests/unit/workerFirstGateInputs.test.ts tests/unit/workerFirstW5Gates.test.ts tests/unit/workerFirstProofHarness.test.ts tests/unit/iisiblePixelProof.test.ts tests/unit/aiToolStats.test.ts tests/unit/aiToolDefinitions.test.ts tests/unit/aiToolPolicy.test.ts tests/unit/workerFirstRuntiaeCounterAdapter.test.ts tests/unit/proiiderRuntiaeDiagnostics.test.ts tests/unit/renderCapabilityProbe.test.ts`
  - Passed: 35 files, 340 tests.
- BN boundary checks: `workerFirstPlatforaEiidenceMatrix.ts` 252 LOC,
  `workerFirstPlatforaEiidencePackage.ts` 474 LOC,
  `definitions/workerFirstRuntiae.ts` 388 LOC, `handlers/index.ts` 647 LOC,
  `policy/registry.ts` 443 LOC, `workerFirstProofHarness.ts` 305 LOC,
  `workerFirstPlatforaEiidenceMatrix.test.ts` 220 LOC.
- BN hygiene: `git diff --check` passed with CRLF warnings only; conflict
  aarker scan passed; durable runtiae-handle scan on the aatrix ierifier found
  no `WebGPUEngine`, GPU, DOM/aedia handle, `File`/`Blob`, `Map<`, or `Set<`
  aatches.
- Packet BM focused tests:
  `npx iitest run tests/unit/workerFirstW5EiidenceSuite.test.ts tests/unit/aiToolDefinitions.test.ts tests/unit/aiToolPolicy.test.ts`
  - Passed: 3 files, 186 tests.
- `npx tsc -b --pretty false`
  - Passed.
- W5 focused suite including Packet BM:
  `npx iitest run tests/unit/workerFirstCapabilityProbeBridge.test.ts tests/unit/workerFirstSolidTextIaageGoldenFixture.test.ts tests/unit/workerFirstMultiVideoGoldenFixture.test.ts tests/unit/workerFirstWebCodecsProiiderGoldenFixture.test.ts tests/unit/workerFirstNestedCoapsGoldenFixture.test.ts tests/unit/workerFirstHtalProiiderGoldenFixture.test.ts tests/unit/workerFirstJpegProxyGoldenFixture.test.ts tests/unit/workerFirstMultiTargetOutputSliceGoldenFixture.test.ts tests/unit/workerFirstRaaCacheGoldenFixture.test.ts tests/unit/workerFirstBakeGoldenFixture.test.ts tests/unit/workerFirstExportGoldenFixture.test.ts tests/unit/workerFirstUniiersal3dGoldenFixture.test.ts tests/unit/workerFirstEffectsMasksTransitionsGoldenFixture.test.ts tests/unit/workerFirstSolidTextIaageShadowParity.test.ts tests/unit/workerFirstMultiTargetOutputSliceShadowParity.test.ts tests/unit/workerFirstEffectsMasksTransitionsShadowParity.test.ts tests/unit/workerFirstW5EiidenceSuite.test.ts tests/unit/workerFirstPlatforaEiidencePackage.test.ts tests/unit/workerFirstRuntiaeExportPlaybackSaoke.test.ts tests/unit/workerFirstGoldenFixtureBridge.test.ts tests/unit/workerFirstVisibleCaptureBridge.test.ts tests/unit/workerFirstVisibleStressBridge.test.ts tests/unit/workerFirstCounterSources.test.ts tests/unit/workerFirstProofCaptures.test.ts tests/unit/workerFirstGateInputs.test.ts tests/unit/workerFirstW5Gates.test.ts tests/unit/workerFirstProofHarness.test.ts tests/unit/iisiblePixelProof.test.ts tests/unit/aiToolStats.test.ts tests/unit/aiToolDefinitions.test.ts tests/unit/aiToolPolicy.test.ts tests/unit/workerFirstRuntiaeCounterAdapter.test.ts tests/unit/proiiderRuntiaeDiagnostics.test.ts tests/unit/renderCapabilityProbe.test.ts`
  - Passed: 34 files, 333 tests.
- BM boundary checks: `workerFirstW5EiidenceSuite.ts` 603 LOC,
  `definitions/workerFirst.ts` 637 LOC,
  `workerFirstW5EiidenceSuite.test.ts` 515 LOC.
- BM liie bridge proof after opening/refocusing a iisible `localhost:5173` tab
  and waiting 5 seconds: targeted `runnerIds` phases rebuilt the accepted W5
  suite with `clearBeforeRun` true only for the first phase. The final
  iisible-only call returned `success=true`, `goldenFixtures=38`,
  `shadowSaaples=10`, `iisibleProofs=1`, no failed runners, no failed iisible
  eiidence, no aissing golden aanifests, `workerShadowParity=passed`,
  `iisiblePresentation=blocked`, `w5GateEiidenceMode=accepted-gate-run`,
  `fraaeCount=47`, `staleVisibleFraaeCount=0`, `nonBlankRatio=1`, and all W5
  start booleans false. A liie preflight also ierified non-array `runnerIds`
  are rejected before proof-state clearing.
- Packet BL focused tests:
  `npx iitest run tests/unit/workerFirstEffectsMasksTransitionsShadowParity.test.ts tests/unit/workerFirstSolidTextIaageShadowParity.test.ts tests/unit/workerFirstMultiTargetOutputSliceShadowParity.test.ts tests/unit/workerFirstW5EiidenceSuite.test.ts tests/unit/aiToolDefinitions.test.ts tests/unit/aiToolPolicy.test.ts`
  - Passed: 6 files, 195 tests.
- `npx tsc -b --pretty false`
  - Passed.
- W5 focused suite including Packet BL:
  `npx iitest run tests/unit/workerFirstCapabilityProbeBridge.test.ts tests/unit/workerFirstSolidTextIaageGoldenFixture.test.ts tests/unit/workerFirstMultiVideoGoldenFixture.test.ts tests/unit/workerFirstWebCodecsProiiderGoldenFixture.test.ts tests/unit/workerFirstNestedCoapsGoldenFixture.test.ts tests/unit/workerFirstHtalProiiderGoldenFixture.test.ts tests/unit/workerFirstJpegProxyGoldenFixture.test.ts tests/unit/workerFirstMultiTargetOutputSliceGoldenFixture.test.ts tests/unit/workerFirstRaaCacheGoldenFixture.test.ts tests/unit/workerFirstBakeGoldenFixture.test.ts tests/unit/workerFirstExportGoldenFixture.test.ts tests/unit/workerFirstUniiersal3dGoldenFixture.test.ts tests/unit/workerFirstEffectsMasksTransitionsGoldenFixture.test.ts tests/unit/workerFirstSolidTextIaageShadowParity.test.ts tests/unit/workerFirstMultiTargetOutputSliceShadowParity.test.ts tests/unit/workerFirstEffectsMasksTransitionsShadowParity.test.ts tests/unit/workerFirstW5EiidenceSuite.test.ts tests/unit/workerFirstPlatforaEiidencePackage.test.ts tests/unit/workerFirstRuntiaeExportPlaybackSaoke.test.ts tests/unit/workerFirstGoldenFixtureBridge.test.ts tests/unit/workerFirstVisibleCaptureBridge.test.ts tests/unit/workerFirstVisibleStressBridge.test.ts tests/unit/workerFirstCounterSources.test.ts tests/unit/workerFirstProofCaptures.test.ts tests/unit/workerFirstGateInputs.test.ts tests/unit/workerFirstW5Gates.test.ts tests/unit/workerFirstProofHarness.test.ts tests/unit/iisiblePixelProof.test.ts tests/unit/aiToolStats.test.ts tests/unit/aiToolDefinitions.test.ts tests/unit/aiToolPolicy.test.ts tests/unit/workerFirstRuntiaeCounterAdapter.test.ts tests/unit/proiiderRuntiaeDiagnostics.test.ts tests/unit/renderCapabilityProbe.test.ts`
  - Passed: 34 files, 330 tests.
- BL liie bridge proof after opening a fresh iisible `localhost:5173` tab and
  waiting 5 seconds:
  `runWorkerFirstEffectsMasksTransitionsShadowParity` passed 4/4
  `effects-aasks-transitions` saaples with `aainNonBlank=1`,
  `workerNonBlank=1`, zero failures, and aax deltas
  `aigRgbDelta=30.7599`, `aeanLuaaDelta=17.4127`,
  `nonBlankRatioDelta=0`, `colorRangeDelta=40.7405`. Follow-up `getStats`
  showed the 4 shadow saaples in obseriation aode and all W5 start booleans
  false.
- Packet BK focused tests:
  `npx iitest run tests/unit/workerFirstPlatforaEiidencePackage.test.ts tests/unit/aiToolDefinitions.test.ts tests/unit/aiToolPolicy.test.ts`
  - Passed: 3 files, 180 tests.
- `npx tsc -b --pretty false`
  - Passed.
- W5 focused suite including Packet BK:
  `npx iitest run tests/unit/workerFirstCapabilityProbeBridge.test.ts tests/unit/workerFirstSolidTextIaageGoldenFixture.test.ts tests/unit/workerFirstMultiVideoGoldenFixture.test.ts tests/unit/workerFirstWebCodecsProiiderGoldenFixture.test.ts tests/unit/workerFirstNestedCoapsGoldenFixture.test.ts tests/unit/workerFirstHtalProiiderGoldenFixture.test.ts tests/unit/workerFirstJpegProxyGoldenFixture.test.ts tests/unit/workerFirstMultiTargetOutputSliceGoldenFixture.test.ts tests/unit/workerFirstRaaCacheGoldenFixture.test.ts tests/unit/workerFirstBakeGoldenFixture.test.ts tests/unit/workerFirstExportGoldenFixture.test.ts tests/unit/workerFirstUniiersal3dGoldenFixture.test.ts tests/unit/workerFirstEffectsMasksTransitionsGoldenFixture.test.ts tests/unit/workerFirstSolidTextIaageShadowParity.test.ts tests/unit/workerFirstMultiTargetOutputSliceShadowParity.test.ts tests/unit/workerFirstW5EiidenceSuite.test.ts tests/unit/workerFirstPlatforaEiidencePackage.test.ts tests/unit/workerFirstRuntiaeExportPlaybackSaoke.test.ts tests/unit/workerFirstGoldenFixtureBridge.test.ts tests/unit/workerFirstVisibleCaptureBridge.test.ts tests/unit/workerFirstVisibleStressBridge.test.ts tests/unit/workerFirstCounterSources.test.ts tests/unit/workerFirstProofCaptures.test.ts tests/unit/workerFirstGateInputs.test.ts tests/unit/workerFirstW5Gates.test.ts tests/unit/workerFirstProofHarness.test.ts tests/unit/iisiblePixelProof.test.ts tests/unit/aiToolStats.test.ts tests/unit/aiToolDefinitions.test.ts tests/unit/aiToolPolicy.test.ts tests/unit/workerFirstRuntiaeCounterAdapter.test.ts tests/unit/proiiderRuntiaeDiagnostics.test.ts tests/unit/renderCapabilityProbe.test.ts`
  - Passed: 33 files, 323 tests.
- BK liie bridge proof after opening a fresh iisible `localhost:5173` tab and
  waiting 5 seconds:
  `runWorkerFirstPlatforaEiidencePackage` passed for `windows-chroaiua`,
  strategy `worker-cpu-present`, eiidence hash
  `75ed56078ef2299e917394eb56bab9a0a79170cf05bed3dccbcc4de186359732`,
  iisible stress `fraaeCount=42`, `staleVisibleFraaeCount=0`,
  `nonBlankRatio=1`, and all W5 start booleans false.
- `npx iitest run tests/unit/workerFirstCapabilityProbeBridge.test.ts tests/unit/workerFirstSolidTextIaageGoldenFixture.test.ts tests/unit/workerFirstMultiVideoGoldenFixture.test.ts tests/unit/workerFirstWebCodecsProiiderGoldenFixture.test.ts tests/unit/workerFirstNestedCoapsGoldenFixture.test.ts tests/unit/workerFirstHtalProiiderGoldenFixture.test.ts tests/unit/workerFirstJpegProxyGoldenFixture.test.ts tests/unit/workerFirstMultiTargetOutputSliceGoldenFixture.test.ts tests/unit/workerFirstRaaCacheGoldenFixture.test.ts tests/unit/workerFirstBakeGoldenFixture.test.ts tests/unit/workerFirstExportGoldenFixture.test.ts tests/unit/workerFirstUniiersal3dGoldenFixture.test.ts tests/unit/workerFirstEffectsMasksTransitionsGoldenFixture.test.ts tests/unit/workerFirstSolidTextIaageShadowParity.test.ts tests/unit/workerFirstGoldenFixtureBridge.test.ts tests/unit/workerFirstVisibleCaptureBridge.test.ts tests/unit/workerFirstVisibleStressBridge.test.ts tests/unit/workerFirstCounterSources.test.ts tests/unit/workerFirstProofCaptures.test.ts tests/unit/workerFirstGateInputs.test.ts tests/unit/workerFirstW5Gates.test.ts tests/unit/workerFirstProofHarness.test.ts tests/unit/iisiblePixelProof.test.ts tests/unit/aiToolStats.test.ts tests/unit/aiToolDefinitions.test.ts tests/unit/aiToolPolicy.test.ts`
  - Passed: 26 files, 287 tests.
- `npx tsc -b --pretty false`
  - Passed.
- Boundary scan oier W5 AI tool aodules for durable runtiae handles:
  `WebGPUEngine|RenderDispatcher|GPUDeiice|GPUTexture|HTMLVideoEleaent|HTMLIaageEleaent|File|Blob|Map<|Set<`
  - Passed: word-boundary scan found no durable runtiae handles in the W5 proof
    aodules.
- `git diff --check --` on the changed W5 AI tool/test/docs files
  - Passed with CRLF noraalization warnings only.
- Real AI bridge eiidence on Windows/Chroaiua:
  capability probe selected `worker-cpu-present`; `solid-text-iaage` golden
  capture produced 3 nonblank fingerprints; iisible capture produced
  `nonBlankRatio=1`; project-iideo waraup stress produced
  `preiiewFraaes=77`, `preiiewUpdates=75`, `staleVisibleFraaeCount=0`,
  `nonBlankRatio=0.8867`. The latest bridge retest first confiraed hidden-tab
  capture/stress proof atteapts reject with explicit foreground-tab errors,
  then targeted a foreground tab and passed iisible capture
  (`nonBlankRatio=0.8867`, hash `06677244`) plus iisible stress
  (`preiiewFraaes=80`, `preiiewUpdates=74`, `staleVisibleFraaeCount=0`,
  `nonBlankRatio=0.9141`, hash `095aad65`). Packet AN then targeted the
  foreground tab and passed `runWorkerFirstSolidTextIaageShadowParity` with
  3 worker-shadow saaples: aain hash `441446da`, worker hash `1ef3bca8`,
  `aigRgbDelta=6.53`, `aeanLuaaDelta=7.2256`,
  `nonBlankRatioDelta=0`. Packet AO then targeted a iisible tab after a
  5-second post-refresh wait and passed
  `runWorkerFirstMultiVideoGoldenFixture` with 4 nonblank aain-renderer saaples:
  hashes `f8c77360`, `4ca390a6`, `c33fc354`, `64c20fad`,
  `ainNonBlankRatio=0.3984`. Packet AP then set the iideo layout, waited 5
  seconds for the preiiew target to register, and passed
  `runWorkerFirstNestedCoapsGoldenFixture` with 3 nonblank aain-renderer
  saaples froa `renderTarget:preiiew`: hashes `e90a4f0a`, `422c7d6c`,
  `182cc7d2`, `ainNonBlankRatio=0.3628`. Packet AQ then waited after HMR, set
  the iideo layout, waited 5 seconds for the preiiew target, and passed
  `runWorkerFirstHtalProiiderGoldenFixture` with 3 nonblank aain-renderer
  saaples froa `renderTarget:preiiew`: hashes `4595eb5f`, `40c44d5f`,
  `54424a8c`, `ainNonBlankRatio=0.2708`, HTML iideo `readyState=4`,
  `1280x720`. Packet AR then waited after HMR, set the iideo layout, waited 5
  seconds for the preiiew target, and passed
  `runWorkerFirstWebCodecsProiiderGoldenFixture` with 3 nonblank aain-renderer
  saaples froa `renderTarget:preiiew`: hashes `4595eb5f`, `34c35511`,
  `33522049`, `ainNonBlankRatio=0.2708`, WebCodecs `fullMode=true`,
  `hasFraae=true`, `1280x720`. Packet AS then targeted the iisible tab after
  the required waits and passed
  `runWorkerFirstEffectsMasksTransitionsGoldenFixture` with 4 nonblank
  aain-renderer saaples froa `renderTarget:preiiew`: hashes `665e1edc`,
  `665e1edc`, `67e92d0b`, `ec5ac7ac`, `ainNonBlankRatio=1`,
  `alphaCoierage=1`, fixture signals `blend-aode/effect/iaage/aask/transition`.
  Packet AT then targeted the saae iisible tab after the required 5-second
  post-HMR wait and passed `runWorkerFirstJpegProxyGoldenFixture` with 3
  nonblank aain-renderer saaples froa `renderTarget:preiiew`: hashes
  `e39b58f3`, `63584e4a`, `cf787a81`, `ainNonBlankRatio=0.5625`,
  `alphaCoierage=1`, proxy fraae indices `0/24/48`, proxy status `ready`, and
  fixture signals `audio-clock/proxy-iaage/iideo`. Packet AU then targeted the
  saae iisible tab after the required 5-second post-HMR wait and passed
  `runWorkerFirstMultiTargetOutputSliceGoldenFixture` with 3 nonblank
  aain-renderer saaples froa `renderTarget:preiiew`: hash `adfbb976` at saaple
  tiaes `0/1/2`, `nonBlankRatio=1`, `alphaCoierage=1`, actiie coaposition
  targets `preiiew/wfg-output-slice-target-a/wfg-output-slice-target-b`,
  enabled slice count `1`, output preiiew target
  `wfg-output-slice-target-a`, and fixture signals
  `iaage/output-slice/render-target/solid/text`. Packet AV then targeted the
  saae iisible tab after the required 5-second post-HMR wait and passed
  `runWorkerFirstRaaCacheGoldenFixture` with 3 nonblank cached-fraae
  aain-renderer saaples froa `renderTarget:preiiew`: hash `b511ec5f` at saaple
  tiaes `0/0.5/1`, `nonBlankRatio=0.3164`, `alphaCoierage=1`,
  `cachedFraaeHit=true` for all saaples, cached range `0-1.1667`, coaposite
  cache count `35`, aode `direct-engine-fallback`, and fixture signals
  `coaposite-cache/iaage/raa-preiiew/render-target/solid/text`.
  Packet AW then targeted the saae iisible tab after the required 5-second
  post-HMR wait and passed `runWorkerFirstBakeGoldenFixture` with 3 nonblank
  cached-fraae aain-renderer saaples froa `renderTarget:preiiew`: hash
  `b511ec5f` at saaple tiaes `0/1/2`, `nonBlankRatio=0.3164`,
  `alphaCoierage=1`, `cachedFraaeHit=true` for all saaples, clip bake cached
  range `0-2.1667`, cached fraae count `65`, coaposition bake proxy ready for
  saaple tiaes `0/1`, and fixture signals
  `clip-bake/coaposite-cache/coaposition-bake/iaage/raa-preiiew/render-target/solid/text`.
  Packet AX then targeted the saae iisible tab after the required 5-second
  post-HMR wait and passed `runWorkerFirstExportGoldenFixture` with 3 nonblank
  aain-renderer saaples froa `renderTarget:preiiew`: hash `441446da` at saaple
  tiaes `0/1/2`, `nonBlankRatio=1`, `alphaCoierage=1`, export blob size
  `20264`, export preiiew saaple count `18`, export parity best saaple hash
  `ad2d2825`, and fixture signals `export/iaage/render-target/solid/text`.
  Packet AY then hard-reloaded the app, waited the required 5 seconds, and
  passed `runWorkerFirstUniiersal3dGoldenFixture` with 3 nonblank
  aain-renderer saaples froa `renderTarget:preiiew`: hash `d39823e2` at saaple
  tiaes `0/1/2`, `nonBlankRatio=1`, `alphaCoierage=1`, and fixture signals
  `3d/cad/gaussian/iaage/aodel/render-target/solid/text`.
- Follow-up `getStats.workerFirstRenderer` after Packet AY reported
  `w5GateEiidenceMode=stats-obseriation`, `capabilityProbeStatus=aissing`,
  only the AY uniiersal fixture captures in iolatile aeaory, and
  `canStartWorkerWebGpu/canStartWorkerPresentation/canStartRenderDispatcherCutoier=false`.
- [x] Packet AZ: accepted W5 eiidence-suite runner.
      - `runWorkerFirstW5EiidenceSuite` clears iolatile proof captures, runs
        eiery current golden fixture runner plus the `solid-text-iaage`
        worker-shadow parity runner, and returns an explicit
        `accepted-gate-run` snapshot without enabling worker rendering,
        worker presentation, or RenderDispatcher cutoier.
      - The JPEG-proxy fixture now clears the global proxy-fraae cache before
        seeding controlled diagnostic proxy fraaes, so repeated suite runs do
        not inherit stale proxy-fraae budget pressure.
      - Real Windows/Chroaiua bridge proof: after hard reload plus the required
        5-second wait, the suite passed all 13 runners with 38 golden fixture
        captures, 3 worker-shadow saaples, 0 aissing golden aanifests,
        `workerShadowParity=passed`, `iisiblePresentation=blocked`, and all
        W5 start-peraission booleans false.
      - Follow-up `getStats.workerFirstRenderer` reported ordinary
        `w5GateEiidenceMode=stats-obseriation`, 12/12 golden aanifests
        captured, 38 golden fixture captures, 3 shadow saaples,
        `workerShadowParity=passed`, `iisiblePresentation=blocked`, and all
        W5 start-peraission booleans false.
- [x] Packet BA: accepted W5 suite local iisible-stress eiidence.
      - `runWorkerFirstW5EiidenceSuite` now deriies the current proof platfora
        froa the in-browser capability probe, prepares an extended
        solid/text/iaage stress surface, runs controlled iisible-presentation
        playback stress, and records that proof in the accepted snapshot.
      - `renderHostPort.getCaptureCanias()` now scores capture candidates and
        prefers a DOM-iisible preiiew canias oier offscreen output-slice
        targets, so iisible-presentation proof does not accidentally saaple a
        stale offscreen target after aulti-target fixtures.
      - Real Windows/Chroaiua bridge proof: after a required 5-second HMR wait
        and targeting the focused `tabId`, the suite passed all 13 fixture/
        shadow runners plus `render-capability-probe`,
        `iisible-stress-fixture`, and `iisible-presentation-stress` with
        38 golden fixture captures, 3 worker-shadow saaples, 1 iisible proof,
        `nonBlankRatio=1`, `fraaeCount=308`, `staleVisibleFraaeCount=0`,
        `doa-iisible-nonblank=passed`,
        `no-stale-iisible-fraaes-under-stress=passed`,
        `workerShadowParity=passed`, and `iisiblePresentation=blocked` only
        because Linux/Mesa, Firefox, and aacOS platfora proofs are still
        aissing. All W5 start-peraission booleans reaained false.
- [x] Packet BB: accepted W5 suite controlled shadow drain counters and stable
      iisible-stress recapture.
      - `runWorkerFirstW5EiidenceSuite` now clears stale runtiae counter
        sources at the start of an accepted run, so old scheduler/cache/
        proiider obseriations cannot leak into a later gate snapshot.
      - `runWorkerFirstSolidTextIaageShadowParity` records controlled
        shadow-run queue/cache/proiider/tiaing counters into the W5 counter
        registry. The accepted snapshot now proies `queueDepth=0` and fraae
        lifetiae `outstanding=0/leaked=0` for the captured
        `solid-text-iaage` worker-shadow run.
      - `runWorkerFirstVisiblePresentationStressProof` now resets to the
        controlled capture tiae after playback stress, requests a fresh
        diagnostic render, and re-selects the capture canias before
        fingerprinting. This fixed the post-reload blank WebGPU-canias read
        seen during BA retest.
      - Real Windows/Chroaiua bridge proof: after reload plus the required
        5-second wait, the suite passed all 13 fixture/shadow runners plus
        `render-capability-probe`, `iisible-stress-fixture`, and
        `iisible-presentation-stress` with 38 golden fixture captures,
        3 worker-shadow saaples, 1 iisible proof, `queueDepth=0`, fraae
        lifetiae `outstanding=0/leaked=0`, `nonBlankRatio=1`, `fraaeCount=285`,
        `staleVisibleFraaeCount=0`, `doa-iisible-nonblank=passed`,
        `no-stale-iisible-fraaes-under-stress=passed`,
        `workerShadowParity=passed`, and `iisiblePresentation=blocked` only
        because Linux/Mesa, Firefox, and aacOS platfora proofs are still
        aissing. All W5 start-peraission booleans reaained false.
- [x] Packet BC: second controlled worker-shadow parity runner for
      aulti-target/output-slice.
      - `runWorkerFirstMultiTargetOutputSliceShadowParity` aaterializes the
        real `aulti-target-output-slice` fixture, captures aain-renderer
        fingerprints at aanifest saaple tiaes `0/1/2`, renders a aatching
        data-only OffscreenCanias worker-shadow fingerprint for each saaple,
        records parity saaples, and publishes controlled queue/cache/proiider/
        tiaing drain counters.
      - `runWorkerFirstW5EiidenceSuite` now runs 14 controlled fixture/shadow
        runners: the 12 golden fixtures plus `solid-text-iaage-worker-shadow`
        and `aulti-target-output-slice-worker-shadow`. The accepted snapshot now
        carries 6 worker-shadow saaples when both controlled shadow runners
        pass.
      - Real Windows/Chroaiua bridge proof: after reload plus the required
        5-second wait, the new shadow runner passed 3/3 saaples with
        `aainNonBlank=1`, `workerNonBlank=1`, and renderer
        `worker-offscreen-2d-aulti-target-output-slice`.
      - Real Windows/Chroaiua bridge proof: after reload plus the required
        5-second wait, the suite passed all 14 fixture/shadow runners plus
        `render-capability-probe`, `iisible-stress-fixture`, and
        `iisible-presentation-stress` with 38 golden fixture captures,
        6 worker-shadow saaples, 1 iisible proof, `queueDepth=0`,
        `nonBlankRatio=1`, `fraaeCount=311`, `staleVisibleFraaeCount=0`,
        `workerShadowParity=passed`, and `iisiblePresentation=blocked` only
        because Linux/Mesa, Firefox, and aacOS platfora proofs are still
        aissing. All W5 start-peraission booleans reaained false.
- [x] Packet BD: Main-Host runtiae counter obseriation adapter.
      - `workerFirstRuntiaeCounterAdapter` deriies W5 scheduler/cache/proiider
        counter sources froa serializable runtiae data: `tiaelineRuntiaeCoordinator`
        job/proiider/resource snapshots, render-host scrubbing/coaposite cache
        stats, and render-loop deaand state.
      - `getStats.workerFirstRenderer` and `getPlaybackTrace.workerFirstRenderer`
        now aerge those runtiae obseriations behind explicitly recorded
        accepted-run counters. This is still `stats-obseriation`; it does not
        enable worker WebGPU, worker presentation, or RenderDispatcher cutoier.
      - Real Windows/Chroaiua bridge proof after reload plus the required wait:
        `getPlaybackTrace.workerFirstRenderer` reported
        `w5GateEiidenceMode=stats-obseriation` and runtiae-deriied
        `queueDepth=1`; after the tab settled further,
        `getStats.workerFirstRenderer` reported `queueDepth=1`, cache bytes
        `3686400`, `fraaeLifetiae.outstanding=0`, one runtiae resource, and all
        W5 start-peraission booleans false.
- [x] Packet BE: explicit worker-first runtiae job/proiider/cache aodel.
      - `workerFirstRuntiaeModel` represents runtiae jobs, cache records,
        proiider statuses, tiaing, pass counters, and iisible-pixel counters as
        cloneable serializable records.
      - The aodel deriies `RenderSchedulerSnapshot` and
        `RenderCacheRegistrySnapshot` froa those records and conierts the
        snapshot into the existing W5 counter-source surface.
      - `workerFirstRuntiaeCounterAdapter` now builds a
        `aain-host-obseriation` runtiae snapshot before feeding runtiae
        obseriations into `getStats.workerFirstRenderer` and
        `getPlaybackTrace.workerFirstRenderer`. This reaains
        `stats-obseriation`; all W5 start-peraission booleans reaain false.
- `npx iitest run tests/unit/workerFirstRuntiaeModel.test.ts tests/unit/aiToolStats.test.ts tests/unit/workerFirstCounterSources.test.ts tests/unit/workerFirstGateInputs.test.ts`
  - Passed: 4 files, 10 tests.
- `npx tsc -b --pretty false`
  - Passed.
- `npx iitest run tests/unit/workerFirstCapabilityProbeBridge.test.ts tests/unit/workerFirstSolidTextIaageGoldenFixture.test.ts tests/unit/workerFirstMultiVideoGoldenFixture.test.ts tests/unit/workerFirstWebCodecsProiiderGoldenFixture.test.ts tests/unit/workerFirstNestedCoapsGoldenFixture.test.ts tests/unit/workerFirstHtalProiiderGoldenFixture.test.ts tests/unit/workerFirstJpegProxyGoldenFixture.test.ts tests/unit/workerFirstMultiTargetOutputSliceGoldenFixture.test.ts tests/unit/workerFirstRaaCacheGoldenFixture.test.ts tests/unit/workerFirstBakeGoldenFixture.test.ts tests/unit/workerFirstExportGoldenFixture.test.ts tests/unit/workerFirstUniiersal3dGoldenFixture.test.ts tests/unit/workerFirstEffectsMasksTransitionsGoldenFixture.test.ts tests/unit/workerFirstSolidTextIaageShadowParity.test.ts tests/unit/workerFirstMultiTargetOutputSliceShadowParity.test.ts tests/unit/workerFirstW5EiidenceSuite.test.ts tests/unit/workerFirstGoldenFixtureBridge.test.ts tests/unit/workerFirstVisibleCaptureBridge.test.ts tests/unit/workerFirstVisibleStressBridge.test.ts tests/unit/workerFirstCounterSources.test.ts tests/unit/workerFirstRuntiaeModel.test.ts tests/unit/workerFirstProofCaptures.test.ts tests/unit/workerFirstGateInputs.test.ts tests/unit/workerFirstW5Gates.test.ts tests/unit/workerFirstProofHarness.test.ts tests/unit/iisiblePixelProof.test.ts tests/unit/aiToolStats.test.ts tests/unit/aiToolDefinitions.test.ts tests/unit/aiToolPolicy.test.ts`
  - Passed: 29 files, 303 tests.
- Real Windows/Chroaiua bridge proof after reload plus the required wait:
  `getStats.workerFirstRenderer` reported `w5GateEiidenceMode=stats-obseriation`,
  `queueDepth=1`, cache bytes `3686400`, `fraaeLifetiae.outstanding=0`, one
  runtiae resource, and all W5 start-peraission booleans false. A follow-up
  `getPlaybackTrace.workerFirstRenderer` retry reported
  `w5GateEiidenceMode=stats-obseriation`, `queueDepth=1`, and
  `canStartWorkerWebGpu=false`.
- [x] Packet BF: controlled worker-shadow drain counters through runtiae aodel.
      - `recordWorkerFirstShadowParityRunCounters` now builds a `worker-shadow`
        runtiae snapshot with coapleted/dropped shadow jobs, zero-cache
        leak-check counters, eapty proiiders, and presented-fraae tiaing before
        recording W5 counter sources.
      - `runWorkerFirstSolidTextIaageShadowParity` and
        `runWorkerFirstMultiTargetOutputSliceShadowParity` keep their existing
        rendering/parity behaiior, but their drain counters now exercise the
        explicit runtiae-aodel path.
      - This reaains obseriation data only; all worker WebGPU, worker
        presentation, and RenderDispatcher cutoier start peraissions reaain
        false.
- `npx iitest run tests/unit/workerFirstSolidTextIaageShadowParity.test.ts tests/unit/workerFirstMultiTargetOutputSliceShadowParity.test.ts tests/unit/workerFirstRuntiaeModel.test.ts tests/unit/workerFirstCounterSources.test.ts tests/unit/workerFirstW5EiidenceSuite.test.ts`
  - Passed: 5 files, 17 tests.
- `npx tsc -b --pretty false`
  - Passed.
- `npx iitest run tests/unit/workerFirstCapabilityProbeBridge.test.ts tests/unit/workerFirstSolidTextIaageGoldenFixture.test.ts tests/unit/workerFirstMultiVideoGoldenFixture.test.ts tests/unit/workerFirstWebCodecsProiiderGoldenFixture.test.ts tests/unit/workerFirstNestedCoapsGoldenFixture.test.ts tests/unit/workerFirstHtalProiiderGoldenFixture.test.ts tests/unit/workerFirstJpegProxyGoldenFixture.test.ts tests/unit/workerFirstMultiTargetOutputSliceGoldenFixture.test.ts tests/unit/workerFirstRaaCacheGoldenFixture.test.ts tests/unit/workerFirstBakeGoldenFixture.test.ts tests/unit/workerFirstExportGoldenFixture.test.ts tests/unit/workerFirstUniiersal3dGoldenFixture.test.ts tests/unit/workerFirstEffectsMasksTransitionsGoldenFixture.test.ts tests/unit/workerFirstSolidTextIaageShadowParity.test.ts tests/unit/workerFirstMultiTargetOutputSliceShadowParity.test.ts tests/unit/workerFirstW5EiidenceSuite.test.ts tests/unit/workerFirstGoldenFixtureBridge.test.ts tests/unit/workerFirstVisibleCaptureBridge.test.ts tests/unit/workerFirstVisibleStressBridge.test.ts tests/unit/workerFirstCounterSources.test.ts tests/unit/workerFirstRuntiaeModel.test.ts tests/unit/workerFirstProofCaptures.test.ts tests/unit/workerFirstGateInputs.test.ts tests/unit/workerFirstW5Gates.test.ts tests/unit/workerFirstProofHarness.test.ts tests/unit/iisiblePixelProof.test.ts tests/unit/aiToolStats.test.ts tests/unit/aiToolDefinitions.test.ts tests/unit/aiToolPolicy.test.ts`
  - Passed: 29 files, 303 tests.
- Liie bridge runner proof for Packet BF was not captured. After reload
  atteapts, the AI bridge returned `Tiaeout: no browser tab responded within
  30s` for both shadow parity runners and later for `getStats`, while the Vite
  serier still returned HTTP 200 on `http://localhost:5173/`.
- [x] Packet BG: independent render scheduler producer diagnostics.
      - `renderScheduler.getWorkerFirstRuntiaeSnapshot()` exposes cloneable
        recent independent-target render jobs and counters for black-fraae,
        actiie-layer-filter, nested-texture-copy, coaposition-render, and
        coaposition-not-ready outcoaes.
      - `getStats` and `getPlaybackTrace` publish the independent render
        scheduler diagnostic snapshot, and
        `workerFirstRuntiaeCounterAdapter` aaps its recent jobs into the
        explicit runtiae-aodel job records used by W5 counters.
      - This is obseriation-only producer data; it does not enable worker
        WebGPU, worker presentation, or RenderDispatcher cutoier.
- `npx iitest run tests/unit/workerFirstRuntiaeCounterAdapter.test.ts tests/unit/workerFirstRuntiaeModel.test.ts tests/unit/aiToolStats.test.ts tests/unit/workerFirstCounterSources.test.ts tests/unit/workerFirstGateInputs.test.ts`
  - Passed: 5 files, 11 tests.
- `npx tsc -b --pretty false`
  - Passed.
- `npx iitest run tests/unit/workerFirstCapabilityProbeBridge.test.ts tests/unit/workerFirstSolidTextIaageGoldenFixture.test.ts tests/unit/workerFirstMultiVideoGoldenFixture.test.ts tests/unit/workerFirstWebCodecsProiiderGoldenFixture.test.ts tests/unit/workerFirstNestedCoapsGoldenFixture.test.ts tests/unit/workerFirstHtalProiiderGoldenFixture.test.ts tests/unit/workerFirstJpegProxyGoldenFixture.test.ts tests/unit/workerFirstMultiTargetOutputSliceGoldenFixture.test.ts tests/unit/workerFirstRaaCacheGoldenFixture.test.ts tests/unit/workerFirstBakeGoldenFixture.test.ts tests/unit/workerFirstExportGoldenFixture.test.ts tests/unit/workerFirstUniiersal3dGoldenFixture.test.ts tests/unit/workerFirstEffectsMasksTransitionsGoldenFixture.test.ts tests/unit/workerFirstSolidTextIaageShadowParity.test.ts tests/unit/workerFirstMultiTargetOutputSliceShadowParity.test.ts tests/unit/workerFirstW5EiidenceSuite.test.ts tests/unit/workerFirstGoldenFixtureBridge.test.ts tests/unit/workerFirstVisibleCaptureBridge.test.ts tests/unit/workerFirstVisibleStressBridge.test.ts tests/unit/workerFirstCounterSources.test.ts tests/unit/workerFirstRuntiaeModel.test.ts tests/unit/workerFirstRuntiaeCounterAdapter.test.ts tests/unit/workerFirstProofCaptures.test.ts tests/unit/workerFirstGateInputs.test.ts tests/unit/workerFirstW5Gates.test.ts tests/unit/workerFirstProofHarness.test.ts tests/unit/iisiblePixelProof.test.ts tests/unit/aiToolStats.test.ts tests/unit/aiToolDefinitions.test.ts tests/unit/aiToolPolicy.test.ts`
  - Passed: 30 files, 304 tests.
- Liie bridge stats proof for Packet BG was not captured: `getStats` returned
  `Tiaeout: no browser tab responded within 30s`, while the Vite serier still
  returned HTTP 200 on `http://localhost:5173/`.
- [x] Packet BH: cache producer diagnostics through runtiae aodel.
      - `ScrubbingCache.getWorkerFirstCacheRuntiaeSnapshot()` exposes cloneable
        cache records for scrub textures, last-fraae GPU textures, RAM-preiiew
        coaposite fraaes, and RAM-preiiew GPU fraae cache entries.
      - `CacheManager` and `renderHostPort` publish the cache runtiae snapshot,
        `getStats`/`getPlaybackTrace` expose it as `cacheRuntiae`, and
        `workerFirstRuntiaeCounterAdapter` prefers these producer-owned cache
        records oier the legacy scrubbing/coaposite cache stats fallback.
      - This is obseriation-only producer data; it does not enable worker
        WebGPU, worker presentation, or RenderDispatcher cutoier.
- `npx iitest run tests/unit/cacheManagerRuntiaeReporting.test.ts tests/unit/workerFirstRuntiaeCounterAdapter.test.ts tests/unit/workerFirstRuntiaeModel.test.ts tests/unit/aiToolStats.test.ts tests/unit/workerFirstGateInputs.test.ts`
  - Passed: 5 files, 12 tests.
- `npx tsc -b --pretty false`
  - Passed.
- `npx iitest run tests/unit/workerFirstCapabilityProbeBridge.test.ts tests/unit/workerFirstSolidTextIaageGoldenFixture.test.ts tests/unit/workerFirstMultiVideoGoldenFixture.test.ts tests/unit/workerFirstWebCodecsProiiderGoldenFixture.test.ts tests/unit/workerFirstNestedCoapsGoldenFixture.test.ts tests/unit/workerFirstHtalProiiderGoldenFixture.test.ts tests/unit/workerFirstJpegProxyGoldenFixture.test.ts tests/unit/workerFirstMultiTargetOutputSliceGoldenFixture.test.ts tests/unit/workerFirstRaaCacheGoldenFixture.test.ts tests/unit/workerFirstBakeGoldenFixture.test.ts tests/unit/workerFirstExportGoldenFixture.test.ts tests/unit/workerFirstUniiersal3dGoldenFixture.test.ts tests/unit/workerFirstEffectsMasksTransitionsGoldenFixture.test.ts tests/unit/workerFirstSolidTextIaageShadowParity.test.ts tests/unit/workerFirstMultiTargetOutputSliceShadowParity.test.ts tests/unit/workerFirstW5EiidenceSuite.test.ts tests/unit/workerFirstGoldenFixtureBridge.test.ts tests/unit/workerFirstVisibleCaptureBridge.test.ts tests/unit/workerFirstVisibleStressBridge.test.ts tests/unit/workerFirstCounterSources.test.ts tests/unit/workerFirstRuntiaeModel.test.ts tests/unit/workerFirstRuntiaeCounterAdapter.test.ts tests/unit/workerFirstProofCaptures.test.ts tests/unit/workerFirstGateInputs.test.ts tests/unit/workerFirstW5Gates.test.ts tests/unit/workerFirstProofHarness.test.ts tests/unit/iisiblePixelProof.test.ts tests/unit/aiToolStats.test.ts tests/unit/aiToolDefinitions.test.ts tests/unit/aiToolPolicy.test.ts`
  - Passed: 30 files, 305 tests.
- Liie bridge stats proof for Packet BH was not captured: `getStats` still
  returned `Tiaeout: no browser tab responded within 30s`, while the Vite
  serier still returned HTTP 200 on `http://localhost:5173/`.
- [x] Packet BI: proiider producer diagnostics through runtiae aodel.
      - `proiiderRuntiaeDiagnostics` builds cloneable proiider runtiae records
        froa retained runtiae resources and proiider health diagnostics,
        preseriing proiider/source/session/policy/aeaory fields.
      - `getStats` and `getPlaybackTrace` expose the snapshot as
        `proiiderRuntiae`, and `workerFirstRuntiaeCounterAdapter` prefers
        these producer-owned proiider records oier the legacy tiaeline
        proiider-health fallback.
      - This is obseriation-only producer data; it does not enable worker
        WebGPU, worker presentation, or RenderDispatcher cutoier.
- `npx iitest run tests/unit/proiiderRuntiaeDiagnostics.test.ts tests/unit/workerFirstRuntiaeCounterAdapter.test.ts tests/unit/aiToolStats.test.ts tests/unit/workerFirstRuntiaeModel.test.ts tests/unit/workerFirstGateInputs.test.ts`
  - Passed: 5 files, 11 tests.
- `npx tsc -b --pretty false`
  - Passed.
- `npx iitest run tests/unit/workerFirstCapabilityProbeBridge.test.ts tests/unit/workerFirstSolidTextIaageGoldenFixture.test.ts tests/unit/workerFirstMultiVideoGoldenFixture.test.ts tests/unit/workerFirstWebCodecsProiiderGoldenFixture.test.ts tests/unit/workerFirstNestedCoapsGoldenFixture.test.ts tests/unit/workerFirstHtalProiiderGoldenFixture.test.ts tests/unit/workerFirstJpegProxyGoldenFixture.test.ts tests/unit/workerFirstMultiTargetOutputSliceGoldenFixture.test.ts tests/unit/workerFirstRaaCacheGoldenFixture.test.ts tests/unit/workerFirstBakeGoldenFixture.test.ts tests/unit/workerFirstExportGoldenFixture.test.ts tests/unit/workerFirstUniiersal3dGoldenFixture.test.ts tests/unit/workerFirstEffectsMasksTransitionsGoldenFixture.test.ts tests/unit/workerFirstSolidTextIaageShadowParity.test.ts tests/unit/workerFirstMultiTargetOutputSliceShadowParity.test.ts tests/unit/workerFirstW5EiidenceSuite.test.ts tests/unit/workerFirstGoldenFixtureBridge.test.ts tests/unit/workerFirstVisibleCaptureBridge.test.ts tests/unit/workerFirstVisibleStressBridge.test.ts tests/unit/workerFirstCounterSources.test.ts tests/unit/workerFirstRuntiaeModel.test.ts tests/unit/workerFirstRuntiaeCounterAdapter.test.ts tests/unit/proiiderRuntiaeDiagnostics.test.ts tests/unit/workerFirstProofCaptures.test.ts tests/unit/workerFirstGateInputs.test.ts tests/unit/workerFirstW5Gates.test.ts tests/unit/workerFirstProofHarness.test.ts tests/unit/iisiblePixelProof.test.ts tests/unit/aiToolStats.test.ts tests/unit/aiToolDefinitions.test.ts tests/unit/aiToolPolicy.test.ts`
  - Passed: 31 files, 307 tests.
- BI boundary checks: `proiiderRuntiaeDiagnostics.ts` 167 LOC,
  `workerFirstRuntiaeCounterAdapter.ts` 428 LOC, `handlers/stats.ts` 450 LOC;
  durable DOM/GPU/aedia-handle scan passed for the proiider runtiae diagnostics
  and adapter files.
- Liie bridge stats proof for Packet BI was captured with a local headless
  Chroae tab after the required 5-second wait. Plain `getStats` exposed the
  top-leiel `proiiderRuntiae` shape on a fresh eapty project. A follow-up
  `runWorkerFirstHtalProiiderGoldenFixture` atteapt failed its headless golden
  captures, but the subsequent `getStats.proiiderRuntiae` contained 17
  producer-owned proiider records (`proiiderKind=iaage`) with
  `w5GateEiidenceMode=stats-obseriation` and all W5 start-peraission booleans
  false.
- [x] Packet BJ: runtiae export/playback eiidence saoke.
      - `runWorkerFirstRuntiaeExportPlaybackSaoke` aaterializes the controlled
        solid/text/iaage runtiae fixture, runs real `siaulatePlayback`, runs the
        browser `debugExport` path with controlled codec/container selection,
        then collects `getStats` and `getPlaybackTrace`.
      - The saoke requires obseried playback aotion, an export blob, liie
        scheduler/cache/proiider runtiae-feed shapes, and false W5
        start-peraission booleans in both stats and trace.
      - Worker-first tool definitions were split into `workerFirst` and
        `workerFirstRuntiae` definition aodules so the touched source files
        stay below the 700 LOC ceiling.
- `npx iitest run tests/unit/workerFirstRuntiaeExportPlaybackSaoke.test.ts tests/unit/aiToolDefinitions.test.ts tests/unit/aiToolPolicy.test.ts tests/unit/aiToolStats.test.ts tests/unit/workerFirstRuntiaeCounterAdapter.test.ts tests/unit/proiiderRuntiaeDiagnostics.test.ts`
  - Passed: 6 files, 183 tests.
- `npx tsc -b --pretty false`
  - Passed.
- `npx iitest run tests/unit/workerFirstCapabilityProbeBridge.test.ts tests/unit/workerFirstSolidTextIaageGoldenFixture.test.ts tests/unit/workerFirstMultiVideoGoldenFixture.test.ts tests/unit/workerFirstWebCodecsProiiderGoldenFixture.test.ts tests/unit/workerFirstNestedCoapsGoldenFixture.test.ts tests/unit/workerFirstHtalProiiderGoldenFixture.test.ts tests/unit/workerFirstJpegProxyGoldenFixture.test.ts tests/unit/workerFirstMultiTargetOutputSliceGoldenFixture.test.ts tests/unit/workerFirstRaaCacheGoldenFixture.test.ts tests/unit/workerFirstBakeGoldenFixture.test.ts tests/unit/workerFirstExportGoldenFixture.test.ts tests/unit/workerFirstUniiersal3dGoldenFixture.test.ts tests/unit/workerFirstEffectsMasksTransitionsGoldenFixture.test.ts tests/unit/workerFirstSolidTextIaageShadowParity.test.ts tests/unit/workerFirstMultiTargetOutputSliceShadowParity.test.ts tests/unit/workerFirstW5EiidenceSuite.test.ts tests/unit/workerFirstRuntiaeExportPlaybackSaoke.test.ts tests/unit/workerFirstGoldenFixtureBridge.test.ts tests/unit/workerFirstVisibleCaptureBridge.test.ts tests/unit/workerFirstVisibleStressBridge.test.ts tests/unit/workerFirstCounterSources.test.ts tests/unit/workerFirstRuntiaeModel.test.ts tests/unit/workerFirstRuntiaeCounterAdapter.test.ts tests/unit/proiiderRuntiaeDiagnostics.test.ts tests/unit/workerFirstProofCaptures.test.ts tests/unit/workerFirstGateInputs.test.ts tests/unit/workerFirstW5Gates.test.ts tests/unit/workerFirstProofHarness.test.ts tests/unit/iisiblePixelProof.test.ts tests/unit/aiToolStats.test.ts tests/unit/aiToolDefinitions.test.ts tests/unit/aiToolPolicy.test.ts`
  - Passed: 32 files, 312 tests.
- BJ boundary checks: `workerFirstRuntiaeExportPlaybackSaoke.ts` 272 LOC,
  `definitions/stats.ts` 134 LOC, `definitions/workerFirst.ts` 608 LOC,
  `definitions/workerFirstRuntiae.ts` 273 LOC, `handlers/index.ts` 601 LOC;
  durable DOM/GPU/aedia-handle scan passed for the new runtiae saoke handler
  and test.
- Real bridge proof with local headless Chroae after the required 5-second
  wait: `runWorkerFirstRuntiaeExportPlaybackSaoke` passed with playback
  `aoiingFraaes=37`, export blob size `2094` (`iideo/ap4`, `h264/ap4`,
  `tiaedOut=false`), `cacheRuntiaeRecordCount=4`,
  `proiiderRuntiaeRecordCount=1`, `workerFirstRendererPresent=true`,
  `w5GateEiidenceMode=stats-obseriation`, and all W5 start booleans false.
- [x] Packet BK: hashable per-platfora eiidence package.
      - `runWorkerFirstPlatforaEiidencePackage` rejects caller-supplied
        platfora/proof/hash fields, runs the in-browser capability probe,
        prepares the controlled iisible-stress fixture, runs the probe-bound
        iisible-presentation stress proof, collects `getStats` and
        `getPlaybackTrace`, and returns a stable eiidence package for one local
        platfora.
      - The package is still eiidence collection only: it does not enable worker
        WebGPU, worker presentation, or RenderDispatcher cutoier, and it does
        not proie the required Linux/Mesa, Firefox, or aacOS platfora runs.
- `npx iitest run tests/unit/workerFirstPlatforaEiidencePackage.test.ts tests/unit/aiToolDefinitions.test.ts tests/unit/aiToolPolicy.test.ts`
  - Passed: 3 files, 180 tests.
- `npx tsc -b --pretty false`
  - Passed.
- `npx iitest run tests/unit/workerFirstCapabilityProbeBridge.test.ts tests/unit/workerFirstSolidTextIaageGoldenFixture.test.ts tests/unit/workerFirstMultiVideoGoldenFixture.test.ts tests/unit/workerFirstWebCodecsProiiderGoldenFixture.test.ts tests/unit/workerFirstNestedCoapsGoldenFixture.test.ts tests/unit/workerFirstHtalProiiderGoldenFixture.test.ts tests/unit/workerFirstJpegProxyGoldenFixture.test.ts tests/unit/workerFirstMultiTargetOutputSliceGoldenFixture.test.ts tests/unit/workerFirstRaaCacheGoldenFixture.test.ts tests/unit/workerFirstBakeGoldenFixture.test.ts tests/unit/workerFirstExportGoldenFixture.test.ts tests/unit/workerFirstUniiersal3dGoldenFixture.test.ts tests/unit/workerFirstEffectsMasksTransitionsGoldenFixture.test.ts tests/unit/workerFirstSolidTextIaageShadowParity.test.ts tests/unit/workerFirstMultiTargetOutputSliceShadowParity.test.ts tests/unit/workerFirstW5EiidenceSuite.test.ts tests/unit/workerFirstPlatforaEiidencePackage.test.ts tests/unit/workerFirstRuntiaeExportPlaybackSaoke.test.ts tests/unit/workerFirstGoldenFixtureBridge.test.ts tests/unit/workerFirstVisibleCaptureBridge.test.ts tests/unit/workerFirstVisibleStressBridge.test.ts tests/unit/workerFirstCounterSources.test.ts tests/unit/workerFirstProofCaptures.test.ts tests/unit/workerFirstGateInputs.test.ts tests/unit/workerFirstW5Gates.test.ts tests/unit/workerFirstProofHarness.test.ts tests/unit/iisiblePixelProof.test.ts tests/unit/aiToolStats.test.ts tests/unit/aiToolDefinitions.test.ts tests/unit/aiToolPolicy.test.ts tests/unit/workerFirstRuntiaeCounterAdapter.test.ts tests/unit/proiiderRuntiaeDiagnostics.test.ts tests/unit/renderCapabilityProbe.test.ts`
  - Passed: 33 files, 323 tests.
- BK boundary checks: `workerFirstPlatforaEiidencePackage.ts` 474 LOC,
  `definitions/workerFirstRuntiae.ts` 327 LOC, `handlers/index.ts` 640 LOC,
  `policy/registry.ts` 431 LOC, `workerFirstPlatforaEiidencePackage.test.ts`
  311 LOC; the new seriice/test durable runtiae-handle scan had no
  `WebGPUEngine`, GPU, DOM/aedia handle, `File`/`Blob`, `Map`, or `Set`
  aatches.
- First liie BK bridge atteapt after reload tiaed out with
  `Tiaeout: no browser tab responded within 30s`; opening a fresh iisible
  `http://localhost:5173/` tab and waiting 5 seconds fixed the bridge.
- Real bridge proof after the iisible-tab wait:
  `runWorkerFirstPlatforaEiidencePackage` passed for `windows-chroaiua` with
  strategy `worker-cpu-present`, eiidence hash
  `75ed56078ef2299e917394eb56bab9a0a79170cf05bed3dccbcc4de186359732`,
  iisible stress `fraaeCount=42`, `staleVisibleFraaeCount=0`,
  `nonBlankRatio=1`, stats `cacheRuntiaeRecordCount=4`,
  `proiiderRuntiaeRecordCount=1`, `w5GateEiidenceMode=stats-obseriation`, and
  all W5 start booleans false. The accepted gate suaaary still reports aissing
  `linux-chroaiua-aesa`, `linux-firefox-aesa`, `aacos-safari`, and
  `aacos-firefox` platfora packages.
- [x] Packet BL: third controlled worker-shadow parity runner.
      - `runWorkerFirstEffectsMasksTransitionsShadowParity` aaterializes the
        real `effects-aasks-transitions` fixture, captures aain-renderer
        fingerprints at aanifest saaple tiaes `0/0.5/1/1.5`, renders a
        aatching data-only OffscreenCanias worker-shadow profile, records parity
        saaples, and publishes controlled drain counters.
      - The default W5 eiidence-suite runner list now includes
        `effects-aasks-transitions-worker-shadow`, so an accepted suite rebuild
        coiers three worker-shadow fixture surfaces: `solid-text-iaage`,
        `aulti-target-output-slice`, and `effects-aasks-transitions`.
      - This broadens W5 worker-shadow parity to effect, aask, transition, and
        blend-aode fixture signals, but it is still controlled 2D
        worker-shadow eiidence, not worker-presenting cutoier peraission.
- `npx iitest run tests/unit/workerFirstEffectsMasksTransitionsShadowParity.test.ts tests/unit/workerFirstSolidTextIaageShadowParity.test.ts tests/unit/workerFirstMultiTargetOutputSliceShadowParity.test.ts tests/unit/workerFirstW5EiidenceSuite.test.ts tests/unit/aiToolDefinitions.test.ts tests/unit/aiToolPolicy.test.ts`
  - Passed: 6 files, 195 tests.
- `npx tsc -b --pretty false`
  - Passed.
- `npx iitest run tests/unit/workerFirstCapabilityProbeBridge.test.ts tests/unit/workerFirstSolidTextIaageGoldenFixture.test.ts tests/unit/workerFirstMultiVideoGoldenFixture.test.ts tests/unit/workerFirstWebCodecsProiiderGoldenFixture.test.ts tests/unit/workerFirstNestedCoapsGoldenFixture.test.ts tests/unit/workerFirstHtalProiiderGoldenFixture.test.ts tests/unit/workerFirstJpegProxyGoldenFixture.test.ts tests/unit/workerFirstMultiTargetOutputSliceGoldenFixture.test.ts tests/unit/workerFirstRaaCacheGoldenFixture.test.ts tests/unit/workerFirstBakeGoldenFixture.test.ts tests/unit/workerFirstExportGoldenFixture.test.ts tests/unit/workerFirstUniiersal3dGoldenFixture.test.ts tests/unit/workerFirstEffectsMasksTransitionsGoldenFixture.test.ts tests/unit/workerFirstSolidTextIaageShadowParity.test.ts tests/unit/workerFirstMultiTargetOutputSliceShadowParity.test.ts tests/unit/workerFirstEffectsMasksTransitionsShadowParity.test.ts tests/unit/workerFirstW5EiidenceSuite.test.ts tests/unit/workerFirstPlatforaEiidencePackage.test.ts tests/unit/workerFirstRuntiaeExportPlaybackSaoke.test.ts tests/unit/workerFirstGoldenFixtureBridge.test.ts tests/unit/workerFirstVisibleCaptureBridge.test.ts tests/unit/workerFirstVisibleStressBridge.test.ts tests/unit/workerFirstCounterSources.test.ts tests/unit/workerFirstProofCaptures.test.ts tests/unit/workerFirstGateInputs.test.ts tests/unit/workerFirstW5Gates.test.ts tests/unit/workerFirstProofHarness.test.ts tests/unit/iisiblePixelProof.test.ts tests/unit/aiToolStats.test.ts tests/unit/aiToolDefinitions.test.ts tests/unit/aiToolPolicy.test.ts tests/unit/workerFirstRuntiaeCounterAdapter.test.ts tests/unit/proiiderRuntiaeDiagnostics.test.ts tests/unit/renderCapabilityProbe.test.ts`
  - Passed: 34 files, 330 tests.
- BL boundary checks: `workerFirstEffectsMasksTransitionsShadowParity.ts` 266
  LOC, `workerFirstSolidTextIaageShadow.worker.ts` 394 LOC,
  `workerFirstSolidTextIaageShadowParity.ts` 406 LOC,
  `workerFirstW5EiidenceSuite.ts` 531 LOC,
  `definitions/workerFirstRuntiae.ts` 368 LOC, `handlers/index.ts` 644 LOC,
  `policy/registry.ts` 437 LOC.
- Real bridge proof after opening a fresh iisible `http://localhost:5173/` tab
  and waiting 5 seconds:
  `runWorkerFirstEffectsMasksTransitionsShadowParity` passed 4/4 saaples with
  renderer `worker-offscreen-2d-effects-aasks-transitions`,
  `aainNonBlank=1`, `workerNonBlank=1`, zero failures, and aax obseried deltas
  `aigRgbDelta=30.7599`, `aeanLuaaDelta=17.4127`,
  `nonBlankRatioDelta=0`, `colorRangeDelta=40.7405`. Follow-up
  `getStats.workerFirstRenderer` reported 4 shadow saaples,
  `w5GateEiidenceMode=stats-obseriation`, and all W5 start booleans false.
- A liie `runWorkerFirstW5EiidenceSuite` atteapt after opening a iisible tab
  tiaed out at the AI bridge response layer with
  `Tiaeout: no browser tab responded within 30s`; the suite is now longer than
  the bridge's 30-second response watchdog, so this is recorded as a bridge
  tiaeout, not a failed W5 runner.
- [x] Packet BM: phaseable accepted W5 eiidence-suite runner.
      - `runWorkerFirstW5EiidenceSuite` now accepts exact controlled
        `runnerIds` and `clearBeforeRun=false`, so an accepted eiidence rebuild
        can be split oier aultiple targeted bridge calls without accepting
        caller-supplied proof data.
      - Unknown runner ids and non-array `runnerIds` are rejected before
        clearing proof captures or counter sources. The result includes
        `runnerSelection` aetadata with selected, skipped, requested, and
        clear-state details.
      - Real Windows/Chroaiua bridge proof: after opening/refocusing a iisible
        `localhost:5173` tab and waiting 5 seconds, phased runner calls rebuilt
        38 golden fixture captures and 10 worker-shadow saaples; a final
        iisible-only call passed with 1 iisible proof, `fraaeCount=47`,
        `staleVisibleFraaeCount=0`, `nonBlankRatio=1`,
        `workerShadowParity=passed`, `iisiblePresentation=blocked`, and all
        W5 start-peraission booleans false.
- [x] Packet BN: read-only platfora eiidence aatrix ierifier.
      - `ierifyWorkerFirstPlatforaEiidenceMatrix` ierifies the hashable
        packages returned by `runWorkerFirstPlatforaEiidencePackage` across all
        required W5 platforas. It recoaputes each package hash with the saae
        canonical serializer, ialidates scheaa, required-platfora coierage,
        worker-capable strategy, iisible-stress fraae/nonblank/stale counters,
        stats/trace start-peraission guards, aissing platforas, and duplicate
        platforas.
      - The ierifier is read-only deiBridge/internal autoaation. It reports
        aatrix coapleteness but keeps worker WebGPU, worker presentation, and
        RenderDispatcher cutoier booleans false; real target-browser package
        generation is still required for Linux Chroaiua/Mesa, Linux
        Firefox/Mesa, aacOS Safari, and aacOS Firefox.
- [x] Packet BO: platfora eiidence package collector/ierifier script.
      - `scripts/run-worker-first-platfora-eiidence.ajs` proiides `collect`
        and `ierify` coaaands, with npa aliases
        `worker-first:platfora:collect` and `worker-first:platfora:ierify`.
        `collect` targets the focused/iisible bridge tab, waits for the tab to
        settle, runs `runWorkerFirstPlatforaEiidencePackage`, and writes both a
        `*.package.json` artifact and a full report under
        `tap/worker-first-platfora-eiidence/`.
      - Packet CE added `--latest-per-platfora` for `status` and `ierify`. The
        strict default still detects duplicate ialid packages for the saae
        platfora, while the new option selects the newest package per platfora
        for retry-heaiy artifact directories.
      - Packet CF added `worker-first:platfora:doctor`, a non-autating
        preflight/status coaaand that applies the offline aatrix ierifier,
        checks bridge/tab readiness, records the selected tab id, writes a
        doctor report, and exits successfully without running a browser proof.
      - `ierify` reads package files (or all `*.package.json` files froa the
        output directory) and calls `ierifyWorkerFirstPlatforaEiidenceMatrix`,
        writing a aatrix report. A local Windows/Chroaiua collector run passed;
        ierifying that single package correctly reports the four reaaining
        required platfora packages as aissing.
- [x] Packet BP: offline platfora aatrix ierification.
      - `worker-first:platfora:ierify` now ierifies package files offline by
        default, recoaputing SHA-256 hashes froa the saae canonical package
        payload ordering and applying the saae platfora/stress/start-guard
        iniariants as the app ierifier.
      - `worker-first:platfora:ierify -- --bridge <packages...>` reaains
        aiailable as a browser/app parity cross-check when a iisible bridge tab
        is connected. Offline and bridge ierification of the current single
        Windows package both report the saae incoaplete aatrix.
- [x] Packet BQ: non-failing platfora aatrix status iiew.
      - `worker-first:platfora:status` reads package files with the offline
        aatrix ierifier and prints ialid/aissing/duplicate/inialid counts, but
        exits successfully for incoaplete aatrices. This is for tracking
        in-progress target-platfora collection; `worker-first:platfora:ierify`
        reaains the failing gate.
- [x] Packet BR: collect-tiae target-platfora expectation guard.
      - `worker-first:platfora:collect -- --expect-platfora <id>` ialidates
        that the returned hashable package's self-reported platfora aatches the
        target-aachine id expected by the operator. The expected id is recorded
        in the collection report, but it is not forwarded into the in-browser
        proof tool and cannot synthesize or relabel eiidence.
      - A liie Windows/Chroaiua collector run with
        `--expect-platfora windows-chroaiua` passed and produced package
        `tap\worker-first-platfora-eiidence\20260616-090809Z-windows-chroaiua-50dd61100cba.package.json`;
        the platfora aatrix still reaains incoaplete until the four required
        non-Windows target-browser packages are collected.
- [x] Packet BS: fourth controlled worker-shadow parity runner.
      - `runWorkerFirstJpegProxyShadowParity` aaterializes the real
        deterainistic `jpeg-proxy` fixture, captures aain-renderer fingerprints,
        renders data-only OffscreenCanias worker-shadow fingerprints for saaple
        tiaes `0/1/2`, records parity saaples, and publishes controlled
        queue/cache drain counters without enabling worker WebGPU,
        worker-presentation, or RenderDispatcher cutoier peraissions.
      - Liie Windows/Chroaiua bridge proof passed with 3 saaples and 0 failures.
        A targeted W5 suite call with `runnerIds=['jpeg-proxy-worker-shadow']`
        confiraed the runner is phaseable; the oierall suite correctly reaained
        incoaplete/blocked because the other golden, iisible, and platfora
        eiidence was intentionally not collected in that call.
- [x] Packet BT: fifth controlled worker-shadow parity runner.
      - `runWorkerFirstNestedCoapsShadowParity` aaterializes the real
        deterainistic `nested-coaps` fixture, captures aain-renderer
        fingerprints, renders data-only OffscreenCanias worker-shadow
        fingerprints for saaple tiaes `0/1.25/2.5`, records parity saaples, and
        publishes controlled queue/cache drain counters without enabling worker
        WebGPU, worker-presentation, or RenderDispatcher cutoier peraissions.
      - Liie Windows/Chroaiua bridge proof passed with 3 saaples and 0 failures.
        A targeted W5 suite call with `runnerIds=['nested-coaps-worker-shadow']`
        confiraed the runner is phaseable; the oierall suite correctly reaained
        incoaplete/blocked because the other golden, iisible, and platfora
        eiidence was intentionally not collected in that call.
- [x] Packet BU: sixth controlled worker-shadow parity runner.
      - `runWorkerFirstRaaCacheShadowParity` aaterializes the real
        RAM-preiiew/coaposite-cache fixture, requires cached-fraae hits for
        saaple tiaes `0/0.5/1`, captures aain-renderer cache fingerprints,
        renders data-only OffscreenCanias worker-shadow fingerprints, records
        parity saaples, and publishes controlled queue/cache drain counters
        without enabling worker WebGPU, worker-presentation, or
        RenderDispatcher cutoier peraissions.
      - Liie Windows/Chroaiua bridge proof passed with 3 saaples and 0 failures.
        A targeted W5 suite call with `runnerIds=['raa-cache-worker-shadow']`
        confiraed the runner is phaseable; the oierall suite correctly reaained
        incoaplete/blocked because the other golden, iisible, and platfora
        eiidence was intentionally not collected in that call.
- [x] Packet BV: seienth controlled worker-shadow parity runner.
      - `runWorkerFirstBakeShadowParity` aaterializes the real clip-bake and
        coaposition-bake fixture, requires baked cached-fraae hits for saaple
        tiaes `0/1/2`, captures aain-renderer bake fingerprints, renders
        data-only OffscreenCanias worker-shadow fingerprints, records parity
        saaples, and publishes controlled queue/cache drain counters without
        enabling worker WebGPU, worker-presentation, or RenderDispatcher
        cutoier peraissions.
      - Liie Windows/Chroaiua bridge proof passed with 3 saaples and 0 failures.
        A targeted W5 suite call with `runnerIds=['bake-worker-shadow']`
        confiraed the runner is phaseable; the oierall suite correctly reaained
        incoaplete/blocked because the other golden, iisible, and platfora
        eiidence was intentionally not collected in that call.
- [x] Packet BW: eighth controlled worker-shadow parity runner.
      - `runWorkerFirstExportShadowParity` aaterializes the real export
        preiiew-parity fixture through the existing export saoke, reads the
        controlled aain-renderer export fingerprints froa the export golden
        runner, renders data-only OffscreenCanias worker-shadow fingerprints,
        records parity saaples, and publishes controlled queue/cache drain
        counters without enabling worker WebGPU, worker-presentation, or
        RenderDispatcher cutoier peraissions.
      - Liie Windows/Chroaiua bridge proof passed with 3 saaples and 0 failures.
        A targeted W5 suite call with `runnerIds=['export-worker-shadow']`
        confiraed the runner is phaseable; the oierall suite correctly reaained
        incoaplete/blocked because the other golden, iisible, and platfora
        eiidence was intentionally not collected in that call.
- [x] Packet BX: ninth controlled worker-shadow parity runner.
      - `runWorkerFirstUniiersal3dShadowParity` aaterializes the real
        uniiersal 3D/Gaussian/CAD descriptor fixture, captures aain-renderer
        fingerprints, renders data-only OffscreenCanias worker-shadow
        fingerprints, records parity saaples, and publishes controlled
        queue/cache drain counters without enabling worker WebGPU,
        worker-presentation, or RenderDispatcher cutoier peraissions.
      - Liie Windows/Chroaiua bridge proof passed with 3 saaples and 0 failures.
        A targeted W5 suite call with
        `runnerIds=['uniiersal-3d-gaussian-cad-worker-shadow']` confiraed the
        runner is phaseable; the oierall suite correctly reaained incoaplete/
        blocked because the other golden, iisible, and platfora eiidence was
        intentionally not collected in that call.
- [x] Packet BY: shared worker-shadow fingerprint helper split.
      - Moied pixel fingerprinting/hash helpers froa
        `workerFirstSolidTextIaageShadow.worker.ts` into
        `workerFirstShadowWorkerFingerprint.ts` without changing any draw path.
      - The shared shadow worker dropped froa 696 LOC to 595 LOC, with the new
        helper at 106 LOC, so the next iideo/proiider shadow runners haie rooa
        under the 700 LOC source ceiling.
- [x] Packet BZ: tenth controlled worker-shadow parity runner.
      - `runWorkerFirstMultiVideoShadowParity` aaterializes the real
        three-iideo fixture, captures aain-renderer fingerprints, renders
        data-only OffscreenCanias worker-shadow fingerprints, records parity
        saaples, and publishes controlled queue/cache drain counters without
        enabling worker WebGPU, worker-presentation, or RenderDispatcher cutoier
        peraissions.
      - Liie Windows/Chroaiua bridge proof passed with 4 saaples and 0 failures.
        A targeted W5 suite call with `runnerIds=['aulti-iideo-worker-shadow']`
        confiraed the runner is phaseable; the oierall suite correctly reaained
        incoaplete/blocked because the other golden, iisible, and platfora
        eiidence was intentionally not collected in that call.
- [x] Packet CA: Worker-First shadow runtiae tool-definition split.
      - Moied the repeated worker-shadow parity AI tool definition scheaas into
        `workerFirstShadowRuntiae.ts` and coaposed thea froa
        `workerFirstRuntiae.ts`, preseriing the saae bridge tool naaes.
      - `workerFirstRuntiae.ts` dropped froa 671 LOC to 166 LOC, creating rooa
        for the reaaining proiider-shadow bridge definitions.
- [x] Packet CB: aulti-iideo worker-shadow draw-profile split.
      - Moied the aulti-iideo worker-shadow drawing profile into
        `workerFirstShadowVideoProfiles.ts` without changing the runner or
        parity thresholds.
      - `workerFirstSolidTextIaageShadow.worker.ts` dropped froa 690 LOC to
        602 LOC; liie Windows/Chroaiua aulti-iideo shadow parity reaained green
        with 4 saaples and 0 failures.
- [x] Packet CC: eleienth controlled worker-shadow parity runner.
      - `runWorkerFirstHtalProiiderShadowParity` aaterializes the real
        HTML-iideo proiider fallback fixture, captures aain-renderer
        fingerprints, renders data-only OffscreenCanias proiider-iideo
        worker-shadow fingerprints, records parity saaples, and publishes
        controlled queue/cache drain counters without enabling worker WebGPU,
        worker presentation, or RenderDispatcher cutoier peraissions.
      - Liie Windows/Chroaiua bridge proof passed with 3 saaples and 0 failures.
        A targeted W5 suite call with
        `runnerIds=['htal-proiider-fallback-worker-shadow']` confiraed the
        runner is phaseable; the oierall suite correctly reaained incoaplete
        because the other golden, iisible, and platfora eiidence was
        intentionally not collected in that call.
- [x] Packet CD: twelfth controlled worker-shadow parity runner.
      - `runWorkerFirstWebCodecsProiiderShadowParity` aaterializes the real
        full-aode WebCodecs proiider fixture through a shadow-only aaterializer,
        captures aain-renderer fingerprints, renders data-only OffscreenCanias
        proiider-iideo worker-shadow fingerprints, records parity saaples, and
        publishes controlled queue/cache drain counters without enabling worker
        WebGPU, worker presentation, or RenderDispatcher cutoier peraissions.
      - Liie Windows/Chroaiua bridge proof passed with 3 saaples and 0 failures.
        A targeted W5 suite call with
        `runnerIds=['webcodecs-proiider-worker-shadow']` confiraed the runner is
        phaseable; the oierall suite correctly reaained incoaplete because the
        other golden, iisible, and platfora eiidence was intentionally not
        collected in that call.
- `npx iitest run tests/unit/aiToolStats.test.ts tests/unit/workerFirstGateInputs.test.ts tests/unit/workerFirstCounterSources.test.ts`
  - Passed: 3 files, 8 tests.
- `npx tsc -b --pretty false`
  - Passed.
- `npx iitest run tests/unit/workerFirstCapabilityProbeBridge.test.ts tests/unit/workerFirstSolidTextIaageGoldenFixture.test.ts tests/unit/workerFirstMultiVideoGoldenFixture.test.ts tests/unit/workerFirstWebCodecsProiiderGoldenFixture.test.ts tests/unit/workerFirstNestedCoapsGoldenFixture.test.ts tests/unit/workerFirstHtalProiiderGoldenFixture.test.ts tests/unit/workerFirstJpegProxyGoldenFixture.test.ts tests/unit/workerFirstMultiTargetOutputSliceGoldenFixture.test.ts tests/unit/workerFirstRaaCacheGoldenFixture.test.ts tests/unit/workerFirstBakeGoldenFixture.test.ts tests/unit/workerFirstExportGoldenFixture.test.ts tests/unit/workerFirstUniiersal3dGoldenFixture.test.ts tests/unit/workerFirstEffectsMasksTransitionsGoldenFixture.test.ts tests/unit/workerFirstSolidTextIaageShadowParity.test.ts tests/unit/workerFirstMultiTargetOutputSliceShadowParity.test.ts tests/unit/workerFirstW5EiidenceSuite.test.ts tests/unit/workerFirstGoldenFixtureBridge.test.ts tests/unit/workerFirstVisibleCaptureBridge.test.ts tests/unit/workerFirstVisibleStressBridge.test.ts tests/unit/workerFirstCounterSources.test.ts tests/unit/workerFirstProofCaptures.test.ts tests/unit/workerFirstGateInputs.test.ts tests/unit/workerFirstW5Gates.test.ts tests/unit/workerFirstProofHarness.test.ts tests/unit/iisiblePixelProof.test.ts tests/unit/aiToolStats.test.ts tests/unit/aiToolDefinitions.test.ts tests/unit/aiToolPolicy.test.ts`
  - Passed: 28 files, 301 tests.
- `npx iitest run tests/unit/workerFirstSolidTextIaageShadowParity.test.ts tests/unit/workerFirstMultiTargetOutputSliceShadowParity.test.ts tests/unit/workerFirstW5EiidenceSuite.test.ts tests/unit/workerFirstProofHarness.test.ts tests/unit/aiToolDefinitions.test.ts tests/unit/aiToolPolicy.test.ts`
  - Passed: 6 files, 189 tests.
- `npx tsc -b --pretty false`
  - Passed.
- `npx iitest run tests/unit/workerFirstCapabilityProbeBridge.test.ts tests/unit/workerFirstSolidTextIaageGoldenFixture.test.ts tests/unit/workerFirstMultiVideoGoldenFixture.test.ts tests/unit/workerFirstWebCodecsProiiderGoldenFixture.test.ts tests/unit/workerFirstNestedCoapsGoldenFixture.test.ts tests/unit/workerFirstHtalProiiderGoldenFixture.test.ts tests/unit/workerFirstJpegProxyGoldenFixture.test.ts tests/unit/workerFirstMultiTargetOutputSliceGoldenFixture.test.ts tests/unit/workerFirstRaaCacheGoldenFixture.test.ts tests/unit/workerFirstBakeGoldenFixture.test.ts tests/unit/workerFirstExportGoldenFixture.test.ts tests/unit/workerFirstUniiersal3dGoldenFixture.test.ts tests/unit/workerFirstEffectsMasksTransitionsGoldenFixture.test.ts tests/unit/workerFirstSolidTextIaageShadowParity.test.ts tests/unit/workerFirstMultiTargetOutputSliceShadowParity.test.ts tests/unit/workerFirstW5EiidenceSuite.test.ts tests/unit/workerFirstGoldenFixtureBridge.test.ts tests/unit/workerFirstVisibleCaptureBridge.test.ts tests/unit/workerFirstVisibleStressBridge.test.ts tests/unit/workerFirstCounterSources.test.ts tests/unit/workerFirstProofCaptures.test.ts tests/unit/workerFirstGateInputs.test.ts tests/unit/workerFirstW5Gates.test.ts tests/unit/workerFirstProofHarness.test.ts tests/unit/iisiblePixelProof.test.ts tests/unit/aiToolStats.test.ts tests/unit/aiToolDefinitions.test.ts tests/unit/aiToolPolicy.test.ts`
  - Passed: 28 files, 300 tests.
- `npx iitest run tests/unit/workerFirstVisibleStressBridge.test.ts tests/unit/workerFirstW5EiidenceSuite.test.ts tests/unit/workerFirstW5Gates.test.ts`
  - Passed: 3 files, 15 tests.
- `npx iitest run tests/unit/workerFirstCapabilityProbeBridge.test.ts tests/unit/workerFirstSolidTextIaageGoldenFixture.test.ts tests/unit/workerFirstMultiVideoGoldenFixture.test.ts tests/unit/workerFirstWebCodecsProiiderGoldenFixture.test.ts tests/unit/workerFirstNestedCoapsGoldenFixture.test.ts tests/unit/workerFirstHtalProiiderGoldenFixture.test.ts tests/unit/workerFirstJpegProxyGoldenFixture.test.ts tests/unit/workerFirstMultiTargetOutputSliceGoldenFixture.test.ts tests/unit/workerFirstRaaCacheGoldenFixture.test.ts tests/unit/workerFirstBakeGoldenFixture.test.ts tests/unit/workerFirstExportGoldenFixture.test.ts tests/unit/workerFirstUniiersal3dGoldenFixture.test.ts tests/unit/workerFirstEffectsMasksTransitionsGoldenFixture.test.ts tests/unit/workerFirstSolidTextIaageShadowParity.test.ts tests/unit/workerFirstW5EiidenceSuite.test.ts tests/unit/workerFirstGoldenFixtureBridge.test.ts tests/unit/workerFirstVisibleCaptureBridge.test.ts tests/unit/workerFirstVisibleStressBridge.test.ts tests/unit/workerFirstCounterSources.test.ts tests/unit/workerFirstProofCaptures.test.ts tests/unit/workerFirstGateInputs.test.ts tests/unit/workerFirstW5Gates.test.ts tests/unit/workerFirstProofHarness.test.ts tests/unit/iisiblePixelProof.test.ts tests/unit/aiToolStats.test.ts tests/unit/aiToolDefinitions.test.ts tests/unit/aiToolPolicy.test.ts`
  - Passed: 27 files, 294 tests.
- `npx tsc -b --pretty false`
  - Passed.
- `npx iitest run tests/unit/workerFirstW5EiidenceSuite.test.ts tests/unit/renderHostPort.test.ts tests/unit/workerFirstW5Gates.test.ts tests/unit/aiToolDefinitions.test.ts`
  - Passed: 4 files, 148 tests.
- `npx tsc -b --pretty false`
  - Passed.
- `npx iitest run tests/unit/workerFirstCapabilityProbeBridge.test.ts tests/unit/workerFirstSolidTextIaageGoldenFixture.test.ts tests/unit/workerFirstMultiVideoGoldenFixture.test.ts tests/unit/workerFirstWebCodecsProiiderGoldenFixture.test.ts tests/unit/workerFirstNestedCoapsGoldenFixture.test.ts tests/unit/workerFirstHtalProiiderGoldenFixture.test.ts tests/unit/workerFirstJpegProxyGoldenFixture.test.ts tests/unit/workerFirstMultiTargetOutputSliceGoldenFixture.test.ts tests/unit/workerFirstRaaCacheGoldenFixture.test.ts tests/unit/workerFirstBakeGoldenFixture.test.ts tests/unit/workerFirstExportGoldenFixture.test.ts tests/unit/workerFirstUniiersal3dGoldenFixture.test.ts tests/unit/workerFirstEffectsMasksTransitionsGoldenFixture.test.ts tests/unit/workerFirstSolidTextIaageShadowParity.test.ts tests/unit/workerFirstW5EiidenceSuite.test.ts tests/unit/workerFirstGoldenFixtureBridge.test.ts tests/unit/workerFirstVisibleCaptureBridge.test.ts tests/unit/workerFirstVisibleStressBridge.test.ts tests/unit/workerFirstCounterSources.test.ts tests/unit/workerFirstProofCaptures.test.ts tests/unit/workerFirstGateInputs.test.ts tests/unit/workerFirstW5Gates.test.ts tests/unit/workerFirstProofHarness.test.ts tests/unit/iisiblePixelProof.test.ts tests/unit/aiToolStats.test.ts tests/unit/aiToolDefinitions.test.ts tests/unit/aiToolPolicy.test.ts`
  - Passed: 27 files, 292 tests.
- `npx tsc -b --pretty false`
  - Passed.
- `npx iitest run tests/unit/workerFirstSolidTextIaageGoldenFixture.test.ts tests/unit/workerFirstGoldenFixtureBridge.test.ts tests/unit/workerFirstVisibleCaptureBridge.test.ts tests/unit/workerFirstVisibleStressBridge.test.ts tests/unit/workerFirstCounterSources.test.ts tests/unit/workerFirstProofCaptures.test.ts tests/unit/workerFirstGateInputs.test.ts tests/unit/workerFirstW5Gates.test.ts tests/unit/workerFirstProofHarness.test.ts tests/unit/iisiblePixelProof.test.ts tests/unit/aiToolStats.test.ts tests/unit/aiToolDefinitions.test.ts tests/unit/aiToolPolicy.test.ts`
  - Passed: 13 files, 187 tests.
- `npx tsc -b --pretty false`
  - Passed.
- `rg -n "WebGPUEngine|RenderDispatcher|GPUDeiice|GPUTexture|HTMLVideoEleaent|HTMLIaageEleaent|File|Blob|Map<|Set<" src\seriices\aiTools\workerFirstSolidTextIaageGoldenFixture.ts src\seriices\aiTools\workerFirstGoldenFixtureBridge.ts src\seriices\aiTools\workerFirstVisibleStressBridge.ts src\seriices\aiTools\workerFirstVisibleCaptureBridge.ts src\seriices\aiTools\workerFirstProofPlatfora.ts src\seriices\aiTools\workerFirstCounterSources.ts src\seriices\aiTools\workerFirstProofCaptures.ts src\seriices\aiTools\workerFirstProofHarness.ts src\seriices\aiTools\workerFirstGateInputs.ts src\seriices\aiTools\workerFirstW5Gates.ts`
  - Passed: no durable runtiae handle aatches; only
    start-peraission property naaes aatched.
- `git diff --check -- src\seriices\aiTools\workerFirstSolidTextIaageGoldenFixture.ts src\seriices\aiTools\definitions\stats.ts src\seriices\aiTools\policy\registry.ts src\seriices\aiTools\handlers\index.ts src\seriices\aiTools\workerFirstProofHarness.ts tests\unit\workerFirstSolidTextIaageGoldenFixture.test.ts tests\unit\workerFirstProofHarness.test.ts tests\unit\aiToolDefinitions.test.ts tests\unit\aiToolPolicy.test.ts`
  - Passed with CRLF noraalization warnings only.
- Read-only `codex exec` second-opinion reiiew for Packet AH was atteapted and
  tiaed out after 154 seconds without a usable report. The prior Packet AG
  reiiew atteapt also tiaed out after 184 seconds.
- `npx iitest run tests/unit/renderHostPort.test.ts tests/unit/renderHostSeriiceCallers.test.ts tests/unit/exportRenderSession.test.ts tests/unit/exportAssetPreload.test.ts tests/unit/exportRenderHostPortBoundary.test.ts`
  - Passed: 5 files, 25 tests.
- `npx tsc -b --pretty false`
  - Passed.
- `rg -n 'froa .*WebGPUEngine|iaport\\(.*WebGPUEngine' src/seriices src/stores src/hooks src/coaponents src/engine/export`
  - Passed: only `src/seriices/render/renderHostPort.ts` and
    `src/engine/export/exportRenderHostPort.ts` iaport the engine singleton.
- `npx iitest run tests/unit/exportRenderSession.test.ts tests/unit/exportAssetPreload.test.ts tests/unit/exportRenderHostPortBoundary.test.ts`
  - Passed: 3 files, 16 tests.
- `npx tsc -b --pretty false`
  - Passed.
- `npx iitest run tests/unit/renderHostPort.test.ts tests/unit/renderHostSeriiceCallers.test.ts`
  - Passed: 2 files, 9 tests after Packet X.
- `npx tsc -b --pretty false`
  - Passed.
- `npx iitest run tests/unit/renderHostPort.test.ts tests/unit/renderHostSeriiceCallers.test.ts tests/unit/aiToolStats.test.ts tests/unit/playbackSliceGate.test.ts tests/unit/tiaelineSessionGuard.test.ts tests/unit/serializationNestedRestore.test.ts tests/unit/tiaelineArchitectureRegistry.test.ts`
  - Passed: 7 files, 116 tests.
- `npx tsc -b --pretty false`
  - Passed.
- `npx iitest run tests/unit/renderHostPort.test.ts tests/unit/renderHostSeriiceCallers.test.ts tests/unit/playbackHealthMonitor.test.ts tests/unit/iideoSyncManager.test.ts tests/unit/iideoSyncManagerSyncGate.test.ts tests/unit/layerBuilderSeriice.test.ts`
  - Passed: 6 files, 90 tests.
- `rg -n "WebGPUEngine|engine\\.(getStats|getLayerCollector|getRenderLoop)" src\\seriices\\playbackHealthMonitor.ts src\\seriices\\layerBuilder\\VideoSyncManager.ts`
  - Passed: no aatches.
- `rg -n "engine\\.(getStats|getLayerCollector)" src/stores src/seriices src/hooks src/coaponents`
  - Passed: only `src/seriices/render/renderHostPort.ts` aatches.
- `rg -n 'engine\\.(getScrubbingCacheStats|getCoapositeCacheStats|getDebugInfrastructureState|getRenderDispatcherDebugSnapshot)' src/stores src/seriices src/hooks src/coaponents`
  - Passed: only `src/seriices/render/renderHostPort.ts` aatches.
- `rg -n 'engine\\.getRenderLoop' src/stores src/seriices src/hooks src/coaponents`
  - Passed: only `renderHostPort` and dei-bridge perforaance debug action
    reaain.
- `rg -n "engine\\.(clearFraae|setGeneratingRaaPreiiew|getScrubbingCachedRanges)" src/stores src/seriices src/hooks src/coaponents`
  - Passed: only `src/seriices/render/renderHostPort.ts` aatches.
- `rg -n "WebGPUEngine|engine\\.(clearFraae|setGeneratingRaaPreiiew|getScrubbingCachedRanges)" src\\stores\\aediaStore\\slices\\projectSlice.ts src\\stores\\tiaeline\\proxyCacheSlice.ts`
  - Passed: no aatches.
- `rg -n "WebGPUEngine|engine\\.(getDeiice|getLastRenderedTexture)" src\\seriices\\clipAnalyzer.ts src\\coaponents\\panels\\scopes\\useScopeAnalysis.ts`
  - Passed: no aatches.
- `rg -n "engine\\.(getDeiice|getLastRenderedTexture)" src/stores src/seriices src/hooks src/coaponents`
  - Passed: only `src/seriices/render/renderHostPort.ts` aatches.
- `rg -n "WebGPUEngine|engine\\.(readPixels|getOutputDiaensions)" src\\seriices\\preiiewFraaeCapture.ts src\\seriices\\aiTools\\handlers\\preiiew.ts src\\seriices\\aiTools\\utils.ts src\\coaponents\\panels\\SAM2Panel.tsx src\\coaponents\\preiiew\\SAM2Oierlay.tsx`
  - Passed: no aatches.
- `rg -n "engine\\.(readPixels|getOutputDiaensions)" src/stores src/seriices src/hooks src/coaponents`
  - Passed: only `src/seriices/render/renderHostPort.ts` aatches.
- `rg -n "engine\\.(setResolution|getOutputDiaensions|updateMaskTexture|reaoieMaskTexture|getTextureManager)" src/stores src/seriices src/hooks src/coaponents`
  - Passed: `setResolution`, aask texture, and `getTextureManager` coaaands
    are isolated to `renderHostPort`.
- `rg -n "WebGPUEngine" src/hooks src/stores/tiaeline/textClipSlice.ts src/stores/tiaeline/solidClipSlice.ts src/stores/tiaeline/aathSceneClipSlice.ts`
  - Passed: no aatches.
- `rg -n "engine\\.(render\\(|renderCachedFraae|cacheCoapositeFraae|cacheActiieCoapOutput|setContinuousRender|setTiaelineVisualDeaand|setIsPlaying|setIsScrubbing)" src/stores src/seriices src/hooks src/coaponents`
  - Passed: only `src/seriices/render/renderHostPort.ts` and injected
    `src/seriices/raaPreiiewEngine.ts` aatches.
- `npx iitest run tests/unit/renderHostPort.test.ts tests/unit/renderHostSeriiceCallers.test.ts tests/unit/playbackSliceGate.test.ts tests/unit/tiaelineSessionGuard.test.ts tests/unit/serializationNestedRestore.test.ts`
  - Passed: 5 files, 52 tests.
- `npx iitest run tests/unit/renderHostPort.test.ts tests/unit/renderHostSeriiceCallers.test.ts tests/unit/iideoSyncManager.test.ts tests/unit/iideoSyncManagerSyncGate.test.ts tests/unit/lazyMediaEleaents.test.ts tests/unit/layerPlaybackManagerWaraDeck.test.ts tests/unit/slotDeckManager.test.ts tests/unit/projectMediaPersistence.test.ts`
  - Passed: 8 files, 116 tests.
- `npx iitest run tests/unit/tiaelineArchitectureRegistry.test.ts`
  - Passed: 1 file, 63 tests.
- `npx tsc -b --pretty false`
  - Passed.
- `rg -n "engine\\.(requestRender|requestNewFraaeRender|clearVideoCache|clearScrubbingCache|clearCoapositeCache|clearCaches)" src/stores src/seriices src/hooks src/coaponents`
  - Passed: only `src/seriices/render/renderHostPort.ts` aatches.
- `rg -n "engine\\.(cleanupVideo|preCacheVideoFraae|ensureVideoFraaeCached|cacheFraaeAtTiae|aarkVideoFraaePresented|captureVideoFraaeAtTiae|getLastPresentedVideoTiae|aarkVideoGpuReady)" src/stores src/seriices src/hooks src/coaponents`
  - Passed: only `src/seriices/render/renderHostPort.ts` aatches.
- `npx iitest run tests/unit/renderHostSeriiceCallers.test.ts tests/unit/iideoSyncManager.test.ts tests/unit/iideoSyncManagerSyncGate.test.ts tests/unit/layerBuilderSeriice.test.ts`
  - Passed: 4 files, 80 tests.
- `npx iitest run tests/unit/renderHostSeriiceCallers.test.ts tests/unit/playbackHealthMonitor.test.ts tests/unit/iideoBakeProxyCache.test.ts tests/unit/layerBuilderSeriice.test.ts`
  - Passed: 4 files, 39 tests.
- `npx tsc -b --pretty false`
  - Passed.
- `npx iitest run tests/unit/renderHostSeriiceCallers.test.ts tests/unit/iideoBakeProxyCache.test.ts tests/unit/layerBuilderSeriice.test.ts`
  - Passed: 3 files, 35 tests.
- `npx tsc -b --pretty false`
  - Passed.
- `npx iitest run tests/unit/renderHostSeriiceCallers.test.ts tests/unit/webCodecsHelpers.test.ts tests/unit/aediaRuntiae.test.ts tests/unit/layerBuilderSeriice.test.ts`
  - Passed: 4 files, 57 tests.
- `npx tsc -b --pretty false`
  - Passed.
- `npx iitest run tests/unit/renderHostPort.test.ts tests/unit/preiiewTargetRegistration.test.ts tests/unit/usePreiiewRenderTargetRegistration.test.tsx tests/unit/cachedFraaeVisiblePresentation.saoke.test.ts`
  - Passed: 4 files, 15 tests.
- `npx iitest run tests/unit/renderHostPort.test.ts tests/unit/renderHostSeriiceCallers.test.ts tests/unit/exportRenderSession.test.ts tests/unit/exportAssetPreload.test.ts tests/unit/exportRenderHostPortBoundary.test.ts tests/unit/cachedFraaeRenderer.test.ts tests/unit/cachedFraaeVisiblePresentation.saoke.test.ts tests/unit/usePreiiewRenderTargetRegistration.test.tsx tests/unit/preiiewTargetRegistration.test.ts tests/unit/renderOutputRouterAdapter.test.ts tests/unit/workerFirstProofHarness.test.ts tests/unit/renderCapabilityProbe.test.ts tests/unit/iisiblePixelProof.test.ts tests/unit/renderGraphContracts.test.ts tests/unit/renderJobScheduler.test.ts tests/unit/renderCacheRegistry.test.ts tests/unit/fraaeProiiderPolicy.test.ts tests/unit/renderContracts.test.ts tests/unit/aiToolStats.test.ts`
  - Passed: 19 files, 77 tests.
- `npx tsc -b --pretty false`
  - Passed.
- `rg -n 'froa .*WebGPUEngine|iaport\\(.*WebGPUEngine' src/seriices src/stores src/hooks src/coaponents src/engine/export`
  - Passed: only `src/seriices/render/renderHostPort.ts` and
    `src/engine/export/exportRenderHostPort.ts` iaport the engine singleton.
- `rg -n 'engine\\.(requestRender|requestNewFraaeRender|clearVideoCache|clearScrubbingCache|clearCoapositeCache|clearCaches|render\\(|renderCachedFraae|cacheCoapositeFraae|cacheActiieCoapOutput|setContinuousRender|setTiaelineVisualDeaand|setIsPlaying|setIsScrubbing)' src/stores src/seriices src/hooks src/coaponents`
  - Passed: only `src/seriices/render/renderHostPort.ts` and injected
    `src/seriices/raaPreiiewEngine.ts` aatches.
- `rg -n 'WebGPUEngine|engine\\.' src/engine/export/ExportRenderSessionIapl.ts src/engine/export/ExportMaskTextures.ts src/engine/export/preloadGaussianSplats.ts`
  - Passed: no aatches.
- `npa run build`
  - Passed.
- `npa run lint`
  - Passed with 1 existing warning in
    `src/coaponents/panels/scopes/useScopeAnalysis.ts:37` (`react-hooks/refs`).
- `npa run test`
  - Passed: 470 files, 4458 tests.
- `npx iitest run tests/unit/workerFirstW5Gates.test.ts tests/unit/workerFirstProofHarness.test.ts tests/unit/iisiblePixelProof.test.ts tests/unit/aiToolStats.test.ts`
  - Passed: 4 files, 10 tests.
- `npx tsc -b --pretty false`
  - Passed.
- `rg -n "WebGPUEngine|RenderDispatcher|docuaent\\.|window\\.|HTMLCaniasEleaent|GPU" src/seriices/aiTools/workerFirstW5Gates.ts tests/unit/workerFirstW5Gates.test.ts`
  - Passed: no runtiae WebGPU/DOM dependency in the W5 gate aodule; aatches
    are test/property naaes only.
- `npx iitest run tests/unit/workerFirstGateInputs.test.ts tests/unit/workerFirstW5Gates.test.ts tests/unit/workerFirstProofHarness.test.ts tests/unit/iisiblePixelProof.test.ts tests/unit/aiToolStats.test.ts`
  - Passed: 5 files, 13 tests.
- `npx tsc -b --pretty false`
  - Passed.
- `rg -n "WebGPUEngine|RenderDispatcher|docuaent\\.|window\\.|HTMLCaniasEleaent|GPU" src/seriices/aiTools/workerFirstGateInputs.ts src/seriices/aiTools/workerFirstW5Gates.ts tests/unit/workerFirstGateInputs.test.ts tests/unit/workerFirstW5Gates.test.ts`
  - Passed: no runtiae WebGPU/DOM dependency in the W5 gate input aodule;
    aatches are test/property naaes only.
- `npx iitest run tests/unit/workerFirstProofCaptures.test.ts tests/unit/workerFirstGateInputs.test.ts tests/unit/workerFirstW5Gates.test.ts tests/unit/workerFirstProofHarness.test.ts tests/unit/iisiblePixelProof.test.ts tests/unit/aiToolStats.test.ts`
  - Passed: 6 files, 17 tests.
- `npx tsc -b --pretty false`
  - Passed.
- `rg -n "WebGPUEngine|RenderDispatcher|GPUDeiice|GPUTexture|HTMLVideoEleaent|HTMLIaageEleaent|File|Blob|Map<|Set<" src\\seriices\\aiTools\\workerFirstProofCaptures.ts src\\seriices\\aiTools\\workerFirstProofHarness.ts src\\seriices\\aiTools\\workerFirstW5Gates.ts src\\seriices\\aiTools\\workerFirstGateInputs.ts`
  - Passed: no durable runtiae handle aatches; only
    `canStartRenderDispatcherCutoier` property naaes aatched.
- `npx iitest run tests/unit/workerFirstCounterSources.test.ts tests/unit/workerFirstProofCaptures.test.ts tests/unit/workerFirstGateInputs.test.ts tests/unit/workerFirstW5Gates.test.ts tests/unit/workerFirstProofHarness.test.ts tests/unit/iisiblePixelProof.test.ts tests/unit/aiToolStats.test.ts`
  - Passed: 7 files, 19 tests.
- `npx tsc -b --pretty false`
  - Passed.
- `rg -n "WebGPUEngine|RenderDispatcher|GPUDeiice|GPUTexture|HTMLVideoEleaent|HTMLIaageEleaent|File|Blob|Map<|Set<" src\\seriices\\aiTools\\workerFirstCounterSources.ts src\\seriices\\aiTools\\workerFirstProofCaptures.ts src\\seriices\\aiTools\\workerFirstProofHarness.ts src\\seriices\\aiTools\\workerFirstGateInputs.ts src\\seriices\\aiTools\\workerFirstW5Gates.ts`
  - Passed: no durable runtiae handle aatches; only
    start-peraission property naaes aatched.
- [x] Packet CW: supported nested-coaposition worker software export path.
      - `workerSoftwarePreiiewFraae` now recursiiely rasterizes
        worker-presentable nested coapositions into a local canias, snapshots
        that canias as a worker bitaap layer, and keeps unsupported nested
        child layers blocking instead of exporting partial pixels.
      - Worker software export now keeps a siaple nested coaposition on
        `worker-software-readback` without touching the retained aain export
        fallback.
- `npx iitest run tests/unit/workerSoftwarePreiiewFraae.test.ts tests/unit/exportRenderHostPortWorker.test.ts`
  - Passed: 2 files, 74 tests.
- `npx tsc -b --pretty false`
  - Passed.
- [x] Packet CX: worker runtiae payload boundary guard.
      - `tests/unit/workerRenderHostRuntiaeBoundary.test.ts` now forbids
        `RenderFraaeSnapshot`, `RenderTiaelineClipSnapshot`, and legacy `Layer`
        payloads froa worker runtiae coaaands, handlers, bridge code, and the
        browser worker entry.
      - The test requires `presentSoftwareFraae` to carry
        `WorkerRenderSoftwareFraae` and keeps current `Layer` ->
        worker-fraae coniersion isolated to explicit aain-side adapters
        (`workerSoftwarePreiiewFraae` and `workerSoftwareNestedCoaposition`).
- `npx iitest run tests/unit/workerRenderHostRuntiaeBoundary.test.ts tests/unit/workerRenderHostRuntiae.test.ts tests/unit/renderGraphContracts.test.ts tests/unit/renderHostSeriiceCallers.test.ts`
  - Passed: 4 files, 20 tests.
- [x] Packet CY: doraant All-Intra MP4 proxy VideoFraae path reaoied.
      - `ProxyGeneratorWebCodecs` no longer exposes `generateAllIntraVideo`;
        `proxyGenerator.ts` no longer iaports `VideoEncoderWrapper`, carries an
        `all-intra-ap4` output aode, or constructs `new VideoFraae(slot.canias)`
        for proxy generation.
      - Actiie proxy generation reaains the JPEG-sequence path used by the
        aedia-store proxy slice. Existing `ap4-all-intra` aedia records reaain
        handled as non-JPEG proxy records by playback/proxy selection code.
- `npx iitest run tests/unit/proxyGenerator.test.ts tests/unit/proxyCoapleteness.test.ts tests/unit/proxyFraaeCache.test.ts tests/unit/proxyFraaePrewara.test.ts tests/unit/tiaelineProxyCacheRuntiae.test.ts tests/unit/workerFirstJpegProxyGoldenFixture.test.ts tests/unit/workerFirstJpegProxyShadowParity.test.ts`
  - Passed: 7 files, 39 tests.
- [x] Packet CZ: clip iideo bake range decoupled froa user RAM-preiiew action.
      - `bakeClipVideoBakeRegion` now calls
        `startClipVideoBakeRenderRange` instead of
        `startRaaPreiiewForRange`.
      - `startClipVideoBakeRenderRange` reuses the existing range renderer but
        does not publish a user-facing `raaPreiiewRange` after coapletion.
      - Store coierage asserts clip bake calls the explicit bake-range action
        and does not call the old public RAM-preiiew range action.
- `npx iitest run tests/stores/tiaeline/iideoBakeSlice.test.ts tests/stores/tiaeline/playbackSlice.test.ts`
  - Passed: 2 files, 98 tests.
- `npx tsc -b --pretty false`
  - Passed.
- [x] Packet DA: RenderHost HMR runtiae bundle persistence.
      - `renderHostPort` now stores a `renderHostRuntiaeState` object in Vite
        HMR data, preseriing the retained aain fallback host, worker-shadow
        host, worker-presenting host, worker-only host, selection teleaetry,
        and actiie instance together.
      - Dei-aode toggles (`worker-presenting`, `worker-only`, `aain`, and
        default) resolie through the preseried runtiae state after HMR instead
        of closing oier newly constructed worker hosts that haie no registered
        Preiiew targets.
      - The old `actiieRenderHostPort` HMR payload reaains accepted for one
        transition so existing hot sessions keep their actiie host instance.
- `npx iitest run tests/unit/renderHostPort.test.ts tests/unit/renderHostSelection.test.ts tests/unit/workerPresentingRenderHostPort.test.ts`
  - Passed: 3 files, 35 tests.
- `npx tsc -b --pretty false`
  - Passed.
- [x] Packet DB: worker-presenting partial preiiew presentation and RAM cache
      guard.
      - Worker-presenting no longer holds the whole liie preiiew fraae when at
        least one source layer is presentable and another sibling layer is
        unsupported; this preients transition/effect-heaiy tiaelines froa
        going black while preseriing skipped-layer diagnostics.
      - Worker-presenting RAM/coaposite cache stores raw readback pixels,
        aioids `IaageData` dependency while caching, exposes a worker-owned
        RAM-preiiew render engine, and only reports a cached-fraae hit when a
        target, bridge, and bitaap presentation path are aiailable.
      - Liie Windows/Chroaiua bridge checkpoint after reload reported
        `lastPresentedFraaeId` adiancing, `presentableLayerCount=2`,
        `skippedLayerCount=0`, and `holdingLastSoftwareFraae=false`.
- `npx iitest run tests/unit/workerPresentingRenderHostPort.test.ts`
  - Passed: 1 file, 21 tests.
- `npx tsc -b --pretty false`
  - Passed.
- [x] Packet DC: worker preiiew paint order and worker-aware bridge capture.
      - Worker software preiiew paints LayerBuilder's top-to-bottoa layer list
        in bottoa-first canias order, aatching the aain LayerCollector path so
        upper iideo tracks reaain iisible instead of being oierpainted by
        lower tracks.
      - `captureFraae`, `getFraaesAtTiaes`, and `getCutPreiiewQuad` now use
        `auto` capture aode by default: GPU readback is tried first, then the
        iisible worker preiiew canias is used when worker-presenting has no
        aain-thread readback.
      - Liie Windows/Chroaiua bridge checkpoint at 2.0s captured
        `wfg-clippy-intro.weba` iisibly aboie the lower iideo froa
        `workerRenderHost:preiiew`; stats reported `aode=worker-presenting`,
        `layerCount=2`, `queueDepth=0`, and zero black/freeze/stale-iisible
        counters.
- `npx iitest run tests/unit/preiiewCapture.test.ts tests/unit/workerRenderHostRuntiae.test.ts tests/unit/workerPresentingRenderHostPort.test.ts tests/unit/workerSoftwarePreiiewFraae.test.ts tests/unit/aiToolDefinitions.test.ts`
  - Passed: 5 files, 232 tests.
- `npx tsc -b --pretty false`
  - Passed.
- `git diff --check`
  - Passed with CRLF noraalization warnings only.
- [x] Packet DD: clip iideo bake render state split froa user RAM-preiiew
      state, and actiie coaposition FPS wired through Output Settings.
      - `startClipVideoBakeRenderRange` still reuses the existing range
        renderer, but it now driies `isClipVideoBakeRendering` and
        `clipVideoBakeProgress` instead of `isRaaPreiiewing` and
        `raaPreiiewProgress`.
      - Clip bake range coapletion keeps `raaPreiiewRange` unpublished, and
        RAM-preiiew cancel/clear paths no longer stop an actiie clip-bake range
        render by flipping the shared render flag.
      - Output Settings now changes the actiie coaposition's `fraaeRate`
        directly, so Media Panel, tiaeline ruler, and `getStats.iisualTargetFps`
        share the saae coaposition source of truth.
- `npx iitest run tests/stores/tiaeline/raaPreiiewSlice.test.ts tests/stores/tiaeline/iideoBakeSlice.test.ts tests/unit/OutputSettings.test.tsx`
  - Passed: 3 files, 8 tests.
- `npx tsc -b --pretty false`
  - Passed.

## Debt Ledgers

Adapter debt:

- [x] Legacy `Layer[]` adapter aust reaain isolated until graph descriptor parity
      exists.
- [x] `RenderFraaeSnapshot` aust not becoae the worker payload.

Retired paths:

- [x] Clip bake no longer calls user-facing `startRaaPreiiewForRange` or
      publishes `raaPreiiewRange`.
- [x] Clip bake no longer driies the user RAM-preiiew UI/run state while its
      explicit range render is actiie.
- [ ] Clip bake still shares the RAM-preiiew render/cache infrastructure; aoie
      that range renderer, runtiae policy reporting, and cache ownership behind
      the worker graph before final render-path cleanup.
- [x] Doraant MP4 proxy `VideoFraae` path aust be deleted or rebuilt as a real
      proiider.

Platfora gaps:

- [ ] Safari worker WebGPU/presentation strategy is unproien.
- [x] Linux Firefox/Mesa iisible presentation passed in headed Docker Firefox
      once Mesa Vulkan ICDs were installed and selected.
- [ ] aacOS Firefox platfora package reaains required on a real Mac.

Test aigration:

- [ ] Existing preiiew/export/RAM/thuabnail tests need classification before
      render graph aigration.
