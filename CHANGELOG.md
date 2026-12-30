# Changelog

## Unreleased

## [0.4.2] - 2026-12-30

- fix: keep the Chrome version in browser headers ahead of stable releases
- refactor: drop the redundant subclass check when collecting definitions
- chore: update CHANGELOG.md

## [0.4.1] - 2026-12-19

- refactor: use child steps for the win and place payout cells like the other bet types
- fix: convert full-width characters in odds cells before reading them
- chore: update CHANGELOG.md

## [0.4.0] - 2026-12-19

- fix: return null instead of zero for non-numeric cells in the program, preview and result parsers
- ci: drop the scope from dependabot commit messages
- docs: correct the kanji in the license line of the READMEs
- test: add sandboxed end-to-end tests for the release scripts
- fix: run the release and merge scripts against their own repository wherever they are called from
- fix: accept array values in psr-4 when merging package manifests into the root
- fix: drop stale requirements from the root manifest and stop when packages disagree on a constraint
- fix: stop the release when a GitHub release cannot be created and create the missing ones on the next run
- fix: stop merging manifests when a package is missing from replace in the root composer.json
- fix: normalize package manifests during a release so a package without extra still passes lint
- feat: put the release files back when a release stops partway
- feat: resume a release that stopped after tagging by running it again with the same version
- fix: let packages without require or require-dev through the release
- fix: keep backslashes in commit subjects intact when writing the changelog
- fix: refuse to start a release from the wrong branch, with uncommitted release files, behind origin or with a malformed version
- fix: reuse the changelog section when rerunning an interrupted release instead of writing it twice
- chore: have pint reject blank lines just inside curly braces
- style: remove the blank line before the closing brace in CoreDispatcher
- fix: restore the Unreleased heading before stamping a release and abort early when the tag already exists
- fix: commit the changelog section with the prepare release commit so tags carry their own entry
- ci: add PHP 8.6 to the workflow matrices
- chore: bump psalm to ^7.0 so the dev dependencies install on PHP 8.6
- chore: update CHANGELOG.md

## [0.3.0] - 2026-11-15

- ci: capitalize Composer in the audit step name
- chore: drop the comment on the fixture section in .editorconfig
- refactor: rename parseCourseFixed to parseFixedCourse in the program parser
- feat: return whether the course entry is fixed from the program scraper
- chore: update package README requirements during releases
- docs: bump boatrace/* requirements in package READMEs to ^0.2.0
- chore: update CHANGELOG.md

## [0.2.0] - 2026-10-30

- feat: return whether the stabilizer was used from the program scraper
- chore: rename the monorepo and split repositories to boatrace-php
- fix: keep composer.json at four-space indentation through releases
- chore: add an .editorconfig
- docs: add a README for the monorepo
- chore: update CHANGELOG.md
- fix: qualify the branch ref when pushing a split to an empty repository and hide signatures in changelog

## [0.1.0] - 2026-09-12

- chore: initial commit
