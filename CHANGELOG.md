# Changelog

All notable changes to the Observer skills and plugin. Versions follow
semantic versioning. The version here matches `.claude-plugin/plugin.json`,
`plugin.json` and `gemini-extension.json`.

## [2.4.1] - 2027-01-02

The limits your assistant tells you about are the ones you have. Nothing to
change when you update.

- Personal has 2,000 requests a day and 60 a minute, four times as many as Free.
- Free and Personal have one API key. The skills used to say that a key needs Starter.

## [2.4.0] - 2027-01-02

Your assistant can now take a new user from nothing to a watched website, a
status page that looks like it, and an email when something breaks. If you
installed the plugin, update it; there is nothing else to change.

### New things to ask for

- "Email me when something breaks." `observer-setup` switches on email alerts for you or another member of your organization, and sends a test. Slack, PagerDuty and the other kinds are still added in the console, because they need a secret.
- "Make the status page look like our website." `observer-status-page` takes the colours, type and icon from your website. A first page made by `observer-setup` has them from the start.
- "Watch our website." `observer-setup` also watches the website's certificate and its domain name, so you know before they run out.
- "I am new to Observer. What should I watch first?" It asks one question at a time and gives examples.

### Corrected

- A domain name check needs no agent any more: Observer asks the registry itself.
- Certificate checks start at 10 days instead of 30. Certificates that renew by themselves do so with 15 to 30 days left, so 30 read as degraded before every renewal.
- The ids for a third-party check come from `listThirdPartyComponents`, not from a detour through the console.
- The tool list matches the server again (64 tools).

## [2.3.1] - 2026-12-30

If you installed the skills with `npx skills add`, run it again: it left out
`observer`, the main skill, which checks the connection, sets the safety rules
and picks the right skill for a job. A colon in its description made the
installer skip it.

## [2.3.0] - 2026-12-30

Your assistant now knows what Observer released at the end of December. If you
installed the plugin, update it; there is nothing else to change.

### New things to ask for

- "Warn us before our domain name runs out." `observer-checks` knows the `domain_expiry` check, which counts the days until a registration ends. It needs Observer Agent 1.11.0 or newer. The skill also says which country endings don't publish the date, and `observer-no-data` explains the four new reason codes.
- "We patch every first Sunday of the month." `observer-maintenance` makes a window repeat every week, two weeks or month, leaves out a single one, and ends the series. It asks which you mean when you cancel one that repeats.
- "Tell our customers the old API ends in March." `observer-status-page` posts news on a page: something visitors should know that is neither an incident nor planned work. It shows you the text first and only emails subscribers if you say so.
- "Use the Panel layout." The new layout and its dark and light presets are in `observer-status-page`, with the full list of presets and the settings for the announcement, support link, intro and clock.

### Corrected

- Signing in with OAuth now asks for every permission the tools use, except the audit log, and you switch off what the assistant should leave alone. The README and six skills still said that incidents and maintenance needed an extra step. The key from the device flow is as narrow as before.
- A running maintenance window can be made longer in the console. The skill said it could not be changed at all.
- An example asked for a "midnight" theme, which never existed.
- The tool list matches the server again (57 tools).

## [2.2.0] - 2026-12-03

- `observer-checks` covers third-party checks (`source_type: third_party`), which follow the status a provider reports on its own status page. They are experimental and the skill says so. A new generated reference, `references/third_party.md`, lists the fields.
- Connecting over OAuth works on every plan and never starts a trial. On Free and Personal an organization's OAuth clients can make up to 500 requests a day. API keys need Starter or above; approving the device flow or the key page on Free starts the one 14-day Starter trial. The README and `observer-connect` said the MCP server needed Starter and that the first OAuth approval started the trial.
- The Personal plan is in the agent quotas and the push interval floor (10 minutes on Free, Personal and Starter). SLA statements are on Pro and up, not Business. Hiding Observer branding needs Starter or above.
- The `agent.offline` alert follows each agent's own delay (3, 10 or 30 minutes, or no alert), set in the console or with `offline_alert_after_minutes` on `createAgent` (API 1.8.0), and admins get an email when no alert destination would receive it.
- Removing a hosted check: `deleteMetric` with its id, and `cascade: true` only once the user agrees, as it also deletes SLOs on the check. `observer-config-as-code` lists the 409 `demo_readonly` answer.
- Status page layouts: `minimal` (Pulse), `blueprint` and `signal`. `aurora` is a retired name for `minimal` and is no longer listed.

