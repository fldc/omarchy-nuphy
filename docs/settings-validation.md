# Keyboard settings integration validation

Implemented in the Settings tab:

- Auto Sleep, with timers preserved when disabled.
- Level 1 Sleep (lights off, 1–127 minutes) and Level 2 Sleep (lights and
  communication off, 5–127 minutes). Level 2 follows Level 1.
- Automatic Accessory Switch read on verified swappable models (Air75 V3), with
  opt-in read and Knob / Button selection for other compatible boards.
- Shared pending edits, explicit Apply / Discard / Refresh, device-generation
  checks, edited-field conflict checks and verified readback after writes.

Reset Keyboard is excluded. NuPhy IO's Keyboard Layout label selector is not a
firmware setting and is not presented as one. HE configuration is unsupported.

## CLI contract

The minimum supported settings backend is [nuphyctl v0.7.0](https://github.com/fldc/nuphyctl/releases/tag/v0.7.0),
source commit `64f0dd5267dd3a3da1bae486753609a23d39f832`. The mechanical-protocol
`settings get/set --json` contract is now released. Its
[`src/settings_cmd.rs`](https://github.com/fldc/nuphyctl/blob/64f0dd5267dd3a3da1bae486753609a23d39f832/src/settings_cmd.rs),
[`src/cli.rs`](https://github.com/fldc/nuphyctl/blob/64f0dd5267dd3a3da1bae486753609a23d39f832/src/cli.rs)
and [`docs/usage.md`](https://github.com/fldc/nuphyctl/blob/64f0dd5267dd3a3da1bae486753609a23d39f832/docs/usage.md)
provide the published interface. Set-result JSON is not assumed to imply
success: the plugin independently gets settings and checks requested values
after every write attempt, including failed/partial writes.

The CLI does not expose `--version`. Runtime checks therefore detect settings
command support, and unavailable-backend messages state the 0.7.0 minimum; there
is no numeric version pin or automatic download. Other plugin features retain
their existing backend behavior.

The documented AUR dependency is `nuphyctl-bin 0.7.0-1`, pushed as AUR commit
`49582d479de19bd3cc1f36402d2e503c9bb482e7`. RPC metadata may briefly lag that push.
The supplied release evidence at
`/home/fredrik/Work/release-evidence/nuphyctl-v0.7.0/verification-summary.json`
records independent archive/executable provenance verification for x86_64 and
aarch64, the [release workflow](https://github.com/fldc/nuphyctl/actions/runs/42907310495),
a preserved packaged x86_64 executable SHA-256 of
`2d2832c72a312699e409bfb2008d6d756fce64685c5fa98c99f9df4ec93f9197`,
and all 143 notice-tree entries preserved in the Arch package. This is supplied
backend-release evidence, not an additional verification run by this plugin.
No files in the nuphyctl repository were changed for this update.

Older backends produce a clear unavailable error. A missing CLI, unsupported HE
model, malformed response, changed device, CLI timeout, conflicting edited field,
or failed readback cannot enable a write from stale readings. Accessory get
failure leaves verified sleep readings available. All commands use the existing
bounded subprocess runner and explicit device/interface selectors.

`NUPHYCTL` is an explicit executable override inherited by the worker; the
normal default is `nuphyctl` on PATH. The override applies to all worker CLI
operations. Tests override it to their isolated fake CLI.

## Automated evidence

- Full Python/QML suite: **76 tests passed**.
- Affected UI suite rerun after strengthening stale-state handling: **7 passed**.
- `omarchy plugin validate .` and Git whitespace checks pass.
- Unit fixtures cover opt-in accessory reads, partial-field writes, unchanged
  values, conflicts, readback mismatch/failure, unsupported/missing backends,
  invalid timer values, disconnects and devices changing during reads.
- Offscreen QML drives the actual Settings tab and worker against a stateful fake
  CLI. It verifies shared drafts, sleep disabling without timer changes, timer
  bounds, discard, explicit accessory reads/Apply and disconnect invalidation.

No live keyboard settings were changed. Changed-value hardware acceptance,
including physical sleep/wake and accessory behavior, remains untested by this
integration. The handoff's prior live reads/dry-run/unchanged-set results are
context, not additional hardware tests performed here.
