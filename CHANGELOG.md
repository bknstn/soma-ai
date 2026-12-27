# Changelog

All notable changes to SOMA are recorded here, newest first. Versions follow
Semantic Versioning. See [the release guide](docs/releases.md).

## [Unreleased]

## [0.3.2] - 2026-12-27

### Fixed

- Skip the assistant timer when no follow-up sources are configured. Restart
  the gateway after setting `sources: []` to stop scheduled checks while
  keeping conversational tools and greeting-based session boundaries available.

## [0.3.1] - 2026-11-28

### Fixed

- Label the local report date, the date used to select the workout, and the Oura
  observation date. In conversation, withhold a workout selected for a different
  day and disclose when that day's Oura data cannot support an Oura-based plan.
- Distinguish complete and partial Oura syncs and surface safe diagnostics for
  provider HTTP errors and pending requests.

### Upgrade

- Use the same `TZ` for the gateway and the Oura sync service. Merge the
  bundled `soma-health` skill into existing Hermes installations and reload
  the gateway or chat.

## [0.3.0] - 2026-11-23

### Added

- Save or update timed training blocks for one or all plan days through
  `health-action set-plan-block` and the conversational health-actions skill.
  Writes use the operator gate, plan revision and idempotency key. Read the plan
  day keys with `training-plan-show` and see saved blocks after the exercises in
  training preparation.
- Replace a saved exercise in its existing slot after reading the current plan
  revision. Preparation preserves bodyweight, rest periods and day limits.
- Configure a fresh Hermes home with a provider-neutral first-run command.

### Fixed

- Retain scheduled Hermes release checks in the operator's private service journal.

### Upgrade

- Check out the pinned Health OS 0.2.0 revision. Merge the bundled health skill
  updates into existing Hermes installations and restart the gateway or chat.

## [0.2.2] - 2026-11-04

### Added

- An operator-only single-day Oura refresh command with an isolated credential
  child, native idempotency checks, exact observation read-back, safe status output
  and optional daily systemd templates. Training preparation stays read-only.

### Fixed

- Give SOMA a natural, respectful and gently friendly voice with an attentive
  partner persona: focused curiosity, care without judgment, respect for reported
  feelings alongside measurements, clear uncertainty, useful initiative and
  familiarity at the user's pace. Keep replies concise and existing safety,
  consent and notification boundaries in place.
- Keep conversational health replies focused on planned activities and practical
  constraints. Attribute wearable measurements inline; show local source lists,
  card-validation details and recovery diagnostics only when requested.
- Clarify the pinned recovery baseline policy and verify insufficient coverage
  with current measurements present, including exclusion of the current day.

### Upgrade

- Rerun managed runtime setup with the explicit `SOMA_RUNTIME_HOME` to refresh the
  response policy. Existing health skills are seeded only when missing: review
  their differences against the bundled versions and merge the presentation
  changes while preserving operator customizations. Restart chat or the gateway.

## [0.2.1] - 2026-10-28

### Fixed

- Made concise, outcome-first replies the default for conversation, voice, reports
  and failures; detailed explanations are given on request. Health reports retain
  essential constraints, units, sources and uncertainty.
- Added a managed response-style block that setup installs and refreshes in existing
  personas without replacing operator text. Shortened default progress and scheduled
  follow-up messages; existing custom progress messages remain unchanged.

### Upgrade

- Rerun managed runtime setup with the explicit `SOMA_RUNTIME_HOME`, then restart chat
  or the gateway to load the style policy and updated plugins.

## [0.2.0] - 2026-10-28

### Fixed

- Clarified reply-language selection for text and voice: follow the current user's
  language rather than English gateway labels, and refresh this policy in existing
  managed personas during runtime setup while preserving custom instructions.
- Enabled automatic speech-language detection during setup, replacing Hermes'
  inherited English hint and built-in provider language overrides without changing
  provider/model selection or credentials.

### Upgrade

- Rerun managed runtime setup with the existing explicit `SOMA_RUNTIME_HOME`, then
  restart chat or the gateway to load the updated response-language policy.
  Setup clears forced input-language hints for built-in speech providers.

## [0.1.0] - 2026-10-28

First release baseline for the existing SOMA implementation. This starts the
release history; it does not declare a stable 1.0 API.

### Added

- Manual training preparation through the pinned Health OS CLI, with bounded
  context and explicit workspace initialization.
- Isolated, pinned Hermes runtime with conversational skills, local chat,
  Telegram gateway, and self-hosting templates.
- Allowlisted profile and workout-history reads, with explicitly confirmed,
  operator-gated workout and working-weight writes.
- Validated context policy controls and opt-in continuity, progress notices,
  scheduled assistance, and heartbeat delivery controls.
- OpenAI web search through a managed Hermes plugin, using the existing API key
  and returning cited sources without sending local health context.
- Product version reporting, release checks, and a tag-driven GitHub release
  workflow.

### Limitations

- Early development: interfaces may change under the documented 0.x policy.
- Requires operator-managed dependencies, isolated state, and provider setup
  for conversational use. It is not a hosted or clinically validated product.
