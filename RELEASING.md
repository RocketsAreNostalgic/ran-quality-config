# Releases

This package uses the organisation's [Profile A](https://github.com/RocketsAreNostalgic/.github/blob/main/docs/release/RELEASE_PROFILE_A.md)
release workflow. Release Please chooses the version, writes the changelog, opens the release PR,
and creates the tag and GitHub Release. Don't create or move tags by hand. Nothing is published to npm.

## Versions

The first release is `0.1.0`, the version `package.json` already has. Until `1.0.0`, `feat` and
breaking changes raise the minor version, and `fix` raises the patch version.

The squash title decides whether a change is released. If a PR changes what consumers get
(`eslint/`, `prettier/`, `stylelint/`, or the exports and peer dependencies in `package.json`), title it
`feat` or `fix`, with `!` if it's breaking. `build`, `chore`, `ci`, `deps`, `docs`, `refactor` and
`test` don't start a release on their own. Reviewers check this.

## Publish a release

1. Merge reviewed PRs. After `Quality` passes on `main`, Release Please opens or updates the release PR
   and `Quality` runs on it.
2. Check the release PR against Starter and Booster, as the [version policy](README.md#version-policy)
   requires, and record the commits you tested.
3. Squash-merge the release PR, with the owner's approval, once its checks and review pass.
4. After `Quality` passes on `main` again, check that the tag and GitHub Release exist and that the tag
   points to the merged commit. Consumers can then [pin it](README.md#pin-a-release).

If a release fails, fix the cause in a new PR. Never replace a published release.
