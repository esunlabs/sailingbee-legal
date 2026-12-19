# SailingBee legal pages

Static HTML pages that GitHub Pages serves at `https://esunlabs.github.io/sailingbee-legal/`. The iOS app, the web app, and the website in `esunlabs/sailingbee` link to them.

- `privacy.html`: the Privacy Policy
- `terms.html`: the Terms of Service
- `guidelines.html`: the Community Guidelines
- `liability.html`: liability and rental boats

## Rules

- Each claim in `privacy.html` must match the code in `esunlabs/sailingbee`: the iOS app, the web app, `api-worker`, its migrations, and `infra`. Name only the data that the code collects and the providers that it uses. Remove a section when the code stops using that data or provider.
- When a change in `esunlabs/sailingbee` collects new data, adds a provider, or changes deletion, update `privacy.html` in the same release. Also check `ios/SailingBee/PrivacyInfo.xcprivacy` in that repo.
- Change the dates at the top of a page when you change its text.
- Commits and PR titles follow Conventional Commits.
- Each page is one self-contained HTML file with inline CSS. Add no scripts, trackers, or external assets.
