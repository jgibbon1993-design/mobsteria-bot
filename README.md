# Mobsteria Bot — MOB COMMAND

**Latest published build: v2.3.56 (6 December 2026).** Experimental: JavaScript syntax checked, but new HAR-derived gameplay flows have not yet been tested on a live account. Observe the first run before leaving it unattended.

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

## Notable changes

- **v2.3.50:** Fixed job reward parsing from the 6 Dec 2026 HAR (min/max cash, bullets and XP), joinable multiplayer lobbies, Arsenal strategy selection, and earlier Empire collection.
- **v2.3.51:** Configurable working-capital reserve, two-pack bullet purchase optimisation and alternative-factory price alerts.
- **v2.3.52:** Selective and value-conscious local garage repairs, guarded car sell-versus-crush decisions, no blind repeats after uncertain responses.
- **v2.3.53:** Optional Pirates / Piracy earning module (captured game endpoints) and owned-Laundrette Dirty Money conversion.
- **v2.3.54:** Arsenal goal automatically shifts remaining XP-style activities from cash emphasis to rank when enough working capital and bullet-buying budget are available.
- **v2.3.49:** Gemini remains primary image classification; optional OpenAI Vision whole-grid backup with locally stored API key. API billing is separate from ChatGPT. Ambiguous results remain manual.

## Known limits / cautious behavior

Automating gameplay does not guarantee winning, valid CAPTCHA answers, maximum yield, or permission under the site's rules. The new garage sell/crush and piracy flows are irreversible or consume resources and need live verification. The bot does not gamble to generate cash, purchase a $10m factory, or automatically start PvP kills. Achievement-point redemptions, scratch cards and live-event prizes are promising potential bullet sources, but their claim/spend payloads were not verified from the supplied HAR; they are not silently automated.

The HAR contains session information and must **not** be committed or shared publicly. API keys live in local Tampermonkey storage, not this repository. Never commit credentials.

## Development notes

Update `@version` in both `Mobsteria_Bot.user.js` and `Mobsteria_Bot.meta.js` and verify both raw URLs. Preserve existing user settings. Prefer a testing branch before publishing high-risk gameplay changes. A JavaScript syntax check is not a substitute for a live game integration test.
