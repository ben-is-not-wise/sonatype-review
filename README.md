# sonatype-review

Internal Claude Code plugin marketplace.

## Install

You need read access to this repo, and git must be able to reach GitHub without prompting (SSH key, or `gh auth login` then `gh auth setup-git`).

```
/plugin marketplace add ben-is-not-wise/sonatype-review
/plugin install sonatype@sonatype-review
```

## Plugins

| Plugin | Usage | What it does |
|---|---|---|
| `sonatype` | `/sonatype:review <PR number or URL>` | Reviews a failed Sonatype Lifecycle scan: per-package table with best version, criticality and action (bump / request waiver / do nothing), then optionally creates a branch with the selected upgrades. |

## Updating

Bump `version` in the plugin's `.claude-plugin/plugin.json`, or users won't receive the change. Users pick it up with `/plugin` → Marketplaces → update (or turn on auto-update there), then `/reload-plugins`.

Validate before pushing: `claude plugin validate .`
