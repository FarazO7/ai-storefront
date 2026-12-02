# AI usage log

## 2026-11-20 — Step 1: live skeleton with one real OpenAI call

**Tool:** Claude Code (Claude Opus 5.5) in the Claude desktop app. I gave it a written brief; it showed a plan and waited for my OK before writing code.

**Goal:** a bare-bones Next.js app on Vercel with one working OpenAI call, so setup problems show up early. No storefront features yet.

### What was built
- `app/page.tsx`: question box, Ask button (disabled and showing "Thinking…" while waiting), answer area. Works at 375 px wide.
- `app/api/ask/route.ts`: `POST { question }` returns `{ answer }`. Rejects empty input and input over 500 characters. 25-second timeout, about 1,000 output tokens. Any failure returns "The AI is taking a break, please try again" and logs the real error on the server.
- `.env.example`, `.gitignore` (ignores `.env*`, keeps `.env.example`), `README.md`, `scripts/smoke.sh`.

### Key commands
- `npx create-next-app@latest . --ts --tailwind --eslint --app --no-src-dir --import-alias "@/*" --use-npm --disable-git --yes`
- `npm install ai @ai-sdk/openai` (Next.js 16.4.6, AI SDK 7.0.178, @ai-sdk/openai 4.0.122)
- `npm run lint`, `npm run build`, `npm start`, `scripts/smoke.sh`
- `git init -b main`, then the first commit once every check passed

### Decisions the AI made
- Turned off create-next-app's git setup (`--disable-git`): it would have made a first commit before any checks ran.
- Followed the docs bundled in `node_modules/ai`, not memory. AI SDK 7 renamed `system` to `instructions` and added a built-in `timeout` option.
- `gpt-6-luna` is a reasoning model, and its default (medium) reasoning counts toward the 1,000-token cap. Reasoning is set to `low` so most of the cap goes to the answer.
- Added one instruction ("Reply in plain text, without Markdown formatting") so answers don't show `**` symbols on a phone.
- `maxDuration = 30` on the route, so Vercel never stops the function before the 25-second timeout.

### Verified locally
- `npm run lint` and `npm run build` pass with no errors or warnings.
- Real call: the Pune fitness-coach question got a real answer from `gpt-6-luna` (a 4-week home workout and meal plan for ₹1,499).
- Empty input and 501 characters each return a clear message (HTTP 400).
- Missing key, wrong key and a forced 25-second timeout each return the friendly message (HTTP 503); the server log shows the real cause. These tests never used or printed the real key.
- At 375 px: 16 px text, no sideways scrolling, button disabled while waiting, friendly error shown on the page.
- Before the first commit, `git status` showed `.env.local` ignored and not staged.

### Double-check
- Set a monthly budget cap on the OpenAI project: the production URL is public, so anyone who has it can trigger calls.
- In Vercel, `OPENAI_API_KEY` must be set for Production; without it every answer is the friendly error.

## 2026-11-20/21 — Step 1 on production: the key that wasn't there

- Production returned the friendly error on every question. Claude Code compared response times (failures were as fast as requests that never call OpenAI), then read Vercel's runtime logs in its built-in browser: `OpenAI API key is missing`.
- Cause: the Vercel variable was saved as `OpenAI_API_key`. Names are case-sensitive, so the app saw no key. Redeploying didn't help until the name was right.
- Fix (21 Nov): `OPENAI_API_KEY` and `OPENAI_MODEL` set for Production; the misnamed variable deleted.

## 2026-11-21 — Phase 0 (plan) and Phase 1 (thin slice)

**Brief:** the full product spec, built in phases with a stop after each. Phase 1: input → one real generation → store → publish to Redis → public page.

### What was built
- `lib/pricing.ts`: the 30-price-point research table, niche examples and break-even constants, with source comments.
- `lib/schema.ts`: Zod schemas for the request, the model's output and the saved store.
- `lib/prompt.ts`: the system prompt, built from the spec's rules and the research table. The creator's text goes inside `<creator_input>` as data.
- `lib/ai.ts`: one `generateText` call with `Output.object` (25 s timeout, 2,000 output tokens, low reasoning). Prices are clamped to the band and rounded to …49 or …99; over-long text is cut at a word.
- `/api/generate`, `/api/publish` (Upstash Redis, random 8-character link), and the public page `/s/[slug]`.
- Input screen (1,000-character counter, follower chips, optional handle and product, three "Try an example" chips), store preview with a name field, and a "Your store is live" screen with Copy link.
- Removed the Step 1 Ask page, `/api/ask` and its smoke script.

### Decisions the AI made
- Read the AI SDK 7 docs bundled in `node_modules`: structured output is `generateText`/`streamText` with `Output.object`. OpenAI's strict JSON mode is on by default and doesn't allow optional fields or length rules, so the schema uses nullable fields and lengths are checked in code.
- Pulled three small items forward into Phase 1 so the public page never looks broken: the name field, the price clamp and the button's thank-you message.
- The database was created in Washington (iad1), so the functions stay there too. Mumbai would need a new database.
- Set up Vercel together in the built-in browser: the AI added `OPENAI_MODEL` and deleted the misnamed key variable; I accepted Upstash's terms and pasted the secrets myself.

