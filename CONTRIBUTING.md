# Contributing

Bug reports, ledger samples that trip the plugin up, and pull requests are
welcome. Please open an [issue](https://github.com/thomaszdxsn/obsidian-beancount/issues)
before starting on a large change so the approach can be agreed first.

## Reporting a bug

Include:

- Obsidian version, operating system, and plugin version (Settings →
  Community plugins).
- The smallest ledger snippet that reproduces the problem — a `.bean` file
  or a ```` ```beancount ```` fence. Replace real amounts and names.
- For validation problems: the output of `bean-check <your ledger>` run in a
  terminal, and the **Bean-check executable** / **Entry ledger** settings.

## Repository layout

| Path | What it is |
| --- | --- |
| `apps/obsidian-plugin` | The plugin (`main.ts` is the entry point), its tests and benchmarks. |
| `packages/beancount-parser` | Beancount lexer/parser: a hand-written fast path plus the ANTLR parser generated from `src/grammar/Beancount.g4`. |
| `manifest.json`, `versions.json` | Plugin manifest and the Obsidian version map, at the root where Obsidian expects them. |

## Setup

pnpm + Turborepo, Node `>=22.12.0`.

```sh
pnpm install
pnpm dev     # watch build → apps/obsidian-plugin/main.js
```

To try a build in a vault, set `ESBUILD_OUTFILE` to
`<Vault>/.obsidian/plugins/beancount/main.js` and copy the root
`manifest.json` and `apps/obsidian-plugin/styles.css` next to it. Use a test
vault, not the one holding your real ledgers.

## Before opening a pull request

```sh
pnpm lint    # eslint-plugin-obsidianmd, the rule set Obsidian's community review uses
pnpm build   # type-check + production bundle
pnpm test    # vitest, with a 90% coverage floor for the plugin
```

All three must pass; the release workflow runs the same commands.

- Add or update a test for any behaviour change. Tests live in
  `apps/obsidian-plugin/tests` and `packages/beancount-parser/test`.
- Update the [README](./README.md) when a command, setting, or visible
  behaviour changes, and add an entry under a new version heading in
  [CHANGELOG.md](./CHANGELOG.md).
- Avoid `eslint-disable` comments. If one is unavoidable, give it a reason:
  `// eslint-disable-next-line <rule> -- why`.
- Performance-sensitive changes (parser, formatter, completion, anything run
  per keystroke): run `pnpm --filter beancount-obsidian bench`. It times
  whole-document work (`bench/bench.ts`) and the editor path
  (`bench/editor.ts`) on a generated 16.6k-line ledger and hashes each
  workload's output against `bench/expected.json` /
  `bench/editor-expected.json`; `BENCH_UPDATE=1` rewrites those after an
  intended behaviour change.

### Grammar changes

Edit `packages/beancount-parser/src/grammar/Beancount.g4`, then regenerate:

```sh
pnpm --filter @repo/beancount-parser generate
```

This runs `antlr-ng` and `scripts/tidy-generated.mjs`; commit the regenerated
`src/parser/*.ts` unchanged. Mirror the change in the hand-written
`src/fast-lexer.ts` / `src/fast-parser.ts` — the differential tests compare
both paths.

## Releases

Maintainers only. Release assets are built by CI so the published `main.js`
matches the source and carries a GitHub build-provenance attestation; never
upload a locally built file.

`.github/workflows/release.yml` runs on every tag push (`tags: "*"`). It then
requires `$GITHUB_REF_NAME` to equal `manifest.json`'s `version` exactly
(plain `x.y.z`, no `v` prefix). A `v0.2.3` tag still starts the workflow and
fails that check. The draft step is `gh release create "$GITHUB_REF_NAME"
--title "$GITHUB_REF_NAME" --draft` plus `main.js`, `manifest.json`, and
`styles.css` — no `--notes` / `--generate-notes`, so the draft body is empty.
Publishing that draft as-is ships no release notes.

Do not run a bare `npm version <x.y.z>`. npm's default `tag-version-prefix` is
`v`, so it would create `v<x.y.z>` (and a version commit) unless tagging is
disabled.

1. On a branch from current `main`, from `apps/obsidian-plugin`:

   ```sh
   npm version <x.y.z> --no-git-tag-version
   ```

   This writes `package.json` and runs the `version` script
   (`node version-bump.mjs && git add ../../manifest.json ../../versions.json`).
   `version-bump.mjs` copies `npm_package_version` into the root
   `manifest.json` and records `minAppVersion` in `versions.json`.
   `--no-git-tag-version` skips npm's commit and tag. `package.json` is
   updated on disk but not staged by that script.
2. Point the matching heading in [CHANGELOG.md](./CHANGELOG.md) at
   `## <x.y.z>`. Stage `apps/obsidian-plugin/package.json`, root
   `manifest.json`, `versions.json`, and `CHANGELOG.md`, commit, open a
   PR, and merge to `main`. Do not tag yet.
3. After the merge, on that merge commit on `main` (not the PR branch tip):

   ```sh
   git checkout main && git pull
   git tag <x.y.z> <merge-commit-sha>
   git push origin <x.y.z>
   ```

   The tag name must be the plain version (`0.2.3`, not `v0.2.3`).
4. Wait for the Release workflow. It installs with `--frozen-lockfile`,
   checks the tag against `manifest.json`, then `pnpm lint`, `pnpm build`,
   `pnpm test`, attests the three assets, and opens a **draft** GitHub
   release titled `<x.y.z>`.
5. Open the draft. Confirm `main.js`, `manifest.json`, and `styles.css`
   are attached. Paste the `## <x.y.z>` section from `CHANGELOG.md` into
   the draft body. Then Publish. Do not Publish with an empty body.

## License

Contributions are released under the [MIT License](./LICENSE).
