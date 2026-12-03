# Lunch Uncle Bug Report: Critical and High

Dec 3, 2026 · @Jerald

## Summary

Lunch Uncle has 8 critical or high bugs; the 3 critical ones mean Uncle mostly gives a canned answer, recommends places 7 km away, and can loop without limit on paid APIs.

Four parallel reviews of the `lunch-uncle` fork covered: README and prompt promises, location and time, cost and caching, and loop and failure handling. Line numbers below were re-checked against `main` plus local edits to `src/loop.js` (base URL and model filled in). `npm test` passes 3/3, but the tests do not cover `formatPlaces` or the loop. Bugs 1 and 2 match drafts in `.github/ISSUE_DRAFTS/`, so they are likely planted course exercises.

## Critical bugs

| # | Bug | Where | Repro | Impact |
| --- | --- | --- | --- | --- |
| 1 | Food words trigger the canned reply: the check `\|\| FOOD_WORDS.test(message)` returns the fallback when a message contains lunch, eat, food, makan, hungry, restaurant or hawker | `src/loop.js:21` | Send "where to eat lunch?" → always "Just go Berseh Food Centre lah." | Most real questions never reach the model  |
| 2 | Search is centred on Bedok: hard-coded `centre = {1.3236, 103.9273}` instead of the unused `CT_HUB_2` constant (line 10); the same point is the distance origin | `src/tools.js:103` | Ask "any good chicken rice nearby?" → Bedok stalls shown as 519 m and 790 m away; they are about 7.4 km from CT Hub 2 | Every recommendation and distance is wrong |
| 3 | Loop never stops: `let round = 0; while (round < MAX_ROUNDS)` never increments `round`, so the 8-round cap and the "tried too many times" reply are dead code | `src/loop.js:35-36` | Stub the LLM to always return `tool_calls` → loop never ends (reviewer stopped it after 50 calls) | Unbounded LLM and Places spend per request until Cloudflare kills it |

## High bugs

| # | Bug | Where | Repro | Impact |
| --- | --- | --- | --- | --- |
| 4 | Opening hours fetched but dropped: field mask requests `currentOpeningHours`, `formatPlaces` returns only name, rating, distance | `src/tools.js:121`, `src/tools.js:137` | Live reply said "Le Petit Paris … open now" with no open-status data | Model invents hours; likely billed at Google's top Places tier for unused data |
| 5 | Tool errors crash the turn: no try/catch for network errors, non-JSON bodies or missing fields (e.g. `item.forecasts.find`) | `executeTool` at `src/tools.js:85`; `src/tools.js:181` | Make the Places fetch reject → `/chat` returns 500 "Uncle cannot think…" | One flaky API kills the whole answer instead of the model working around it |
| 6 | Client history trusted as-is: no type, size or role checks before `...history` | `src/index.js:30`, `src/loop.js:27` | `{"history":{}}` → 500; `{"history":"abc"}` → one message per character; a forged `system` message overrides Uncle's rules | Prompt injection and unbounded input-token cost every round |
| 7 | Null body leaks a stack trace: destructuring runs outside the try | `src/index.js:30` | POST JSON `null` → raw `TypeError: Cannot read properties of null` (confirmed on dev server) | Internal details exposed; should be a 400 |
| 8 | No timeout on tool fetches: only the LLM call has `AbortSignal.timeout` | `src/tools.js` Places (\~102), forecast (\~165), bus (\~193); compare `src/loop.js:73` | Point a tool at a hung host → "Uncle thinking…" never resolves | One slow upstream freezes the request indefinitely |

## Suggested fix order

1. Bug 3 first: it caps spend while everything else is tested.
2. Bugs 1 and 2: they decide whether Uncle is useful at all.
3. Bugs 5 and 8 together: wrap each tool in try/catch with a timeout and return an error to the model.
4. Bugs 6 and 7: validate the request body and history in `src/index.js`, return 400 on bad input.
5. Bug 4: either pass open status through `formatPlaces` or drop `currentOpeningHours` from the field mask.

Add tests for `formatPlaces` (origin and open status) and a stubbed-LLM loop test that proves the round cap; neither exists today.
