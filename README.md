# Live Sport Guide — data

Public hosting for the Live Sport Guide app's remote config.

## `rules.json`

The app's broadcast-availability dataset: channels, teams, providers, markets,
and carriage rules. The app ships with a bundled copy and, on each guide load,
fetches this file and adopts it **only if its `version` is higher** than the
version currently in use (bundled or last-cached). A failed fetch or an
older/equal version is ignored, so this file can never break a running app.

This is what lets a broadcast change — a team moving networks, an RSN rebrand, a
new exclusivity deal — ship **without an App Store update**.

### Publishing an update

1. In the app repo, edit `SampleRules.swift` and **bump `version`** (e.g. 1 → 2).
2. Regenerate: `REGEN_RULES=1 swift test --filter RulesJSONGeneratorTests`.
3. Copy the regenerated `rules.json` here, commit, and push.

The new file goes live over the GitHub Pages CDN within minutes; apps pick it up
on their next load. **If you don't bump `version`, the app won't adopt the file.**

Served at: `https://5mbntjsmpg-create.github.io/yoursportsguide-data/rules.json`
