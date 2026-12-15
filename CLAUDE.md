# CLAUDE.md

The README covers how to run and deploy the site.

## Validation

`.github/workflows/ci.yml` checks every pull request on a free GitHub-hosted runner (the repo is public): `hugo --minify` with Hugo extended, and the pull request title against Conventional Commits, which release-please reads. Its `ci-ok` job is the required check on main; wait for it with `pr-wait <pr> -R MetsaApp/amager-runners-race`.
