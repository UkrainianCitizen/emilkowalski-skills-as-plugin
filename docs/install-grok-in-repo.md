# Install emilkowalski-skills (Grok) in a project

Use this file as the full brief when an agent should wire the fork's Grok plugin into a repository.

Plugin source: `UkrainianCitizen/emilkowalski-skills-as-plugin` (Emil Kowalski's skills plus fork extensions). Marketplace name and plugin name are both `emilkowalski-skills`.

## Per machine (once)

Skip any step whose outcome is already true.

1. Add the marketplace.

```bash
grok plugin marketplace add UkrainianCitizen/emilkowalski-skills-as-plugin
```

2. Install and trust the plugin.

```bash
grok plugin install emilkowalski-skills --trust
```

Alternate one-shot install from the repo without a prior marketplace add:

```bash
grok plugin install UkrainianCitizen/emilkowalski-skills-as-plugin --trust
```

3. Trust this project's folder when Grok asks (project hooks and project plugin config). Run `/hooks-trust` in a session rooted in the repo, or start Grok with `--trust` in that folder once.

## In the repository (commit)

Merge into existing files when they already exist. Do not replace unrelated keys.

1. Pin the plugin on for this repo in `.grok/config.toml` at the repository root (create the file if missing).

```toml
[plugins]
enabled = ["emilkowalski-skills"]
```

2. Declare the marketplace for teammates who open the repo in Grok. In `.claude/settings.json` at the repository root, under `extraKnownMarketplaces`, add:

```json
"emilkowalski-skills": {
  "source": { "source": "github", "repo": "UkrainianCitizen/emilkowalski-skills-as-plugin" }
}
```

If the repo has no `.claude/settings.json`, create one whose only top-level key is `extraKnownMarketplaces` wrapping that entry.

## Verify

Run from the repository root after install and config are in place:

```bash
grok plugin list
grok inspect 2>&1 | rg 'emilkowalski-skills'
```

Done when `grok plugin list` shows `emilkowalski-skills` enabled, and `grok inspect` lists plugin skills such as `emilkowalski-skills:animate`, `emilkowalski-skills:apple-design`, and `emilkowalski-skills:break-ui`.

Invoke a skill with the plugin prefix when names collide, for example `/emilkowalski-skills:animate` or `/emilkowalski-skills:review-animations`.

## Update

```bash
grok plugin marketplace update emilkowalski-skills
grok plugin update emilkowalski-skills
```

Use the fork at 1.0.19 or later for session-start `review-animations` and `pick-ui-library`. Use 1.0.18 or later for `choreograph`, `gestures`, and `remove-animations`. This marketplace ships 1.0.21 with explicit `.grok-plugin` metadata.

## Fork-only behavior

`improve-animations` writes plans under `.session-artifacts/animation-plans/`, not `plans/` in the repo. Add `.session-artifacts/` to `.gitignore` if the project does not already ignore it.