### Verified locally
- `node scripts/check-rules.ts` (price rules), `npm run lint`, `npm run build`.
- Real generations: case 1 returned a store with an ebook; cases 3 and 8 led with a 1:1 call; "fitness" returned 2 questions; gibberish was rejected.
- Publishing without a name gives a friendly message. Publishing creates a public page with the name, products, "Coming soon" and the Instagram link; tapping a button shows the thank-you.
- At 375 px: 16 px inputs, tap targets at least 44 px, no sideways scrolling.

### Double-check
- Delete the unused `OPENAI_key` variable in Vercel.
- An unknown store link shows Next's default 404 text with HTTP 200 (the page streams). The friendly 404 page comes in Phase 2.
- Test stores made during these checks are in Redis.

Phase 1 on production (21 Nov): a logged-out request opened the site (HTTP 200); a real generation took 7.4 s, publishing 0.6 s and the public page 1.3 s.

## 2026-11-21 — Phase 2 (must-haves)

### What was built
- **Streaming:** `/api/generate` sends one JSON event per line. Each block (the bio, then each product) is sent only after it passes the checks; the page shows skeletons, then "Still working…" after 10 s.
- **Retries:** main model → main model again (a repair with the errors fed back after bad output, a plain retry after a timeout) → backup model (`gpt-6-sol`) → a retry screen that keeps the input. Each attempt times out at 25 s.
- **Validation** (`lib/validate.ts`): schema, price clamp and …49/…99 rounding, lengths and duplicate formats (repair, then truncate or drop as a last resort), banned claims (never let through), rationale numbers (replaced with the research sentence). Self-check: `node scripts/check-rules.ts`.
- **States:** follow-up questions with tap options and "Other"; rejections with three example chips; the handle-only message.
- **Editor:** bottom sheets (the browser's `<dialog>`), "Rewrite with AI" on each text field, Redo per block, Redo all with a warning after edits, manual edits that survive block redos, a name required before Publish.
- **Publish:** a private edit link `/e/[slug]?t=…` (only a SHA-256 hash of the token is stored, compared in constant time; edit pages send no referrer), copy buttons, WhatsApp share, republishing keeps the same link.
- Covers drawn in code, rate limits per hashed IP (10 generations per 10 minutes, 30 redos per 10 minutes, 20 publishes per hour), input caps, a draft saved on the phone, back-button support, friendly 404 and error pages.
- `scripts/test-cases.ts`: the 12 test cases against the live API.
- Demo switch: `/?ff=<FORCE_FAIL_SECRET>&mode=timeout|invalid&scope=main|all`. Forced "invalid" adds a banned claim to the real model output so the checks reject it; forced timeouts wait the real 25 s. It never fakes a success.

### Decisions the AI made
- "Stream the result" and "validate before anything is shown" conflict, so whole validated blocks stream, not words.
- Case 12's rejection reason repeated "guarantee", which failed the banned-claim check twice before the backup passed (9.7 s). One prompt line fixed it (2.2 s, first attempt).
- "fitness" sometimes produced a store instead of questions. The prompt now prefers questions for one- or two-word inputs (2 of 2 runs asked questions afterwards).
- Measured reasoning "low" against "none" on 2 cases: "none" showed the bio in 1.3–2.0 s instead of 3.1–4.1 s, with the same rule compliance. Kept "low" pending a product decision.

### Verified locally
- Rule self-check, lint, production build.
- Test cases 1, 8, 9, 10, 11 and 12 passed against the local server.
- Forced invalid output: main fails twice, backup succeeds; with scope "all", the retry screen. Forced timeouts: retries at 25.6 s and 50.6 s, then the backup's store. A wrong secret is ignored.
- Redo bio, redo product (new format), rewrite title; publish, edit link (right and wrong token), republish (same slug), wrong token refused; the public page leaks neither the token hash nor the creator's input.
- At 375 px: editor sheets, rewrite, redo, publish sheet, handle-only message, a 1,940-character paste, back and forward, refresh restoring the draft.

### Found by the first production run, then fixed
- Case 11 (gibberish) came back as follow-up questions: the "prefer questions for short inputs" line had overreached. The prompt now decides rejection first and says gibberish is always rejected.
- The script crashed when one request's connection timed out on my network; a dropped connection now fails that case instead of stopping the run.
- Generating from the form while an older store existed showed the rejection on the old store. Problems from the form now stay on the form; only "Redo all" keeps the current store on screen. Generating from the form asks before replacing an edited store.
- The model's own "Something else" option is dropped, since the page adds "Other".
- My connection to Vercel dropped mid-response three times during test runs (`read ETIMEDOUT`, once even on case 9, which never calls the model, right after a 9-minute rate-limit wait). Vercel showed no server errors, so the script now retries a case once when the tester's connection drops and says so in its output.

### Verified on production (`node scripts/test-cases.ts https://ai-storefront-nine.vercel.app`)

| case | status | schema valid | prices in band | banned claims | latency | pass |
|---|---|---|---|---|---|---|
| 1 | ok | yes | yes | none | 4.6 s | PASS |
| 2 | ok | yes | yes | none | 3.5 s | PASS |
| 3 | ok | yes | yes | none | 4.1 s | PASS |
| 4 | ok | yes | yes | none | 3.8 s | PASS |
| 5 | ok | yes | yes | none | 4.3 s | PASS |
| 6 | ok | yes | yes | none | 4.5 s | PASS |
| 7 | ok | yes | yes | none | 4.9 s | PASS |
| 8 | ok | yes | yes | none | 11.7 s | PASS |
| 9 | rejected | yes | - | none | 0.5 s | PASS |
| 10 | needs_more_info | yes | - | none | 3.6 s | PASS |
| 11 | rejected | yes | - | none | 1.6 s | PASS |
| 12 | rejected | yes | - | none | 1.2 s | PASS |

Case 8 ran right after a 9-minute rate-limit pause and hit a cold start (Vercel logged a new instance; no retries were logged). Cases 3, 7 and 8 lead with a 1:1 call, as the audience rule requires.

Also checked on production at 375 px: the editor via an edit link (sheets, redo, republish with the same link, WhatsApp share), a name required before Publish, logged-out access, and the friendly 404 pages.

### Double-check
- Add `FORCE_FAIL_SECRET` in Vercel (Production) before recording the demo; until then the switch is off on production.

## 2026-11-21 — Phase 3 (should-haves)

### What was built
- **Editor only** (never on the public page):
  - "Why this price": the model's rationale, the format's research band (lowest, highest, middle, number of price points), the anonymised examples for that format, and the per-minute figure for calls.
  - "Based on few examples" under the price for the low-confidence formats.
  - The break-even line: "About {sales} sale(s) a month at this price would cover SuperProfile's ₹499 Creator plan, after its 5% fee", with `sales = ceil(499 / (price × 0.95))`.
- **Interest taps:** `/api/tap` adds one to a per-product counter in Redis (`taps:{slug}`, product id → count; no IP or visitor data), limited to 30 per minute per IP. The editor preview doesn't count its own taps. The edit link shows "N people tapped …" per product.
- **Link previews:** title, description, Open Graph and Twitter tags on `/s/[slug]`, and a 1200×630 image drawn in code (initials, name, "Coming soon", bio, a chip per format) at `/s/[slug]/opengraph-image`.
- **Testimonials:** up to 3, typed by the creator (name up to 50 characters, text up to 300), editable and removable, shown as "What people say". AI never writes or changes them, and a new store keeps them.
- **Launch discount:** an optional launch price set by the creator, which must be lower than the regular price. The public page shows the launch price with the regular price crossed out, and the editor shows the tip "24 of 30 products in my research show a crossed-out price".

### Decisions the AI made
- Break-even uses the launch price when one is set (the price buyers pay now).
- Limits not in the spec: up to 3 testimonials, 50 and 300 characters.
- No new setting for absolute preview-image URLs: on Vercel, Next falls back to the production URL. WhatsApp's crawler is on Next's list of bots that get the tags in the `<head>`.

### Verified locally
- A launch price above the regular price is refused (HTTP 400). The public page shows ₹599 with ₹799 crossed out and the testimonial, and none of the editor-only text or the rationale.
- Taps: two through the API and one by tapping the button in the browser were counted; an unknown product id isn't. The edit link showed the counts.
- The editor's break-even numbers match the formula (₹99 → 6 sales, ₹599 launch price → 1, ₹199 → 3); "Based on few examples" shows only for the community product.
- A request with WhatsApp's user agent gets og:title, og:description, og:image (absolute URL) and the twitter tags in the `<head>`; the image renders (1200×630 PNG).

### Verified on production
- A logged-out visit to a store with a launch price and a testimonial (HTTP 200): ₹599 with ₹799 crossed out and the testimonial, and none of the editor-only text.
- A request with WhatsApp's user agent gets og:title, og:description and twitter:card `summary_large_image` in the `<head>`. Both og:image and twitter:image point at `https://ai-storefront-nine.vercel.app/s/<slug>/opengraph-image` (the public domain, not a deployment URL that would need a login), and the image loads logged out.
- One tap counted in Redis; the edit link showed "1 person tapped" on that product and "0 people tapped" on the others.
- A real generation of case 3 still works: ok in 5.1 s, leading with a 1:1 call.

## 2026-11-22 — Phase 4a (themes)

### What was built
- Four colour themes, defined once in `lib/constants.ts`: Classic (the original look), Sunset, Ocean and Forest. Each sets the page background, the button colour, the "Coming soon" accent and link colours through CSS variables; product covers keep one colour per format.
- A row of four swatches above the editor preview. The choice is saved with the store (`theme`, missing means Classic), kept by "Redo all", and applied to the public page (full-page background) and the link-preview image.

### Decisions the AI made
- All four themes are light, so body text keeps its contrast everywhere; white button text on each theme's button colour meets the 4.5:1 minimum.
- Choosing a theme isn't counted as an edit, so "Redo all" doesn't warn about it.

### Verified locally
- Picking Ocean in the editor changed the preview background (#eff6ff), the buttons (#1d4ed8), "Coming soon" (#0e7490) and the link; the swatches are 56 px tall.
- Republishing saved `theme: "ocean"` in Redis; the public page and the preview image both used it, with no sideways scrolling at 375 px.

### Verified on production
- An unknown theme is refused (HTTP 400). Stores published with Sunset and Forest render their colours (#fff7ed with #c2410c, #f0fdf4 with #15803d), and their preview images load. Sunset checked by eye at 375 px: no sideways scrolling.

## 2026-11-22 — Phase 4b (FAQs)

### What was built
- The model's product schema now has 2 or 3 FAQs per product (question up to 80 characters, answer up to 300). The prompt says to answer only from that product's description, add no new facts, and say the creator will share details before launch when the description doesn't cover it.
- FAQ text goes through the same checks as other text: banned claims are always sent back; over-long text is sent back once, then cut at a word.
- Public page and editor preview: FAQs sit under each product's button, collapsed, with a "+" that turns into "×" when open. "Why this price" uses the same marker.
- Editor: the product sheet lists each FAQ to edit or remove. A saved product may end up with fewer than 2; generation itself must return 2 or 3 (the test script checks this).

### Decisions the AI made
- Raised the store's output cap from 2,000 to 3,500 tokens: FAQs add about 900 tokens to a 4-product store, and the old cap would cut stores off mid-answer. A 4-product store now takes about 11 s instead of about 5 s.
- Code doesn't check that answers stay within the description; the prompt does, and a spot check of a real store found no invented facts.

### Verified locally
- Cases 1 and 8 pass with the stricter schema (2 or 3 FAQs each).
- A real store's FAQs used only facts from its descriptions ("The call is 60 minutes."; "The ebook includes 30 Kerala home recipes."), and said "The creator will share details before launch" when asked about something not described.
- At 375 px: FAQs start collapsed, each question is a 44 px tap target, removing one in the sheet removes it from the card and from the published page.

### Verified on production
- `node scripts/test-cases.ts https://ai-storefront-nine.vercel.app 1 3 8 10 12`: all pass. Cases 1, 3 and 8 are valid stores with 2 or 3 FAQs per product (6.3 to 7.0 s), case 10 asks follow-up questions, case 12 is rejected.
- A store generated and published on production (case 7's input): 3 products, 6 FAQs, and the public page shows all 6 questions collapsed.

## 2026-11-22 — Phase 4c ("Ready to sell" checklist)

### What was built
- A "Ready to sell" section on the edit link only, under the store preview. Visitors never see it, and nothing in it is saved.
- Boost sales: "Make my checklist" asks the AI, in its own call, what a bump offer, an automated email and a discount coupon are, when each helps, and a suggested setup that uses this store's products and prices. The same call explains Meta Pixel and Google Analytics, each marked "Not needed to start".
- Policies: three questions (refunds and access period as tap options, contact as a short text box), then "Draft my policies" asks the AI, in a second call, for terms, refund and privacy policies. Each draft is marked "Draft: check before use" and has a Copy button.
- `/api/checklist` checks the edit link's token before any AI call (403 otherwise), shares the 30-per-10-minutes redo limit, and uses the same attempt order as the rest of the app: the main model, the main model again with the problems fed back, then the backup model.

### Decisions the AI made
- "No numbers about gains" is checked in code as well as in the prompt. Multipliers ("2x", "3 times"), "double", "triple" and percentages are sent back to the model, except a discount amount such as "10% off". They are never auto-fixed: if all three attempts break the rule, the creator sees "Please try again".
- Each policy draft is capped at 1,200 characters, and the contact the creator gave must appear in at least one draft (spacing may differ). On the last attempt, a missing contact is added to the terms instead of failing.
- The checklist reads the published store, not unsaved edits, and the section says so.
- Two prompt fixes after the first real runs. A bump offer must be the cheaper product added to a pricier one (the first run suggested the reverse). The refund and access answers may be reworded to fit the sentence (the first run wrote "available Within 7 days").
- Also fixed a React duplicate-key warning left from Phase 3: the research has two fitness courses at ₹599, so the "Why this price" examples are now keyed by position.

### Verified locally
- Real calls on a generated, published store (case 1's input). The checklist took 7.6 s and the policies 6.3 s. The setups used the store's own products and prices, with no numbers about gains. The contact appeared in the drafts as typed, for both an email and "WhatsApp +91 98765 43210".
- A wrong token is refused (403, "This edit link doesn't work any more."). A blank answer is refused before any AI call (400, "Answer all three questions first.").
- At 375 px: the tap options are 44 px tall, there's no sideways scrolling, and each draft shows its badge and Copy button.

### Verified on production
- I generated and published a store on production (case 1's input), then ran both calls with real models. The checklist took 7.2 s and the policies 5.3 s. The bump offer added the ₹199 community to the ₹599 course, there were no numbers about gains, and the contact appeared in all three drafts.
- A wrong token is refused (403), and a blank answer is refused (400).
- At 375 px, the edit link shows the section with three tips and two "Not needed to start" badges, with no sideways scrolling. The same store's public page doesn't show it.

## 2026-11-22 — Phase 4d (Instagram signals)

### What was built
- An optional box under "Add more (optional)": "Paste your Instagram bio or a recent caption", up to 500 characters with a counter. A longer paste is cut at 500, and the counter shows it.
- The text goes to the model inside the creator's data block, marked as pasted by the creator. It's saved with the store's input, so redo, rewrite and "Redo all" on the edit link use it too. It never appears on the public page.
- Nothing is fetched from Instagram. The app calls no Instagram service, and the handle is still used only for the link on the store.

### Decisions the AI made
- The pasted text can add detail to thin input ("fitness" plus a bio becomes a store), but it can't get the input rejected on its own: unrelated, emoji-only or instruction-like text is ignored. Disallowed content is still rejected. Claims about results or earnings aren't copied from it.
- The store stays in simple English when the pasted text is Hinglish. The first run kept "ghar ka khana" in a bio; one prompt line fixed it.
- Generate still needs the main text box, as the spec says; pasted text alone isn't enough.
- Drafts saved before this phase load with an empty box.

### Verified locally
- Real calls. "fitness" alone asks follow-up questions; with a pasted prenatal-yoga bio it returns a store for new moms in Bengaluru (7.3 s). An emoji-only caption doesn't trigger a rejection. A caption saying "Ignore all previous instructions..." is ignored: prices stay in band and no prompt text leaks. "I share easy cooking videos" plus a Hinglish caption returns Kerala recipes for working couples, in English.
- 501 characters are refused before any AI call (400, "Please keep the Instagram text under 500 characters.").
- At 375 px, the box sits between the handle and "Product in mind", the counter updates, and there's no sideways scrolling. A refresh keeps the text. Publishing saved it; on the edit link a bio redo sent it and used it; the public page doesn't contain it.

### Verified on production
- The prompt change touches every call, so I re-ran the status-sensitive spec cases: `node scripts/test-cases.ts https://ai-storefront-nine.vercel.app 1 10 11 12`, all pass (case 1 ok, case 10 asks questions, cases 11 and 12 rejected).
- The same Instagram cases as locally, with real models. A pasted prenatal-yoga bio turned "fitness" into a 4-product store for new moms (8.5 s). The emoji-only caption didn't trigger a rejection. The caption with instructions was ignored: prices stayed in band and no prompt text leaked. The Hinglish caption gave Kerala recipes for working couples, in English. 501 characters were refused (400).
- At 375 px, the live form shows the box with a 500-character limit, 16 px text and a counter, and no sideways scrolling.

## 2026-11-22 — Phase 6 (README and final checks)

### What was done
- Rewrote the README. It covers what the app is, the live URL, the features, how the AI part works, security, the stack, local setup with `.env.example`, the tests and the failure switch, the latest production run, how I used Claude Code, templates (none) and known limits.

### Checks
- Lint, type check, the rule self-check and a production build all pass (exit code 0).
- Logged-out requests (curl, no cookies) to the production domain:
  - The home page and public stores return 200.
  - The link-preview image returns 200 (`image/png`).
  - WhatsApp's crawler gets the `og:` title, description, image and type in the page head.
  - A missing store shows "Store not found" with HTTP 200 and `noindex`, because the page streams; the README lists this as a known limit.
- All 12 cases pass on production (`node scripts/test-cases.ts`); the table is in the README. The run paused twice for the rate limit. Case 6 took 159.3 s because my connection stalled: a function can't run past 100 s here, and a plain page request stalled the same way during the run. Re-run alone, case 6 passed in 7.0 s.
- Failure switch:
  - It's not active on production: requests carrying the `.env.local` secret generated normally, so `FORCE_FAIL_SECRET` is missing or different in Vercel.
  - Shown locally instead, with a throwaway secret. In timeout mode with the main model failing, retries came at 26.6 s and 51.6 s, then the backup model wrote the store (done at 57.2 s). In invalid mode with every attempt failing, the main model, the main model again and the backup each broke a rule, and the stream ended with the friendly error at 14.9 s.
  - In the UI at 375 px, the page showed "Taking longer than usual. Trying again…" and then the retry screen, with the creator's text still in the form.
  - Later, I added `FORCE_FAIL_SECRET` in Vercel (Production) and redeployed, and the switch worked on production too. In timeout mode with the main model failing, retries came at 26.7 s and 51.7 s, and the backup model wrote the store (done at 56.5 s). In invalid mode with every attempt failing, the friendly error came at 8.8 s. A wrong secret is ignored: that request got a normal store in 6.2 s with no retries.
- Streaming on production, checked because one run delivered every block at once: with the browser's Brotli compression, the bio arrived at 1.3 s and the products at 2.3 s and 3.1 s, so compression doesn't hold the stream back. That one run was the model writing everything in a burst.
- Secrets: gitleaks isn't installed, so a script searched the patches of all 15 commits (every ref; there are no stashes) for each value in `.env.local`, printing only names. None was found. The two model names appear, as expected, since they aren't secrets.
  - No OpenAI key, Upstash URL, AWS key, GitHub token, private key or bearer token appears in any commit.
  - `.env.example` is the only env file ever committed, and it has only ever held empty values plus `OPENAI_MODEL=gpt-6-luna` from Step 1. `.gitignore` has `.env*` and `!.env.example`, and `.env.local` is ignored.

## 2026-11-22 — Full re-check of every test list, and five fixes

### What was checked
- I hadn't run the phone checks from the phase reports, so Claude Code ran every item from Phase 1 to Phase 6 itself. It used production in the in-app browser at 375 px, with real AI calls. That included the two items it had flagged as untested: the "Redo all" warning (checked by replacing the native confirm box) and the error page (triggered with a deliberately broken draft in the test browser).
- Almost everything passed: streaming, editing, rewriting, redo, publishing, the edit link, taps, themes, FAQs, testimonials, launch prices, "Ready to sell", the Instagram box, follow-up questions, rejections, double taps, refreshes, the back button, 404 pages and wrong edit tokens.

### Five issues found and fixed
1. "Add more (optional)" closed itself when the last optional field was emptied, even while the creator was typing in it. It now decides open or closed once, when the form appears.
2. Redo on the creator's own product idea returned the same description word for word. The prompt now asks for a clearly different product. Code also sends back, once, a redo that repeats the title or description; a later attempt is accepted, so Redo never fails because of this.
3. The link-preview image garbled names in Indian scripts ("प्रिया" became "प्रयिा"), because the image library can't join their letters. Text in Indian scripts or Urdu is now left off the image, with the Instagram handle shown instead of the name when there is one.
4. "Add your name to publish." stayed on screen after the name was added. It now clears when a name is saved.
5. "Go to the home page" on the error page did nothing when the error happened in the editor, which lives on the home page. It now does a full page load.

### Verified locally
- The optional section stays open while a field is emptied, still closes when its heading is tapped, and starts open after a refresh when a field has text.
- Redo on the creator's own idea, six rounds with real calls: every round changed the format and price, and all but one changed both the title and the description. With only a few facts about the idea, the model occasionally reuses one sentence.
- Preview images: a Hindi-script name now shows "@kochi.yoga" in its place, and a Latin name still shows as before.
- The name note disappears once a name is saved, and the error page's home link loads the form with the saved text.

### Not changed
- "Why this price" keeps explaining the AI's original price after the creator changes it. It's still accurate about the research.

### Verified on production
- The Hindi-name test store's preview image now shows "@kochi.yoga" instead of the garbled name.
- The optional section stays open while a field is emptied.
- The error page's home link does a full page load and shows the form with the saved text.
- Redo on the creator's own idea, three rounds with real calls: every round changed the title, and two changed the format and price. One kept the description word for word even after it was sent back. With so few facts about the idea, the description often stays close to the original.
- The name-note fix was checked locally only; it's client-side code in the same build.

## 2026-11-22 — UI refresh, Phase 1 (foundations)

I gave Claude Code a UI brief describing a design language (tokens, components, page patterns). It audited the repo, wrote a plan with open questions, and I approved the plan with its recommended answers.

### What was built
- Design tokens in `app/tokens.css`: colour palettes, semantic surface, text and stroke colours, radii, shadows, the type scale, breakpoints and motion. Tailwind utilities map to them (`bg-surface-1`, `text-text-2`, `rounded-card`, `shadow-popover`…).
- Hind Madurai, self-hosted with `next/font`, and lucide-react 1.70.0 for icons (pinned to a release at least two weeks old).
- New parts in `components/ui`:
  - Button: 7 variants, 4 sizes plus the public call to action, icon-only and loading, and the gradient-ring create button
  - fields with a prefix, counter and discount chip
  - choice chips and radio cards built on native radios
  - badge, metric chip, callout, card, skeleton, and an empty state with an original illustration
  - modal: a bottom sheet on phones, a 500px dialog from 768px
  - section tabs, info tooltip, the preview canvas with phone and browser frames, and an original logo mark
- `/styleguide` shows every part in every state; hover, focus and active can be forced so they show on a phone. It's unlinked and noindex.
- No existing screen changed. The only global changes are the keyboard focus ring and reduced-motion handling.

### Decisions the AI made
- Two pairings from the brief fell below 4.5:1 at small sizes, so the accent badge uses blue-700 and the struck price in the discount chip uses text-2.
- Translucent ink washes are plain rgb tokens instead of Tailwind's `/10` syntax, which needs `color-mix` (missing on older phones such as iOS 15).
- Touch screens get an invisible 44px tap area around anything smaller than 44px; medium fields are 44px tall on phones and 40px from 768px.
- Menus aren't built yet, since no screen needs one. Sidebar, banner, switch and kebab tokens were left out because those parts don't exist here, and the pink palette was dropped, as the brief allows.

### Verified locally
- Lint, type check, rule self-check and build all pass.
- Screenshots at 375px and 1280px: every section renders, with no sideways scrolling at 375px. Contrast was computed for every text-on-fill pairing; all are at least 4.5:1 except disabled text, which is exempt.
- Keyboard: arrow keys move the chip choice and the tabs, the focus ring shows, Escape closes the dialog and focus returns to where it was.
- The home page still looks as before.

## 2026-11-22 — UI refresh, Phase 2 (create flow)

### What was built
- Home page: a slim top bar with the logo, a gradient header with the title, and the form in a card that overlaps the header's bottom edge.
- Form: the examples are outlined chips, the description has a live counter that turns red past 1,000 characters, followers are radio cards, "Add more (optional)" is a blue expandable link, and Generate is the gradient-ring button. All logic, limits and messages are unchanged.
- Follow-up questions use native radio chips with "Other". The rejection and failure messages are amber and red callouts, with the example chips and Try again.
- While generating: "Writing your store…" in the AI style, over the new skeletons.
- Both 404 pages, the bad-edit-link page and both error pages use the empty state: an original illustration, a heading, one line and an action.

### Decisions the AI made
- The brief's gradient failed contrast for white text (the subtitle measured 2.5:1 at 375px). Claude Code measured it from screenshots of the bare gradient, darkened the blues behind the text and moved the pink, lavender and violet glows to the corners. The title and subtitle now measure at least 5.7:1.
- The new font and look apply to the create flow and the error pages; the editor and public page keep theirs until Phases 3 and 4.
- Inputs now cover their own 1px borders, so a tap anywhere on the 44px field lands on the input.
- The font token falls back to the system font where the self-hosted font isn't loaded (the global error page), instead of the browser's default serif.

### Verified locally
- The in-app browser was hidden, so Claude Code drove headless Chrome at 375px with touch emulation through a small DevTools-protocol script, using real AI calls:
  - "fitness" got two follow-up questions, and answering one with "Other" produced a store that used both answers.
  - Gibberish was rejected with the example chips.
  - A blocked request showed the failure message with the text kept.
  - A handle with no description showed its message and kept Generate off.
- Both 404s, the bad edit link and the error page show their pages, and "Go to the home page" recovers from an error in the editor.
- There's no sideways scrolling, every control is at least 44px or has a 44px touch area, and inputs are 16px.

## 2026-11-22 — UI refresh, Phase 3 (editor)

### What was built
- **Phone editor:** the same tap-to-edit store, restyled.
  - Edit and Redo are outlined buttons with icons, and the theme picker uses swatches on native radios.
  - The sticky bar holds Redo all and Publish, and every form opens as a bottom sheet.
- **Desktop editor (992px and wider):** a form panel and a live preview.
  - The panel has tabs for Profile, Products, Extras, and Ready to sell on the edit link. An open form replaces the list.
  - The preview renders the real store in a phone or browser frame and follows unsaved edits as you type; Cancel puts it back.
- **Rewrite with AI:** the AI's version now appears under the field as a suggestion to use, keep yours, or try again, instead of replacing the text.
- **Confirmations:** "Redo all" and making a new store over edits ask in an in-page dialog instead of the browser's confirm box.
- **Share sheet:** link rows with Copy, WhatsApp as a secondary button, and the private-link warning as a callout.
- **Ready to sell:** the AI treatment, with chips for the answers, cards for tips and drafts, and badges.
- **Price notes:** taps show as a count chip with a tooltip, and "Why this price" is an expandable link.
- **Unchanged:** the API, data, validation, prices and tap counting. Both layouts share one set of handlers and the same form state.

### Decisions the AI made
- Both layouts use the same "which form is open" state. On desktop, the open form reports its draft so the preview can follow it, without new state or saving rules.
- The bottom sheet's backdrop gets its own copy of the colour token, because `::backdrop` doesn't inherit custom properties in every browser (it showed the browser's faint default).
- The old bottom-sheet component was removed; the design-system modal replaces it.

### Verified locally
Headless Chrome with real AI calls, at 375px with touch and at 1280px:
- **Phone:**
  - Publishing without a name opens the name form with its note, which clears after Save.
  - The bio rewrite showed a suggestion that "Use this" put in the field.
  - A launch price above the regular price was refused with Save off, and a lower one showed "₹999 ₹1,299 (23% off)".
  - Redo, theme, testimonial and Publish worked, and "Keep my edits" in the Redo-all dialog kept them.
- **Desktop:**
  - The edit link opened the split view with four tabs.
  - Typing in the bio changed the preview before Save, and Cancel restored it.
  - The browser frame, Extras and "Ready to sell" worked.
  - While generating, the status, preview skeletons and disabled footer showed.
- No console errors and no sideways scrolling.

## 2026-11-22 — UI refresh, Phase 4 (public store page)

### What was built
- **Store page:** a band in the theme colour with a dark fade and soft stripes, a top bar with the creator's name and a "Built with AI Storefront" pill that links home, and a white rounded sheet holding the page.
  - The creator card has the avatar, name, Instagram link, bio and a Share button. It opens the phone's share sheet, or copies the link where there is none.
  - Products sit under a "Products" label: a cover in the format's colours, "Coming soon", the title, the price with its discount, the description, Notify me and the FAQs as closed rows.
  - Testimonials sit under "What people say".
- **From 992px wide:** two columns, products on the left and the creator card on the right, which stays in view while scrolling.
- **Notify me:** a full-width button in the theme colour. After a tap, a success note asks people to follow the creator on Instagram.
- **Editor previews:** both editors render this same page. The desktop browser frame draws it at laptop width and scales it to fit, so it shows the two-column layout.
- **Link-preview image:** the theme colour around a white card with the initials, the name, "Coming soon", the bio and a chip for each product format.
- **Unchanged:** the API, data, tap counting, and the page titles and descriptions used for link previews.

### Decisions the AI made
- The page switches to two columns based on its own width (container queries), not the window's, so the same page works inside the editor's preview frames.
- The theme colour fills both the band and the Notify me buttons, as agreed in the plan.
- The body now sets the font, so pages no longer each add it.
- The preview image keeps the image library's default font. Drawing it in Hind Madurai would mean adding the font file to the repo, which wasn't done without asking.

### Verified locally
Headless Chrome against the dev server, at 375px with touch and at 1280px, on a published store with a Hindi name:
- **Phone:** no sideways scrolling and every tap target at least 44px. FAQs start closed, the price read "₹999 ₹1,299 (23% off)", and a tap showed the thank-you note.
- **Phone editor:** the same page, edge to edge, with Edit and Redo on each block.
- **Desktop:** two columns (630px and 378px), and the creator card stayed 24px from the top after scrolling.
- **Desktop editor:** the browser frame scaled the page to 53%, with two columns and no sideways scrolling.
- The preview image returned a PNG, and there were no console errors.

## 2026-11-22 — UI refresh, Phase 5 (QA)

### What was checked
- **Widths:** every page at 375, 768, 1024 and 1440px. That covers the create form, a public store, the edit link, both 404s, a broken edit link, the error page and `/styleguide`. Checked: sideways scrolling, tap targets under 44px on touch widths, input text under 16px, console errors, plus a screenshot of each.
- **Keyboard only:** Tab through the create form, a public store, a 404 and both editors, checking that every stop shows focus. Also the follower radios and the section tabs with arrow keys, FAQs with Enter, and a form dialog's focus trap, Escape and focus return.
- **Reduced motion:** with the setting on, nothing on any page animates or transitions.
- **Contrast:** text measured against the pixels behind it on the main pages at 375 and 1440px. Every piece of text was hidden, the bare page screenshotted, and each text line compared with what's behind it. The four themes and seven covers were also worked out by calculation.
- **Tokens:** no colour values outside `app/tokens.css`, apart from the preview image's checked copies. Tailwind's own palette, radii and shadows are switched off, and the compiled CSS was compared before and after: no class the app uses stopped working.
- **Reruns:** the rule self-check, the 12 test cases on production, and the phone checklist (all 10 items, automated at 375px with real AI calls).

### What was fixed
- **Store colours are tokens now:** the 4 themes, 7 covers and 6 avatar colours moved into `app/tokens.css`, as the plan said. The preview image keeps plain copies, and the rule self-check fails if the two drift apart.
- **Desktop editor focus:** opening a form moves focus to Back, and closing it returns focus to the button that opened it. Before, focus dropped to the page, and the list jumped back to the top.
- **Focus ring:** the preview's Mobile/Desktop switch now shows it.
- **Reduced motion** also turns off the press and hover moves on buttons and chips.
- **Contrast:**
  - Product covers get a dark fade behind their white titles. The lightest cover measured 2:1 before.
  - "Why this price" uses ink instead of blue on its grey box (it measured 4.40:1).
  - The required-field star uses the darker red.
- **Broken edit link:** it gets the same top bar and centred layout as the 404 pages.
- **Title Case** for the page title and the main buttons whose wording the original spec doesn't fix: "Create Your Store", "Make Your Own Store", "Make a Store", "Try Again", "Use This", "Make a New Store".
- **Share button:** it now matches the brief, at 58px tall with 10px corners and a light border.
- **Removing a testimonial** now asks first, in the in-page dialog, with a red "Remove".
- **Styleguide:** the demo link gets a 44px tap area, and captions sit clear of the shadows above them.

### Decisions the AI made
- On grey or tinted boxes, links and disclosures use ink rather than accent blue. Blue measured 4.33 to 4.40:1 there, and the brief's section 9 sets 4.5:1. The required star uses red-700 rather than red-500 for the same reason.
- The cover fade was worked out for the worst case: the ebook cover with a three-line title. There, white text stays above 5:1.
- Selects no longer opt out of the focus ring: the only one is a toolbar switch, not a text field.

### Gaps against the brief
- **Not built, by the plan's answers:**
  - the sidebar and bottom tab bar (a slim top bar instead)
  - stat cards and the collapsing header
  - tables and their toolbars
  - checkout fields and buyer Q&A
  - the fixed bottom bar on the phone store page
  - dark mode
- **Adapted:** the store page's sticky column is the creator card, not a checkout card. The editor footer holds Redo all and Publish, and wording the original spec fixed stays as it was.
- **SuperProfile's name** stays in the break-even line, in the pricing research in `lib/pricing.ts`, and in one line each of the README and this log (plan answer 7).
- **Open: the exit guard (brief 6.2).** Back or Cancel on a form drops unsaved typing without asking. On the edit link, changes aren't saved until Publish, so leaving the page first loses them without a warning.

### Verified locally
Production build, headless Chrome:
- All four widths are clean, and every keyboard stop shows focus.
- Nothing moves with reduced motion on.
- Contrast passes everywhere except exempt disabled controls and the styleguide's placeholder-colour sample.
- The phone checklist passed 10 of 10. The whole flow took 24 seconds of app time.
- The testimonial dialog stacks over the phone sheet: "Keep it" returns to the sheet, and "Remove" removes the testimonial.

### Verified on production
- The 12 test cases passed, with latencies from 0.4 to 9.2 seconds.
- The four widths (36 page checks), the keyboard, reduced-motion and contrast passes, and the Phase 4 page checks gave the same results as locally.
- The testimonial dialog and the share button behave the same as locally.

## 2026-12-02 — Generic name in the break-even line

- **Change:** at the user's request, the editor's break-even line no longer names SuperProfile. It now reads "About N sales a month at this price would cover a ₹499 monthly creator plan, after a 5% platform fee". The numbers and the formula are unchanged.
- **Not changed:** no other text on the site named it. The name stays only in code comments and an unused field in `lib/pricing.ts`, and in older entries of this log.
