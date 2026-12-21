# SailingBee legal pages

The legal pages live on the website now, in `web/` of `esunlabs/sailingbee`:

- `https://sailingbee.us/privacy`: the Privacy Policy, `web/privacy.html`
- `https://sailingbee.us/terms`: the Terms of Service, `web/terms.html`
- `https://sailingbee.us/guidelines`: the Community Guidelines, `web/guidelines.html`
- `https://sailingbee.us/liability`: liability and rental boats, `web/liability.html`

Change the text there. Step 3 of `docs/agents/build-issue.md` in that repo has the rules for the Privacy Policy.

This repo keeps two things:

- The forwarding pages that GitHub Pages serves at `https://esunlabs.github.io/sailingbee-legal/`, because installed iOS builds, App Store Connect, and old links still open them. GitHub Pages cannot send a 301, so each page forwards the reader with a meta refresh, has a canonical link to its new address, and shows one line with a link for a browser that does not follow the refresh.
- The history of the old text in `git log`. Do not rewrite history.

## Rules

- Commits and PR titles follow Conventional Commits.
- Each page is one self-contained HTML file with inline CSS. Add no scripts, trackers, or external assets.
