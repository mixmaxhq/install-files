# install-files — repo card

> A map, not a manual. Keep it ~1 screen; point to detail, don't inline it.

## What it is
An npm CLI tool that lets packages share files (e.g. config, `.ebextensions`) with other Node projects via npm install scripts. When a dependent package runs `npm install`, `install-files <sourceDir>` recursively merges the source directory into the host package's root, supporting Handlebars templating via variables in the consumer's `package.json`.

## serves
role: npm-distributed file-sharing utility — invoked as an `install` / `postinstall` script inside file-distributing packages (e.g. shared config packages)
referenced-by: [any @mixmaxhq/* package that distributes shared config/infra files via npm install scripts]

## Code map
- CLI entry point -> `bin/install-files.js`
- Core copy logic  -> `src/index.js` (resolves host package dir, applies Handlebars transform, calls `ncp`)
- Host dir resolution -> `src/hostPackageDir.js`
- npm/yarn version detection -> `src/npm-version.js`
- Tests -> `spec/`

## Conventions
- CommonJS (`require`/`module.exports`) throughout — no ESM.
- Test runner is **Jasmine** (`jasmine`), not Jest.
- Skips installation automatically when `CI=true`; consumers should set this in CI so committed files are used instead.
- Files are Handlebars templates by default; pass `--raw` to skip template processing.
- Only runs during `install` or `postinstall` lifecycle events; errors otherwise.

## Gotchas
- Does NOT prune files removed from `source/` — consumers accumulate stale files unless manually cleaned.
- Template variables come from the *destination* `package.json` under the `"install-files"` key, not the source package.
- Consumers should install the file-distributing package as a **devDependency** so it doesn't re-run in production (`NODE_ENV=production` suppresses postinstall scripts).

## Run / test
- Install deps: `npm install`
- Run tests: `npm test` (Jasmine)
- Publish: `npm publish` (manual, no CI publish pipeline)

## Load the matching domain card
This repo is cross-cutting tooling — it owns no product domain, so there is no domain card to load. When working here, load the card of the consuming service/domain if the change is driven by its needs.
