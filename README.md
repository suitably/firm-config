# firm-config

Owner-editable settings of the Agent Canvas "software firm" (automations on the Docker host at the parents' site; the work itself runs in Claude Code cloud sessions). The firm reads
`firm-config.json` from `main` on every run (dispatcher every 5 min, daily review 06:00) and lays it over its
local `config.json`. Edit it on GitHub (web or app) — no terminal needed. Keep this repository writable only
by the owner: the firm's bot account has write access to every `nexumia-de` repository, not to this one.

## Rules

- Only the keys below are taken. Anything else (trusted authors, sensitive paths, auto-merge bots, tokens,
  profiles, budget) stays local on the server and is ignored here (the firm logs which keys it ignored).
- Keys starting with `_` are comments. A key you delete falls back to the local value on the server.
- A broken file (invalid JSON, wrong type) is rejected as a whole: the firm keeps the last good version and
  opens a `firm-alert` issue in nexumia-de/phosh-toolkit. Unknown review domains are skipped with an alert.
- `"paused": true` pauses the firm. `enabled` stays `false` for good: it stops the old installation on CT 115 when
  the home server comes back (both would work on the same repositories). Neither can re-enable a firm that was
  paused locally.

## Keys

| Key | Meaning |
|---|---|
| `paused` | `true` pauses the firm |
| `active_site` | The installation that works (its local `site`): `parents`. All others stand still |
| `enabled` | Leave it `false` while `active_site` is set (see Rules) |
| `repos` | Whitelist of repositories (`name` or `owner/name`). Empty: every org repository except `skip_repos` |
| `skip_repos` | Repositories the firm leaves alone (only when `repos` is empty) |
| `prio_label` | An issue with this label is worked next (after open pull requests), before everything else. Create the label in the repository once (Issues → Labels) |
| `owner_first` | `true`: issues you wrote yourself come before the firm's own findings (audits) |
| `priority_labels` | Then issues with these labels, in this order, then the oldest. Order overall: open PRs → `prio_label` → your own issues → firm findings; within each group `priority_labels`, then age |
| `max_parallel` | Conversations running on the firm's own server at the same time (1–3), never two in one repository |
| `run_on` | Where the work runs: `"local"` (the firm's server), `"cloud"` (only Claude Code cloud sessions; the server just hands out the work, what the cloud cannot take waits or raises a `firm-alert`), `"both"` (server first, then cloud; what the cloud cannot take runs on the server). Needs a cloud routine stored with `firm-account cloud` |
| `cloud_repos` | Repositories that may run in the cloud. They must also be attached to the routine at claude.ai/code/routines |
| `cloud_max_parallel` | Cloud sessions at the same time (1–10), on top of `max_parallel` with `both`. They use the same Claude subscription limits; at the limit the firm waits for the reset by itself. Model and effort are those of the routine, not `task_models` |
| `cloud_per_repo` | How many of them may work in the same repository (1–5, default 1). More is faster where most of the work is in one repository, but costs more conflicts and branch updates |
| `patrol_audits_per_run` | Audits the daily review queues (1–10), each for another repository |
| `patrol_max_open` | No new audit for a repository with this many open audit issues (1–100) |
| `patrol_kinds` | Default review domains; the daily review rotates through them per repository |
| `repo_patrol_kinds` | Prepared domain list per repository (used whenever that repository is audited); `"@default"` stands for `patrol_kinds`. A repository listed here is audited even without a user interface (never phone / upstream-only repositories) |
| `patrol_repos` | Focus: when not empty, the daily review **only** audits these repositories (e.g. `["pulsus"]`), with their domains from `repo_patrol_kinds` (else `patrol_kinds`); with fewer repositories than `patrol_audits_per_run` one repository gets several audits (next domains). Empty: every repository with a user interface plus those listed in `repo_patrol_kinds`. A repository with `[]` in `repo_patrol_kinds` is never audited. Issues and PRs of all repositories are worked regardless |
| `domain_models` | Model per domain, `"model"` or `"model/effort"`: `{"testing": "sonnet", "logic": "fable/xhigh"}`; unlisted domains use `task_models.audit` |
| `labels` | Label of the issues an audit files: `{"bug": [...], "design": [...], "enhancement": [...]}`; a domain in no list gets `enhancement`. Every label used here counts towards `patrol_max_open`; only those in `priority_labels` are worked first |
| `task_models` | `"model/effort"` per kind of work: `review` (PR reviews), `implement` (issues), `audit` (daily review default), `prepare` (phone repos), `hard` (label `hard`); merged into the local values. Models: `opus`, `sonnet`, `fable`, `haiku`; efforts: `low`, `medium`, `high`, `xhigh`, `max` |

## Review domains

- Own: `design` (runs the app, screenshots, walks through the main tasks), `logic` (proven faults in thinking).
- RepoLens domains ([TheMorpheus407/RepoLens](https://github.com/TheMorpheus407/RepoLens), e.g. `ux-antipatterns`,
  `interaction-design`, `information-architecture`, `adaptive-ux`, `effort-signal`, `fluency`, `hedonic`,
  `error-handling`, `performance`, `testing`, `concurrency`, `i18n`, `security`, `database`, `frontend`,
  `design-system`). The RepoLens copy on the server is only updated by hand: `firm-repolens --dry-run` shows what is new,
  `firm-repolens` takes it, `firm-repolens --list` lists every domain.
