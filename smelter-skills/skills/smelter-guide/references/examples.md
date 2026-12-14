# Worked examples

Two requests from very different domains, showing the Step 1 reasoning: picturing the
finished product, choosing what to ask, phrasing questions for the user's level, and
deciding when to stop. **These illustrate a way of thinking — do not reuse their questions
for other use cases.** Derive questions from whatever the user actually describes.

---

## Example 1 — vague product request

> "Design a video call app."

**Reading the user.** One short sentence, no technical terms. Ask about the product and
preferences, not codecs or protocols.

**Picturing the finished product.** People open the app, join a call, see each other. Then:
from which devices? Is the call recorded, and how do people watch it later? Are there
captions, translations, or an AI note-taker? Is the call ever streamed to a wider audience?
How many people per call? Who runs the servers?

**What Smelter has to do with it.** A plain call needs an SFU, not a compositor. Smelter
becomes relevant when something must turn the call into *one* video: composed recordings,
livestreaming the call, server-side layouts. Finding out whether that's in scope is what
decides the Smelter verdict.

**First round** (each question shapes the system; all have a safe default):

> 1. Where will people join from?
>    1. Browser only (simplest — recommended to start)
>    2. Browser + mobile apps
>    3. Something else (e.g. phone dial-in)
> 2. Should calls be recorded so people can watch them later? (yes / no / not sure — if
>    not sure, I'll design so recording can be added later)
> 3. Do you want any AI features, like live captions, translation, or meeting notes? If
>    you're not sure, I'll leave them out and note where they'd fit.
> 4. Should calls ever be streamed to a bigger audience, e.g. on YouTube or a public page?
> 5. Do you prefer a managed service for the call infrastructure, or hosting it yourself?
>    (Managed is much faster to ship; self-hosting gives more control and can be cheaper
>    at large scale.)
> 6. Any preference for the language of your backend (e.g. TypeScript, Python)?

**Follow-ups depend on answers.** Only if recordings are wanted:

> Should a recording be available right after the call ends, or is it fine if it takes a
> few minutes to process? And should it be one video with everyone in a grid, or
> separate tracks per person (useful for editing)?

Only if AI features are wanted: should they run on the user's device (no server cost,
depends on device power) or on the server (consistent quality, audio goes through your
servers)?

**Not asked:** codecs, protocols, GPU types, layout details — they don't change the
architecture at this level, or the user can't be expected to know. They go into the doc as
assumptions.

**Stopping.** After the first round and at most one follow-up round, the design is
determined. If the user wants no recordings and no streaming, the doc says plainly that
Smelter isn't needed yet and where it would fit later.

---

## Example 2 — detailed technical request

> "We get an RTMP feed from the venue (H.264/AAC, 1080p60) and want to add live score
> overlays from our scores API, then push it to YouTube. Our backend is Node.js."

**Reading the user.** Names protocols, codecs, and stack — technical questions and terms
are fine. Much is already settled: input, output, language. Smelter is a clear fit
(composition of a live feed with dynamic graphics).

**Picturing the finished product.** A viewer on YouTube sees the match with a score bug,
maybe a clock, lower thirds, sponsor logos. Then: how does the score get onto the screen,
and how quickly? Who designs the graphics? Does anyone switch scenes (replays, ad breaks,
"starting soon")? What if the venue feed drops?

**First round** — only what changes the design:

> 1. How do score updates arrive?
>    1. Your API pushes them (webhook / WebSocket) — lowest delay
>    2. We poll the API — simpler, a few seconds of delay
> 2. Who designs the graphics?
>    1. Simple shapes and text built in code (Smelter's native components — lightest)
>    2. Designers deliver HTML/CSS (rendered with `WebView` — flexible, but needs the
>       Chromium-enabled build and more resources)
> 3. Does an operator need to switch scenes live (e.g. "starting soon", ad break,
>    replay), or is it one fixed layout? If unsure, I'll assume one layout with
>    API-driven updates and add an operator panel as a later step.
> 4. Will the server have a GPU? (With hardware H.264, the whole pipeline stays on the GPU;
>    without one, 1080p60 software encoding is CPU-heavy.)
> 5. Should I write the design doc to a file in your repo or post it here?

**Interesting tradeoff surfaced unprompted:** the venue feed can drop. Ask whether a
fallback slate ("we'll be right back" image) should be shown automatically — it changes
the scene logic (react to input state) but costs little.

**Not asked:** YouTube ingest details, AAC parameters, layout coordinates — standard or
implementation-level.

**Stopping.** One round is enough; everything else becomes assumptions (e.g. output
matches the input at 1080p60, a single YouTube destination).
