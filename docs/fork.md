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
bound. The monthly reset comes from Alibaba, with no cycle duration or start
inferred.

## Baseline and remotes

- Upstream: `https://github.com/kunchenguid/quota-axi.git` (fetch only).
- Baseline commit: `9fe50cc` (`fix(agy): preserve active quota signals past epoch reset sentinels`).
- Feature branch: `fix/alibaba-monthly-token-plan`.
- Fork remote: `git@github.com:oureyes/quota-axi.git` (`origin`).
- Release tag: `quota-axi-alibaba-monthly-0.1.70`.

Fetch upstream changes for review only. Rebase or merge them only after the
provider adapter, semantics, CLI output, and full quality gates have been
validated again.

## Validation on macOS

Validated on December 2, 2026, against the `bl` 2.5.0 CLI. A live read of
`bl usage token-plan --output json` returned a numeric monthly percentage and
a valid monthly reset; the response had no weekly window or model limits. The
check printed only field-presence results, not the account's quota values.

The locked dependency install, TypeScript build, ESLint, Prettier check,
generated-skill check, and full Vitest suite passed. Vitest reported 2,454
passed and one skipped. The direct installed binaries were used for the
quality checks because `pnpm run` remained blocked during startup in this
environment; `pnpm install --frozen-lockfile` itself completed successfully.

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
git checkout quota-axi-alibaba-monthly-0.1.70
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