## [2.1.2] - 2026-11-14

- The reference files no longer carry configuration that reads an API key from an environment variable. `observer-connect` still says to keep a key in an environment variable and never in a file, and links the page with each client's exact form; OAuth stays the default. The CI example for change events uses a placeholder and says to reference a CI secret.
- The Claude plugin manifest names its icon by URL (`icon`), because the directory page cannot display an icon given as a path inside the plugin.

## [2.1.1] - 2026-11-14

- The development scripts (validator, generators, eval builder) moved to the `tools` branch, and the unused SVG headline is gone. This branch now holds only Markdown, JSON, YAML and images, which is what the plugin directory accepts. No skill changed.
- `scripts/tools.json` is now `evals/tools.json`.

## [2.1.0] - 2026-11-14

- `observer-setup` starts a public website or API with a hosted check (`createHostedCheck`): Observer checks the URL from its own locations and puts it on a public status page, with no agent. Hosted checks are experimental and the skill says so. An agent is still installed for anything private, and when the user asks for one.
- `observer-connect` names that first step after connecting.
- `observer-checks` explains hosted checks: public HTTP(S) URLs only, interval and locations are changed in the console, and `applyConfig` leaves them unchanged.
- The tool list synced with the server (53 tools).

## [2.0.1] - 2026-10-21

- The CLI install steps download a pinned release and check its SHA256SUMS instead of piping a script to the shell.
- The Claude plugin manifest no longer names an icon file; the directory listing sets the icon.

## [2.0.0] - 2026-10-21

The repository is now a plugin for Claude Code, an Agent Plugins 1.0 package
and a Gemini CLI extension, and the single `observer` skill is split into
task skills. Version 2.0.0 because skill boundaries and names changed: anyone
who copied `skills/observer` by hand should install the plugin or copy the
new folders.

### Where the old `observer` skill went

| Old section | Now in |
|---|---|
| Connecting (OAuth, device flow) | `observer-connect` |
| Setting Observer up | `observer-setup` |
| Agent creation, keys, claim links, restricted networks | `observer-agent` (setup keeps the short path) |
| Test each source, thresholds, units | `observer-checks`, with one generated reference per probe type |
| Check the metrics, reason codes | `observer-no-data` |
| Configuration as code, CLI, deletes, prune | `observer-config-as-code` |
| SLO reading, unknown policy | `observer-slos` |
| Page settings and access | `observer-status-page` |
| Ground rules, reading state, docs pointers | `observer` (now a short router) |
| Maintenance (from `observer-incidents`) | `observer-maintenance` |

### Added

- Skills: `observer-sla-report` (SLA Ledger statements and verification),
  `observer-heartbeats` (heartbeat checks, ping URL rotation, manual status),
  `observer-maintenance`, and the others listed above. Every MCP tool is now
  covered by at least one skill, including `createChangeEvent`,
  `deleteAgent`, `deleteIncident`, `getMetricHeartbeat`,
  `rotateMetricHeartbeatUrl`, `setManualMetricStatus`, `listSlaStatements`
  and `getSlaStatement`.
- Read-only MCP endpoint `https://mcp.use.observer/mcp/readonly` documented.
- Packaging: `.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json`
  (marketplace `useobserver`), `.mcp.json`, Agent Plugins `plugin.json` and
  `mcp.json`, `gemini-extension.json` with `GEMINI.md`.
- `scripts/validate.mjs` and a CI workflow: frontmatter, size, links,
  manifests, versions, dashes, secrets, MCP tool coverage, eval specs.
- `scripts/sync-tools.ts`, `scripts/gen-probe-refs.ts` and
  `scripts/build-evals.mjs` with eval specs under `evals/specs/`.

### Changed

- `observer-incidents`: triage first, `createIncident` uses `publish`, every
  publish, message and resolve needs approval, customer targeting moved to a
  reference, maintenance moved out.
- Console paths now read Developers > API keys.
- Every skill: `license: ISC`, sibling routing in the description, numbered
  steps with a verify step, and an untrusted-content rule.

## [1.0.0]

The `observer` and `observer-incidents` skills, installed by copying folders.
