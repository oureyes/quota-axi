# Fork maintenance

This fork adds support for Alibaba monthly Token Plan windows. The change is
kept in `src/providers/alibaba.ts` and `src/interpretation.ts`, with regression
coverage and provider documentation. It does not change the `ProviderQuota`
schema or the CLI contract.

Alibaba's [current Token Plan quota rules](https://www.alibabacloud.com/help/en/model-studio/token-plan-usage-quota)
state that the weekly quota was removed on September 22, 2026. A monthly
window therefore determines the active account bound when the CLI also emits
the old weekly field; that weekly window remains visible in raw output for
compatibility. A weekly-only legacy payload still determines the account
bound. The monthly reset comes from Alibaba. Its cycle start is derived by
stepping back one calendar month, clamping to the last day of shorter months;
the shared pace engine derives the duration and metrics from those timestamps.
No fixed 30-day duration is assumed, and a missing reset still leaves the
cycle unknown.

## Monthly cycle and Firstmate integration

The provider reads quota only from `bl usage token-plan --output json`. The
monthly reset is normalized once, and `calendarMonthsBefore(reset, 1)` derives
the subscription-cycle start. Pace, burn multiple, runway, and `spendPriority`
remain calculations owned by quota-axi's shared interpretation engine.

The existing Firstmate dispatch resolver makes one `quota-axi --json` call and
matches configured candidates against `quotaSemantics.effectiveAvailability`.
An `all_models` Alibaba scope applies to the account's Alibaba candidates, so
the resolver does not need `quota-axi models` and does not use its model
catalog. Workstream B was therefore not implemented: adding catalog entries
would not change the current integration contract. The read-only reference
configuration uses `qwen3.8-flash`, `qwen3.8-max`, and
`deepseek-v4-flash-0731` under the `qwen-token-plan-individual` runtime; the
Alibaba [Personal Edition supported-models page](https://www.alibabacloud.com/help/en/model-studio/token-plan-personal-overview)
lists those model IDs. The runtime namespace is configuration metadata, not an
Alibaba model ID.

No live model spawn was run during this change. A spawn makes an external model
call and consumes subscription Credits; Alibaba documents Token Plan for
interactive tool use and excludes automation scripts and non-interactive
batch calls. Validate a real spawn manually through the configured runtime.

## Baseline and remotes

- Upstream: `https://github.com/kunchenguid/quota-axi.git` (fetch only).
- Baseline commit: `9fe50cc` (`fix(agy): preserve active quota signals past epoch reset sentinels`).
- Original feature branch: `fix/alibaba-monthly-token-plan` (merged into `main`).
- Active integration branch: `main`.
- Fork remote: `git@github.com:oureyes/quota-axi.git` (`origin`).
- Release tag: `quota-axi-alibaba-monthly-0.1.70`.

Fetch upstream changes for review only. Rebase or merge them only after the
provider adapter, semantics, CLI output, and full quality gates have been
validated again.

## Validation on macOS

Validated on December 2, 2026, against the `bl` 2.5.0 CLI. A live read of
`bl usage token-plan --output json` returned a numeric monthly percentage and
a valid monthly reset; the response had no weekly window or model limits. A live
`quota-axi --provider alibaba --full --json` read then reported a fresh monthly
window, a derived cycle, a known `all_models` scope, and numeric `spendPriority`.
`quota-axi auth` reported the Alibaba source available. The checks printed only
field presence and statuses, not quota values or timestamps.

The TypeScript build, ESLint, Prettier check, generated-skill check, and full
Vitest suite passed for the addendum. Vitest reported 2,458 passed and one
skipped. The direct installed binaries were used for the quality checks because
`pnpm run` remained blocked during startup in this environment. The frozen-lock
dependency install had completed for the previous revision; dependencies did
not change in this addendum.

## Local macOS installation

The existing installation on the reference Mac was `quota-axi@0.1.65`,
installed globally by npm. Its command resolves through
`~/.local/bin/quota-axi` to `~/.local/lib/node_modules/quota-axi`.

Before switching to the fork, save the installed package, including its
dependencies:

```sh
mkdir -p "$HOME/.local/share/quota-axi/rollback/0.1.65"
cp -a "$HOME/.local/lib/node_modules/quota-axi/." \
  "$HOME/.local/share/quota-axi/rollback/0.1.65/"
```

Build the selected fork revision and link its CLI into npm's global command
directory:

```sh
cd "$HOME/Projects/quota-axi"
git checkout main
pnpm install --frozen-lockfile
pnpm run build
npm link
quota-axi --version
```

The repository checkout must remain in place because the global command links
to it. To update, check out a newer reviewed fork tag, install the locked
dependencies, rebuild, and run `npm link` again. Do not run `npm update -g
quota-axi` or install the unqualified npm package: those commands can switch
the command back to the registry package.

## Rollback

Restore the saved package directory and the existing command link:

```sh
npm unlink --global quota-axi
mkdir -p "$HOME/.local/lib/node_modules/quota-axi"
cp -a "$HOME/.local/share/quota-axi/rollback/0.1.65/." \
  "$HOME/.local/lib/node_modules/quota-axi/"
ln -sfn ../lib/node_modules/quota-axi/dist/bin/quota-axi.js \
  "$HOME/.local/bin/quota-axi"
quota-axi --version
```

The expected restored version is `0.1.65`. The fork's package version remains
`0.1.70`; the release tag identifies the custom build without changing the
upstream schema or package version.
