Ok.  Anyone who pays any attention to the way I work might be horrified to see I work off the `main` branch.  It horrifies me too but frankly I'm a developer of 1 at the moment, it serves little to purpose yet to work off dev branches.  You could call this a "trunk-based with discipline" method.  

## Development loop (repeat until ready):

```
# make one logical change
make format && make lint && make build && make test-coverage
git commit          # Conventional Commits: feat(module): ..., fix(module): ...
```

Before a release, optionally run the big guns: make tests (full matrix) and make test-e2e (32 min, don't touch the machine).

## Ship the commits:

```
git push            # fans out to GitHub + Tangled + Codeberg
```

The release-please action runs on that push and opens (or updates) the release PR, computing the version from the commit types.

## Add my simple summary note to the changelog:

```
make release-note
```

That's the whole step. It refuses to run unless I'm on a clean main, force-resets a fresh local copy of the bot branch (a stale one is impossible), opens $EDITOR on CHANGELOG.md, commits only that file, pushes to GitHub only (the mirrors reject the bot branch), and returns me to main. Write prose prose inside the new version's section, above the generated bullet list.

Never git switch to release-please--branches--main by hand. Never pull on it. Never reset onto it. The script is the only door.

## Merge the release PR (GitHub web, or gh pr merge --squash). This is the moment of release. Two automated things now happen in sequence:

- release-please tags vX.Y.Z and creates the GitHub release immediately, with your changelog section as the body.
- release.yml builds, signs, and notarizes the DMG (about 10 minutes), uploads it to the release, re-applies the changelog section to the release body, and pushes a chore(release): update appcast commit to main, which is what Sparkle serves to updaters.

## Then what (the part you asked about):

```
# Wait for release.yml to go green first. 
gh run watch        # or watch the Actions tab

# Pull the appcast commit BEFORE making any new local commits,
# or your next push gets rejected:
git switch main     # if not already there
git pull

# Verify (optional but calming):
gh release view vX.Y.Z          # notes present, DMG attached
```