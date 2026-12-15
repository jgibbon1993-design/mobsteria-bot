# Mobsteria Bot — MOB COMMAND

**Latest published build: v2.3.78 (14 December 2026).** Experimental: JavaScript syntax checked, but new HAR-derived gameplay flows have not yet been tested on a live account. Observe the first run before leaving it unattended.

## Install / update

**[Install the Tampermonkey userscript](https://raw.githubusercontent.com/jgibbon1993-design/mobsteria-bot/main/Mobsteria_Bot.user.js)**

Auto-update metadata:
https://raw.githubusercontent.com/jgibbon1993-design/mobsteria-bot/main/Mobsteria_Bot.meta.js

If your installed script lacks Tampermonkey update/download URLs, install the raw script once to subscribe to future updates. Tampermonkey checks for updates at browser-configured intervals, not instantly.

## Current goal — Bullets → Cash → Rank

In **Arsenal** mode, the bot checks bullet purchases and permitted local garage/crusher activity, claims rewards, and builds cash through eligible activities before spending spare resources on XP. The default **$150,000 working-capital reserve** protects money needed for repairs and trading; adjust it in Strategy. Factory purchases compare available two-pack combinations and bonuses, and the garage uses conservative disposal guards.

The adaptive ranking fallback uses the locally observed factory price. When cash exceeds the protected reserve plus approximately 200 bullets' purchase value (minimum $250k, or $500k until a price is observed), ordinary crimes/GTA/heists can pursue XP; jobs still value bullet rewards.

## Compact interface (2.3.55–2.3.56)

The old large command-centre dashboard has been replaced with a narrow toolbar. Start/Stop is always visible, with a persistent instant-search field and direct **Home, Bullets, Cash, Rank, Solver, More** tabs. Tasks are grouped by purpose; changes use the existing settings and scheduler. **More** contains the full original advanced settings, diagnostics and logs. Search / selects an existing control by name; Escape clears it. All views were smoke-tested using mocked game state, not a live account. The bot retains its pre-existing gameplay logic.

## Solver detection repair (2.3.57–2.3.58)

The script now recognises the current React `ScriptCheckChallenge` eight-photo grid from the December 2026 HAR without depending on a specific image filename. It selects by visible card order, verifies the matching selection styling, and locates the current verification button. Image data is labelled by actual PNG/JPEG/WebP/GIF signature before being sent to an AI provider.

Under **Solver**, live diagnostics distinguish the eight-photo layout from canvas-type challenges (which are not supported by the eight-photo vision classifier), missing API keys, inactive bot, and a competing tab lease. **Test Gemini** and **Test Qwen** now make an inexpensive, real image request with a 16px test image. This tests the image API route, not classification accuracy. API billing/quotas and successful challenge submission cannot be verified without using the account live. No HAR credentials or image files have been uploaded.

## Travel A/B — independent module (v2.3.60)

Open the **Travel** tab to switch on automatic metro journeys and choose
City A, City B, how much cash to keep after the fare, and the readiness check
interval. Travel works even when both **Drug Trading** and **Supply Lines
Smuggling** are turned OFF. If the character starts outside A/B, the **Join the loop from another city**
toggle (ON by default) permits one trip to City A first. It then alternates
A ↔ B as soon as the game's real cooldown, destination locks and funds permit.

The previous travel loop inside Drug Trading has been removed. That module
now handles only local drug buying/selling; it may optionally prepare a
profitable cargo before the independent travel module changes district.
Supply Lines retains its own controls for completing deliveries.

The bot keeps a per-character pending travel record so an uncertain request
cannot immediately duplicate the fare. It will not interrupt an active OC
or take unexpected destinations: only A, B, or the initial join to A are allowed. Transit
inspections may confiscate contraband and repeated fares can consume cash.
The script logs *observed* nerve/focus/wit gains after travel without
inventing an XP or resource reward amount.

The release passed JavaScript syntax checks and simulated tests for a
successful journey, cooldown, insufficient funds, locked city and starting
outside the route. A live account has not yet been tested.

## Notable changes

- **v2.3.76:** Use the actual `/legacy/data` endpoint confirmed in the 15 Dec HAR. Recognise Scrap Collector, all ranks and loot prerequisites. Verify the complete original allocation, maximise valid loot spending after the relevant speciality, and restore gateway talents before dependent unlocks. Removed experimental page scraping; previous failed-read retry timer is superseded. Continue ranking normally when setup cannot be verified before a reset. Syntax and simulated round-trip tests passed; live gameplay not tested.

- **v2.3.75:** Attempt the Legacy bonus before resource bursts, but continue normal ranking if the original allocation cannot be read, page navigation fails, or insufficient points are available. Retry after two minutes (persisted across page reloads). Avoid forced reload loops. After a reset, require restoration before fallback; server challenge/auth/rate-limit guards remain authoritative. Syntax checked and mock fallback tests passed; not live-tested.

- **v2.3.74:** If the Legacy JSON read is unavailable, open the recorded `/game/home/legacy` route and read the rendered page's structured talent allocation. Require a unique complete allocation reconciling all points before resetting. Use verified temporary write responses for normal restoration. The page component data shape is not captured in the HAR, so the fallback is experimental; resource actions remain blocked if it cannot verify the original. Syntax and mock allocation tests passed; not live-tested.

- **v2.3.73:** Crimes, GTA and heists no longer run without a verified level-5 Legacy speciality allocation. Missing character ID, unreadable original talents, insufficient points and failed upgrade verification hold the resource action instead of falling back to unboosted spending. Logs identify the reason; allocation reads retry after two minutes. The original-allocation read endpoint still needs live verification; the captured HAR only proves reset/spend responses. Mocked guards and syntax checked; not live-tested.

- **v2.3.72:** Piracy is part of Crimes, with an individual switch on Ranking and piracy options inside Crimes settings. No independent cash scheduler slot. Piracy respects the master switch, nerve burst and floor, existing risk limit and its saved preferences; it receives rotation/periodic XP-mode turns and works alone. Syntax and mock scheduling tests passed; not live-tested.

- **v2.3.71:** Independent pickpocketing, car break-ins, shoplifting and burglary switches on Ranking and detailed Crimes settings. The crime master switch still pauses all four. XP ranking and rotation only consider enabled crime types; burglary can run alone in all modes. Existing car break-in and burglary preferences are preserved; new switches default on. No Legacy reset when every crime is disabled. Syntax checked and mocked crime selection tested; not live-tested.

- **v2.3.70:** New-install and one-time existing-settings defaults for the recent garage, upgrade, smuggling and resource changes. Upgrade cap rises from the old $25,000 default to $170,000; legacy 45-minute garage and 5-minute smuggling check intervals migrate to 10 and 3 minutes. Relevant modules and repair/crush, protection, locked upgrades and delivery completion are enabled; sales and relocation remain disabled. Custom numerical limits, valid city pair, cash reserves, strategy and OC settings are preserved. A previous-settings backup is saved locally. Syntax and mocked migration tests passed; not live-tested.

- **v2.3.69:** Locked-only vehicle upgrades use the captured Supply Lines API, independently of visible tabs. All four upgrade types are supported up to level 5. Existing per-upgrade cap and cash reserve are respected; upgrades prioritise lower levels and speed for XP. Unlocking, busy cars and unverified purchases are guarded. Syntax checked and mocked upgrade selection tested; not live-tested.

- **v2.3.68:** Garage now repairs and crushes verified unlocked local cars whenever both costs fit the budget. Removed automatic sales, relocation and unlocked smuggling-reserve exceptions. Existing optional high-capacity auto-lock protection remains. Locked cars are not repaired or crushed by this workflow. No profitability checks; every crushed car must be confirmed at 0% damage. Syntax checked and budget selection tested with mocks; not live-tested.

- **v2.3.67:** Mandatory repair before crushing, including 90–100% damage; no profitability or bullet-price restriction. Locked local cars can be repaired but not crushed. Existing per-car repair budget and cash reserve remain. Fully repaired cars can be processed even when another car is waiting for repair. Old default 45-minute garage interval migrates to 10 minutes. Syntax checked and repair selection tested with mocks; not live-tested.

- **v2.3.66:** Locked vehicles smuggle only between configured Travel A/B cities, with XP-first scoring and profitable cargo preferred; garage relocation excludes locked cars. Legacy specialist bursts preserve capacity and allocate remaining points to observed GTA loot ranks, then restore a persisted original allocation. The candidate read endpoint has not been verified live; no reset is attempted without a complete, reconciled allocation. Syntax checked and allocation planning tested with mock data; not tested on a live account.

- **v2.3.65:** OpenRouter backup automatically tries the other free models when one returns a rate-limit (429) or server error.
- **v2.3.64:** Backup vision solver now defaults to free OpenRouter models (`google/gemma-4-31b-it:free`, `google/gemma-4-26b-a4b-it:free`); paid Qwen-VL models remain selectable. Free tier: 50 requests/day, or 1,000/day after buying $10 credit once. Create a key at openrouter.ai/keys. Not yet tested live.
- **v2.3.63:** Qwen-VL backup now runs through OpenRouter (no phone verification needed; create a key at openrouter.ai/keys). Models: `qwen/qwen3-vl-235b-a22b-instruct`, `qwen/qwen3-vl-32b-instruct`, `qwen/qwen2.5-vl-72b-instruct`.
- **v2.3.62:** Replaced the OpenAI Vision backup with Qwen-VL. Gemini remains primary. Previously saved OpenAI key/settings are no longer used. Not yet tested against a live challenge.
- **v2.3.50:** Fixed job reward parsing from the 6 Dec 2026 HAR (min/max cash, bullets and XP), joinable multiplayer lobbies, Arsenal strategy selection, and earlier Empire collection.
- **v2.3.51:** Configurable working-capital reserve, two-pack bullet purchase optimisation and alternative-factory price alerts.
- **v2.3.52:** Selective and value-conscious local garage repairs, guarded car sell-versus-crush decisions, no blind repeats after uncertain responses.
- **v2.3.53:** Optional Pirates / Piracy earning module (captured game endpoints) and owned-Laundrette Dirty Money conversion.
- **v2.3.54:** Arsenal goal automatically shifts remaining XP-style activities from cash emphasis to rank when enough working capital and bullet-buying budget are available.
- **v2.3.49:** Gemini remains primary image classification; optional whole-grid vision backup (OpenAI until v2.3.61, Qwen from v2.3.62) with locally stored API key. Ambiguous results remain manual.

## Known limits / cautious behavior

Automating gameplay does not guarantee winning, valid CAPTCHA answers, maximum yield, or permission under the site's rules. The new garage sell/crush and piracy flows are irreversible or consume resources and need live verification. The bot does not gamble to generate cash, purchase a $10m factory, or automatically start PvP kills. Achievement-point redemptions, scratch cards and live-event prizes are promising potential bullet sources, but their claim/spend payloads were not verified from the supplied HAR; they are not silently automated.

The HAR contains session information and must **not** be committed or shared publicly. API keys live in local Tampermonkey storage, not this repository. Never commit credentials.

## Development notes

Update `@version` in both `Mobsteria_Bot.user.js` and `Mobsteria_Bot.meta.js` and verify both raw URLs. Preserve existing user settings. Prefer a testing branch before publishing high-risk gameplay changes. A JavaScript syntax check is not a substitute for a live game integration test.


### v2.3.77
Resource burst fixes: preserve configured thresholds (including zero stop); close burst if no affordable action remains, or yield to another full ready resource and wait for the configured threshold before returning. Release stale predicted refill waits on live readiness, not error backoff. Shared burst loop applies to both verified Legacy and normal fallback ranking. Console diagnostics on by default (filter `Mobsteria 2.3.77`); no raw authentication or request data. Syntax and mock tests only.


### v2.3.78
Fix base-capacity vs effective-capacity mismatch revealed by 15 Dec diagnostics. Use `max + max_modifiers` from every fresh character snapshot for all resource calculations and use `regen_rate + regen_modifiers` when no explicit effective regeneration field exists. Preserve configured thresholds, floors and OC reserves. Console reports base cap, modifier, effective cap and regeneration. Syntax and simulated capacity tests passed; live gameplay untested.
