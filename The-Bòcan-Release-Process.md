## Status

`main` is a protected trunk that nobody commits to directly, not even me. Every piece of work lives on a short-lived branch and lands by pull request, and a release is a button I press on purpose, never a side effect of merging. The old release-please bot is gone; a script I can test (`Scripts/release.sh`) does the versioning and changelog surgery inside a manually started workflow (ADR-033).

## The development loop

```
git switch main && git pull --ff-only
git switch -c feat/some-slug        # type prefix matches the Conventional Commit type

# repeat until ready:
#   make one logical change
make format && make lint && make build && make test-coverage
git commit                          # feat(module): ..., fix(module): ...

git push                            # branch push runs only the light CI
gh pr create                        # the full suite runs on the PR
```

Every `feat`, `fix` or `perf` PR must also add its release note under `## [Unreleased]` in `CHANGELOG.md`, in the same PR: one or two plain sentences written for the person reading the update prompt. No class names, no PR numbers, no "refactored". A PR check refuses the PR without one; the `skip-changelog` label is the escape hatch for changes with nothing user-visible. This means the release notes are already written, reviewed and merged long before any release exists.

```mermaid
flowchart LR
    A["feat/slug branch<br/>commits as slices go green"] -->|git push| B["branch.yml<br/>light CI: lint, format,<br/>build, secret scan"]
    A -->|gh pr create| C["pr.yml + pr-metadata.yml<br/>full suite: build and test,<br/>coverage, script tests,<br/>conventional title,<br/>release note present"]
    C -->|squash merge| D[main]
    D --> E["website.yml<br/>redeploys bocan.app"]
```

Before a release, optionally run the big guns locally: `make tests` (the full matrix) and `make test-e2e-smoke` (a curated ten minutes) or `make test-e2e` (half an hour, do not touch the machine).

## Cutting a release

A release is a decision. When the Unreleased section reads like something worth shipping:

```
make release-preview     # shows the version the squash commits imply and the
                         # exact changelog section that will be written; changes nothing
```

Then **Actions > Release > Run workflow**, with no input. Everything else is automatic. The version rule (tested by `make test-scripts`): `!` or `BREAKING CHANGE` gives major, `feat` gives minor, `fix` or `perf` gives patch. Only `chore`/`docs`/`ci` since the last tag, or an empty Unreleased section, stops the workflow: there is nothing to release, or the release would have no notes, and both are bugs.

```mermaid
flowchart TD
    M(["Maintainer:<br/>Actions > Release > Run workflow"]) --> P

    subgraph RY["release.yml"]
        P["prepare (Linux, ~3 min)<br/>release.sh apply:<br/>version from squash commits,<br/>Unreleased becomes X.Y.Z + generated<br/>developer bullets, Info.plist stamped"]
        P --> PR["opens chore(release): X.Y.Z PR<br/>waits for the protected-branch checks,<br/>squash-merges it"]
        PR --> T["tags the merge commit vX.Y.Z"]
        T --> B["build (macOS, ~30 min)<br/>xcodebuild, embed Homebrew dylibs,<br/>Developer ID sign, notarize, DMG"]
        B --> R["publishes the GitHub release:<br/>prose notes only, plus Bocan.dmg,<br/>Bocan.dmg.sha256, signed appcast-entry.xml"]
    end

    R -->|"repository_dispatch: new-release"| H["homebrew-bocan: update-cask.yml<br/>commits the version + sha bump<br/>straight to the tap's main"]
    R --> W["website.yml<br/>build-appcast.sh assembles the Sparkle<br/>feed from every release's appcast-entry.xml<br/>on top of the frozen history, redeploys"]
    W --> S["Sparkle updaters see the new version"]
    H --> BR["brew install --cask bocan gets it"]
```

Notes on the moving parts:

- **Nothing in CI ever commits to `main`.** The release PR goes through the same protected-branch checks as any other PR; the appcast is assembled from release assets by the Website workflow, not committed back.
- The `prepare` job needs the `RELEASE_TOKEN` secret (a fine-grained PAT, Contents + Pull requests read/write) because a PR opened with the default `GITHUB_TOKEN` gets no checks, and branch protection requires them.
- The release body and the Sparkle update prompt carry the maintainer's prose only (`Scripts/release-notes.sh`); the generated developer bullets stay in `CHANGELOG.md`.
- The tap bump commits directly to the tap's `main`. It used to open a PR that sat unmerged for months while the workflow reported success; that flow is gone.
- To rebuild an existing version without retagging (a failed notarization, say), run the workflow again with the tag as input; `prepare` is skipped entirely.

## Afterwards

```
git switch main && git pull --ff-only    # picks up the chore(release) squash

gh release view vX.Y.Z                   # notes present, three assets attached
brew info --cask bocan                   # tap shows the new version
curl -s https://bocan.app/appcast.xml | grep X.Y.Z   # Sparkle feed updated
```

The red ✘ next to the cask name in `brew info` just means brew did not install your copy; it is not an error.

## What changed from the old process

For the archaeologists: the previous flow committed to `main` directly, pushed to fan-out mirrors, let the release-please bot maintain a perpetual release PR, added prose via `make release-note` onto the bot's branch, and treated merging that PR as the release moment, with an appcast commit pushed back to `main` afterwards. Every one of those pieces is gone: branches and PRs replaced trunk commits, prose moved into each feature PR's own diff, `Scripts/release.sh` inside a hand-started workflow replaced the bot, and the appcast became a build artifact instead of a commit. The mirrors (Tangled + Codeberg) are now a manual `git push backups` rather than part of the loop.
