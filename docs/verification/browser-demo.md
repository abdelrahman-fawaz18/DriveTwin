# Recorded trip verification

## Montréal trip comparison

The [public demo](https://abdelrahman-elsayed.com/demos/drivetwin/) plays two SUMO recordings of the same bus on the route from Gare Centrale to Parc La Fontaine. Both runs begin at 11.6% charge. Their observations match through 0:30, when playback pauses for a decision.

![Battery histories for the two Montréal trips with a 10% reserve.](../engineering/figures/montreal-outcomes.svg)

| Observation | Charge | Continue |
|---|---:|---:|
| Minimum charge | 10.7202% | 9.5969% |
| Arrival charge | 10.7415% | 9.6182% |
| Battery transfer | 4.191667 kWh | 0 kWh |
| Trip duration | 11:36 | 8:36 |

| Trip time | Event |
|---|---|
| 0:30 | The public player presents the two choices. |
| 0:37 | The charging branch records approval for bay 2. |
| 0:39 | SUMO applies the stop. |
| 2:43.2 | Charging begins. |
| 4:23.6 | Battery charge reaches the 12% target. |
| 4:23.8 | The bus resumes driving. |
| 6:14 | The branch without a stop first drops below reserve. |

The plot uses the one-second samples. The minima come from the full-resolution summaries. The transfer interval lasts 100.4 seconds. The travel time difference includes the entire stop and its effect on the rest of the drive.

[Accepted recordings](#accepted-matched-recordings) · [30-second checkpoint](#dashboard-alignment-and-30-second-checkpoint) · [Operating instructions](../setup/browser-demo.md)

## Recording and deployment history

**Status: Public two-outcome demonstration verified.** The matched recordings, semantic export, actual-case browser checks, privacy review, and static packaging passed on November 17, 2026. The [Cloudflare deployment](https://drivetwin-demo.pages.dev/) passed anonymous HTTPS verification on November 18, 2026 (UTC). This record does not change the accepted simulation release, model evaluations, ten-bus deferral, or live command authority. [Accepted release](../release/verification.md) · [Design](../design/branched-browser-demo.md)

## Approved demo presentation cleanup

The November 18, 2026 (UTC) presentation update implements the reviewed mockups. Overview removes the repeated source-state and coverage cards, places four compact readings above the map and forecast, and retains the selectable trend and raw inspection. During charging it shows measured transfer in place of the paused driving estimate. Energy Forecast presents charge, remaining-route energy, and the battery balance before expandable assumptions and provenance; a single forecast no longer produces an update chart. The charging alert retains its held decision and approved dark gradient cards, with separated actions and expandable estimates.

The other tabs use the same spacing and disclosure approach. Map retains its four switches without a repeated context card. Measurements has expandable secondary filters; History keeps all twenty selectable signals and moves export controls beside the query. Fleet presents its vehicle readings once. Activity keeps one filterable event timeline and inspector. System replaces empty instrumentation cards with recording coverage and an expandable architecture reference. Invalid, missing, and stale readings retain visible warnings. Display rounding does not change stored values or exports.

The unchanged accepted case passed the actual-case browser suite at root and project-subpath URLs. Checks cover both choices, the 30-second gate, a held decision, six rates, twenty graphs, CSV, seeking, reset, loading failures, all nine tabs at 390, 768, and 1,280 pixels, and desktop captures at 1,600 pixels. Playback controls are checked for overlap. No page error, sign-in, external data request, or operational API call occurred. The final report and captures are `.private/browser-demo/visual-cleanup-20261118/browser-final-ui/`. An earlier phone-control overlap failure and intermediate successful reviews remain preserved in that preparation directory.

All 64 dashboard tests, 12 focused Python tests, strict TypeScript compilation, formatting, and the live monitoring/replay production build passed. Shared presenter defaults preserve the live layout; compact presentation is opt-in. The change uses the same saved recordings and model results and starts no bus. Local packaging and the subsequent hosted receipt identify the exact distributable build separately from these interface checks.

The updated portfolio build and deployment passed. Anonymous HTTPS verification matched all eighteen demo files and used native browser time to check the 30-second introduction, hide/reopen, both decisions, observed charging, all nine tabs, both endings, stable slider geometry, and a readable phone speed selector. No redirect, sign-in, script/content-policy error, external data request, or operational call occurred. The homepage, navigation, and sitemap remain unchanged and do not expose the demo link. Its HTML explicitly references the website's existing favicon; an earlier check that reported the browser's default missing icon remains retained. The final receipt and hosted captures are `.private/browser-demo/visual-cleanup-20261118/hosted-final/hosted-verification.json`. The earlier Cloudflare package below retains its separate, unchanged scope.

## Unlisted portfolio build and playback layout

A separate portfolio deployment now serves all eighteen reviewed demo files directly from its own origin instead of redirecting to the earlier Cloudflare site. Its address is recorded in the ignored local handoff rather than linked from public project guides. The homepage remains unchanged, and the entry is absent from the homepage, work listing, and sitemap. Its HTML entries declare `noindex, nofollow, noarchive` and a same-origin content policy. This makes the page unlisted, not access-controlled.

The playback timer now occupies a fixed space, uses tabular digits, and has a smaller fixed allocation on phones. Decimal removal, digit-count changes, and selecting an outcome with a different duration no longer move or resize the slider track. Layout inspection covered 440 label combinations across ten viewport widths from 320 to 1,600 pixels. This is a focused playback-footer check, not a claim that every dashboard layout was requalified at those widths.

The unchanged accepted case passed the actual-case browser suite again at both root and project-subpath URLs. The portfolio deployment then matched all eighteen file fingerprints and passed an anonymous native-clock check: the 30-second introduction, both decisions, observed charging, nine tabs, both endings, stable slider geometry, and a 390-pixel layout. The address remained on the portfolio origin, with no sign-in, external data requests, operational calls, script errors, or content-policy errors. The retained receipt is `.private/browser-demo/website-direct-20261118/hosted-native-check.json`; the local build and actual-case report are under `.private/browser-demo/preparation-20261118T023912Z-stable-player/`. An earlier virtual-clock inspection failure during Leaflet cleanup remains preserved separately. The native-clock verification passed without a map implementation change.

The portfolio's static checker recognizes the two React demo entry shells while retaining their metadata, local-asset, and exposure checks; the interactive headings are covered by browser verification. Its existing build and deployment workflow passed. The original Cloudflare receipt below continues to describe its unchanged accepted package. These presentation and hosting changes do not modify the saved observations, predictor, playback timing, live dashboard, or command permissions.

## Public Cloudflare deployment

The public site is **[https://drivetwin-demo.pages.dev/](https://drivetwin-demo.pages.dev/)**. The owner uploaded the reviewed Direct Upload ZIP. The subsequent `public-https` check used fresh headless Chromium contexts without a saved login. It matched all 19 served files to the upload's SHA-256 inventory; the twentieth upload file, `_headers`, is consumed by Pages and is not served. The archive SHA-256 is `9962b43e1fcade1e998ae47336c62731825b64ac8c87e673740a74a923a89dd6`.

Both decisions remained available at working second 30. The charging outcome showed observed charging on the map; all nine tabs, both recorded endings, and the narrow layout passed. Entry-page redirects, exact security/cache headers, and genuine missing-page/case-file responses also passed. The browser reported no script/content-policy errors, sign-in requirement, external data requests, or operational API traffic. The private receipt is `.private/browser-demo/cloudflare-upload-20261118/checks-1794967747765/hosting-report.json` (`mode: public-https`, `passed: true`); screenshots and the local upload inventory are retained beside it. An earlier sandbox DNS failure is preserved separately and is not a deployment failure.

This verifies the deployed recorded demo from the qualification host, not multi-user capacity, availability over time, live control, or new model accuracy. No source repository, live service, personal website, custom domain, or DNS configuration was changed. [Hosting and repeat verification](../setup/browser-demo-hosting.md)

## Cloudflare hosting preparation

The reviewed static candidate has a separate Cloudflare Pages Direct Upload package. Its 20 upload files include the unchanged demo and case, static response headers, and a not-found page. The archive is **1,033,190 bytes**. Its preparation checks the original publication inventory and successful actual-case browser receipt, scans the copied contents for privacy and secrets, and verifies every ZIP member against the upload inventory. No original evidence or private publication receipt is uploaded.

The local headless hosting check passed both choices at working second 30, held approval controls, measured charging on the map, all nine tabs, both endings, narrow layout, same-origin isolation, content-policy execution, file fingerprints, extensionless HTML links, and real 404 behavior. This result covers the local Pages-behavior harness. The subsequent public check above independently verified the actual Cloudflare upload. Earlier sandbox and harness failures remain private and retained. [Preparation, upload, and remote verification](../setup/browser-demo-hosting.md)

## Dashboard alignment and 30-second checkpoint

The revised `branched-trip-demo/1.1.0` case uses the same retained recordings with an exactly verified common prefix through working second 30. The capture protocol remains at its original 20-second setting; the exporter independently checks the longer observations, plant steps, checkpoint context, recommendation, and absence of intervention. Approval at second 37 and all later observed effects retain their original times. No new bus run, model tuning, or change to the recorded outcomes was needed. Earlier candidates, audits, and unsuccessful reviews remain private and preserved.

The demo now shares the actual dashboard shell, floating ribbon, summary cards, Measurements, Fleet vehicle panel, forecast details and comparisons, map renderer, switches, and legend. The adapter supplies recorded values without live polling or command authority. Map, History, Activity, and System use the corresponding dashboard layouts. Missing service instrumentation is labeled **Not recorded**. The decision offers **Approve charging stop** and **Continue without charging**, stays paused indefinitely, and can be hidden and reopened from the ribbon. About opens an information dialog; the sidebar says **Recorded demo**.

The new export contains **1,182 combined frames** and **1,197,309 bytes** of referenced JSON. It retains the original forecast energy-ledger values and captured forecast-versus-observed intervals. Comparisons appear only after their recorded availability. Shared components keep their default live behavior; recorded display is opt-in. Browser checks include the visible map symbols, four switches, About, the shared ribbon, both decisions, and the original playback, isolation, export, and failure checks.

The accepted revised actual-case report is `.private/browser-demo/preparation-20261117T233143Z-10dfc3/browser/browser-report.json` (`fixture: false`, `passed: true`). The same preparation contains its `site`, `READY.json`, publication inventory, and desktop/narrow captures. All **61 dashboard tests**, **8 focused Python tests**, TypeScript, formatting, linter checks, and the live monitoring/replay production build passed. The dependency-boundary test verifies that shared presenters enter the demo while live polling, command drivers, authenticated replay, and preview fixtures stay outside its runtime graph. Static privacy and pinned Gitleaks checks passed. The packaged site contains 18 files and 2,993,744 bytes. No live bus or operational service was started for this revision.

### Chart footer presentation follow-up

The next presentation revision removes the decision-deadline sentence from the alert while retaining the held decision. Overview and History chart footers now use the shared dashboard footer and inspection styling, with separate reading-count and timestamp groups, smaller quality notes, and a distinct inspection row. The saved data and playback behavior are unchanged. The accepted static candidate is `.private/browser-demo/preparation-20261118T004236Z-8b0c0a`, with its actual-case browser report, READY marker, publication inventory, and focused desktop/narrow footer captures. Both decisions, root/subpath loading, loading-failure recovery, formatting, TypeScript build, privacy, and pinned secret checks passed. No bus run was needed.

### Overview map placement follow-up

Overview now places its map directly below trip progress, with summary readings and the trend beneath it in one continuous column. The forecast and status stack no longer pushes the map below a tall empty area. The map height adapts to desktop viewport height, its controls overlay the map, and reading cards use two columns on smaller screens. The accepted candidate is `.private/browser-demo/preparation-20261118T005802Z-31edab`. Its actual-case browser checks, TypeScript build, formatting, and static privacy/secret review passed. A focused layout review confirmed the bus is visible from the first recorded readings without scrolling at 1920×1080, 1600×900, and 1280×800; 390×844 retained the map controls and legend without horizontal overflow. Captures and measured bounds are in its private `browser` directory. No recording, model, playback, or live-service behavior changed.

### Overview starting zoom and label follow-up

The Overview preview now opens near planned departure at zoom 15 and follows the observed bus. Fit and manual drag suspend following; Follow vehicle restores the close view. The shared Montréal backdrop replaces geographic-distance label spacing with measured pixel bounds, priority, zoom visibility, viewport clipping, and control avoidance. It recalculates after view and font changes. The full Map tab retains its existing route-fit default.

The accepted candidate is `.private/browser-demo/preparation-20261118T011648Z-3fad27`. All 64 dashboard tests, including three focused label-layout checks, TypeScript, formatting, the monitoring/replay production build, actual-case browser qualification, and static privacy/secret checks passed. Focused browser review checked the ready view, first readings, zooming, a moving bus, manual drag, and label-layer toggles at 1600×900, 1280×800, and 390×844. The initial scale was 300 m at those sizes; measured displayed label bounds did not overlap at the checked views. Its private `browser` directory contains the captures and `map-zoom-review.json`. Original geography, numerical readings, model results, and recorded branch times are unchanged. No simulation run was needed.

## Initial November 17 implementation (20-second candidate)

| Checkpoint | Result |
|---|---|
| BR-01 · Scenario and protocol | Collector uses the retained reviewed 11.6% Montréal profile, 1× pacing, a second-20 gate, the existing scoped operator API, and a fixed reviewed bay. Source and profile compatibility, exact prefix comparison, and evidence criteria are implemented. |
| BR-02 · Matched outcomes | Accepted. Both full one-bus recordings arrived, preserved all four remaining passenger stops, and verified backups, cleanup, source compatibility, physical-prefix equality, and measured charging effects. |
| BR-03 · Export and validation | Accepted. The deterministic semantic case contains 1,192 combined frames and 1,182,814 bytes of referenced JSON. All twenty signals retain original numerical values, units, quality, and working time. Private provenance remains separate. |
| BR-04 · Player and views | Implemented. Isolated entry, held two-action decision, nine recorded views, grouped searchable uncapped selection across the twenty signals, exports, six rates, map, forecast provenance, event stages, and comparison/reset behavior. |
| BR-05 · Verification | Accepted using the actual case. Chromium checked all nine tabs, both decisions, root and project-subpath loading, desktop/narrow layouts, pause, an indefinitely held decision, keyboard seeking, six rates, twenty graphs, CSV download, branch reset, and loading failure/retry. No operational API, external data request, sign-in, or page error occurred. |
| BR-06 · Release preparation | Accepted locally. The 17-file static candidate is under 3 MB, includes relative assets, root entry, offline geography and notices, and passed privacy and pinned Gitleaks review. Its publication inventory fingerprints every file. No public upload was performed. |

Earlier interface evidence remains under ignored `.private/browser-demo/check-…`, labeled `fixture: true`. The accepted actual-case report is `.private/browser-demo/preparation-20261117T211634Z-d58fe3/browser/browser-report.json`, labeled `fixture: false`, with `passed: true`. Its sibling `site`, `READY.json`, and `site-publication.json` identify the accepted local candidate. Desktop captures of the decision, charging map, energy page, History, measurements, fleet, Activity, System, results, and narrow layout remain private.

The browser build contains only the isolated demo entry and its presentational/pure dependencies. It does not import the live connection, forecast-polling, charging-approval, or authenticated replay hooks. Both choices load from the static case. All 58 dashboard tests, including original-byte replay and permission checks, pass. Eight focused Python tests cover deterministic export, exact-prefix rejection, precheckpoint intervention, cleanup/source incompatibility, consumed-admission handling, and release-package guards and assembly. The live monitoring/replay production build remains a separate target. The shared map renderer now recognizes recorded charging without marking the position as live or fresh. Driving estimates are explicitly paused during recorded charging.

## Accepted matched recordings

The retained protocol is `evidence/energy-v2/browser-demo-pair-20261117T202853Z-bade80/protocol.json`. Both runs used the reviewed 11.6% starting charge, seed 32017, SUMO 1.28.0, the same plant and sampling configuration, and source inventory `23c3803db468f3bc35f8c71df40997de0df926cc06e00d248922df5e9401cf2d`. The original recordings remain in its named private outcome directories.

| Measured property | Charging stop approved | Continue without charging |
|---|---:|---:|
| Trip duration, working seconds | 696 | 516 |
| Arrival battery charge | 10.7415% | 9.6182% |
| Full-resolution minimum charge | 10.7202% | 9.5969% |
| Energy delivered to battery | 4.191667 kWh | 0 kWh |
| First below-reserve observation | None | Working second 374 |
| Original observation packets | 696 | 516 |
| Original scalar readings | 13,920 | 10,320 |
| Recording, backup, cleanup | Passed | Passed |

The common history contains twenty one-second observation frames and 99 full-resolution plant steps through working second 20, with exact numerical equality. The two original recordings therefore contain 1,212 frames; exporting the common twenty once produces 1,192 combined public frames. The common-observation digest is `f0896dffee9a55dce33ea76f16466c2238a681e3fe65aa3c63611f22bbaf63a4`. The private audit retains the full-resolution and checkpoint-context digests and public-to-original identity mapping.

The charging approval was captured at snapshot working second 37; actual stop application was observed at 39. Transfer was observed at 163.2, the target at 263.6, and resumed motion at 263.8. The initial browser decision remained at 20; its selected outcome retains this real handoff and approach instead of shifting the recorded events. The maximum plant energy residual was below the 0.01 J tolerance, and independently observed delivered energy matched the plant total within 0.01 J. Continuing received no approval or external energy.

## Preserved preparation failures and correction

The earlier sandbox attempt could not reach WSL. Two later preflights failed the unchanged 2 GiB reserve, with minimum available host RAM of 431,734,784 and 1,047,363,584 bytes. No bus started in those attempts. The successful manual pair later passed the same safeguards with more available memory.

Its first export failed because the exporter incorrectly expected `launch.json` to remain after admission. The guarded worker intentionally consumes that single-use file. The correction reads and validates the durable source inventory in each successful `operator-result.json`, rejects a missing or changed inventory, and uses that recorded fingerprint in the public manifest. It does not recreate an admission token, relax evidence checks, or require another bus run. A regression test now models the consumed-file lifecycle. A subsequent sandbox-only localhost denial was bypassed through normal tool approval for offline browser access; it started no simulation. All attempts and original artifacts remain preserved.

## Required actual-case acceptance

The exporter refuses a pair unless both guarded runs complete with verified backup and cleanup, equal source inventories and profiles, exactly equal original scalar observations and 0.2-second plant steps through the declared checkpoint (currently second 30), equal route/stop context at the checkpoint, and the reviewed bay recommended in both introductions. All remaining planned passenger stops must appear in observed stop state. The charging suffix must contain one approved command followed by actual stop application, measured transfer, target observation, and resumed motion. Plant energy residuals and independently observed transfer totals must reconcile. Continuing must receive no approval or charging energy. The intended above-reserve/below-reserve contrast must be measured, not asserted from the model.

Raw identities, packets, diagnostics, complete job inputs, private credentials, backups, and failed attempts remain ignored. Public exports receive their own hashes and stable station/input references; they never claim original packet hashes. The original telemetry and replay validators are unchanged.

Use the [finished-site operating procedure](../setup/browser-demo.md#open-the-finished-site) or the verified public link above. The saved READY marker is the local readiness indicator; the separate `public-https` receipt establishes the tested deployment.
