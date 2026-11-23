# Cadence: public competitor review — 2026-11-01

Provenance: Codex analysis/proposals, not adopted decisions. Daniel supplied the Wispr
website and Instagram profile and required original implementation with the option to
sell Cadence. This review does not authorize implementation, publication or license changes.

## Evidence and limits

- https://wisprflow.ai/ — public positioning and product demonstrations.
- https://try.wisprflow.ai/ — advertised correction learning, snippets, app-dependent
  styles, formatting/corrections, context-aware names, and developer integrations.
- https://www.instagram.com/wisprflow/ — public profile and visible grid captions read
  through the browser after the web fetch returned429. Relevant examples:
  https://www.instagram.com/wisprflow/reel/DXntM03jjcY/ (noisy-environment claims),
  https://www.instagram.com/wisprflow/reel/DbrJKKvSwos/ (meeting-note functions),
  https://www.instagram.com/wisprflow/p/DexVryEElD4/ (customer writing story).
  Reels were NOT watched end-to-end; comments, private messages and follower lists were
  not investigated. No engagement or messages sent. Claims are marketing, not verified
  comparative performance. No competitor source code/assets downloaded or reused.
- Cadence baseline: current Step9 STATUS, source searches and existing blueprint F9,
  F10, F12, F16, F17, F37. Several proposed functions already exist in our blueprint;
  having a specification is not evidence they have shipped.

## Ranked proposals

| Priority | Cadence action | Current position | Acceptance evidence |
| --- | --- | --- | --- |
| 1 | Validate insertion and long dictation in daily apps | Step9 shipped; real multi-app/long-speech coverage incomplete | Consented English/Spanish tests in Notes, WhatsApp, browser editors and coding tools; no lost/duplicated final words; explicit recovery on refusal |
| 2 | Measure and improve recognition | Manual dictionary and two-pass ASR already exist | Word error rate on names/terms, quiet/noise, fast speech, pauses and several-minute recordings; compare changes on the same consented recordings; measure p50/p95 latency and memory |
| 3 | Add user-approved local correction learning | F12 planned; manual dictionary shipped | Offer a specific spelling/case change, require acceptance, persist locally, allow undo/delete, never silently learn every edit or scan unrelated typing |
| 4 | Add explicit voice snippets | No shipped snippets found in targeted app source search | User creates a cue and expansion; explicit invocation avoids ordinary-speech collisions; preview/edit/delete; insert only, never submit; no secrets in examples/logs |
| 5 | Add optional app formatting profiles | Per-app disabling exists; formatting profiles remain planned F9 | Opt-in presets for messages/documents/code; preserve facts, names and meaning; verbatim overrides cleanup; test prose and code separately |
| 6 | Harden live insertion before general release | Experimental/off by default; field/value/caret guards shipped | Provisional text never duplicates final; switching field or editing stops writes; clear recovery wording; test long sessions, secure/unsupported fields, Escape and undo |
| 7 | Improve first-run and distribution | Permission onboarding exists; new controls only installed locally | Teach hold vs double-tap, first successful dictation/mic check, visible permission recovery; updated downloadable build; honor existing free-distribution/notarization decisions rather than silently adding paid requirements |

Recommended sequence: close Step9 manual acceptance and publish an approved downloadable
release; establish a repeatable accuracy benchmark; then implement correction learning
and snippets as separate small changes. Format/style/context features follow only when
reliability and meaning preservation are measurable. This sequence is a proposal.

## Product and marketing direction

Proposed positioning: dependable private/offline Mac dictation, user-controlled cleanup,
visible delivery status and recoverable words. Make that demonstrable rather than claiming
superiority without comparative tests. Keep the approved Cadence brand/voice.

Create original short recordings of actual Cadence workflows: a message, a long thought,
bilingual names/terms, and recovery after a missed target. Show input, resulting text and
any corrections. Clearly distinguish live recognition from illustrative/prerecorded demos.
Customer stories require permission and genuine results. Do not copy scripts, layouts,
artwork, customer endorsements or performance numbers from another product.

Park meeting recording, team administration, mobile/Windows expansion and automatic
context collection for later scope decisions. Those are materially larger products/privacy
surfaces, not prerequisites for improving this Mac dictation workflow.

## Commercial/legal boundaries

Daniel's instruction: never copy competitor code; preserve the option to sell Cadence.
Research public behavior, write an independent requirement, then implement/test our own
solution. Keep Cadence's naming, copy and assets distinct. Track license/provenance for
libraries, model weights, icons/fonts and other distributed material before commercial
launch. Do not assume a dependency wrapper's license also licenses its model/data.

Current project LICENSE is MIT. Commercial use is permitted, including by third parties,
subject to required notices: https://opensource.org/license/mit . License/business-model
changes require Daniel's decision; this review changes neither. Copyright's distinction
between ideas and expression does not itself clear trademarks, patents or contractual
restrictions: https://www.copyright.gov/help/faq/faq-protect.html . Brand/patent clearance
and full dependency/model/asset audit remain outstanding; no legal guarantee is made.
