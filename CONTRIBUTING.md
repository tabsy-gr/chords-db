# Contributing

Thanks for helping. This is a general-purpose, source-available (MITNC-1.0) chord
and scale database, so a good change is one that's useful to any project that
draws or looks up chords.

## Ways to help

- **Report a wrong voicing or formula.** Open an issue with the voicing id
  (for example `guitar/Ab/major/5`) or the scale id, what's wrong, and a
  source if you have one.
- **Add or fix voicings.** Edit the JSON under `data/`, regenerate, and open a
  pull request. See [Changing the data](#changing-the-data).
- **Verify voicings you've played.** Verifiers sign off voicings for an
  instrument they play. See [VERIFIERS.md](./VERIFIERS.md).
- **Improve the code or docs.** Bug fixes, tests and clearer docs are all
  welcome.

For a larger change, such as a new instrument, tuning or API, open an issue
first so we can agree on the shape before you do the work.

## Setup

You need Node.js 22 or later (CI uses 24 and 26).

    npm ci
    npm run build
    npm run test:run

## Changing the data

- `data/` is the source of truth. `lib/` and `reports/validation.md` are
  generated: never edit them by hand. After a data change, run
  `npm run build:data` and `npm run validate`, and commit what they produce.
- Format data files with `npm run format:data`.
- Every voicing must pass the validator; `npm run test:run` fails on any
  validation error.
- Voicing ids are permanent. Add new ids; never rename or move existing ones.
- Record every added, corrected or removed voicing in `data/changes.json`,
  so `UPSTREAM-DIFF.md` can explain it (`npm run upstream-diff`).
- Say where a voicing comes from in its `sources`, for example a chord book
  and page.
- Every chord quality and scale formula cites a source: `derivation: "cited"`
  with a verbatim `quote`, or `derivation: "compositional"` with an
  `explanation`.

The full list of rules that reviewers check is in
[.github/copilot-instructions.md](./.github/copilot-instructions.md).

## Before you open a pull request

    npm run typecheck
    npm run test:run
    npm run check:format

CI runs the same, plus a check that `lib/` and the validation report are up
to date.

- Use [Conventional Commits](https://www.conventionalcommits.org/) for commit
  titles: `feat(data): …`, `fix: …`, `docs: …`, `chore(deps): …`.
- Write the PR title for the changelog (see below).
- Every PR is reviewed by a maintainer. The review process is in
  [docs/copilot-code-review.md](./docs/copilot-code-review.md).

## Changelog and credit

You don't write changelog entries. Each release's notes are generated from
the pull requests merged since the previous release: one line per PR, with
its title, its author and a link, a **Contributors** line, and a **New
Contributors** section for first-time contributors. The same notes go into
`CHANGELOG.md` (which ships in the npm package) and the
[GitHub release](https://github.com/tabsy-gr/chords-db/releases).

So **the PR title is your changelog line.** Write it for someone who uses the
package, in Conventional Commits form:

- `feat(data): add two Ab major guitar voicings`
- `fix(data): correct the fingering of guitar/C/major/3`
- `feat: add the mandolin (G D A E)`

If someone else should be credited too, such as the person who reported a
wrong voicing, add a `Co-authored-by:` trailer or mention them in the PR.
[AUTHORS](./AUTHORS) lists everyone who has ever contributed a commit
(`npm run authors`).

## Releases

Contributors don't need to do anything after their PR is merged. Every merge
to `master` that changes the package (`data/`, `lib/`, `schema/`, `src/` or
the package files) is released straight away: CI bumps the version, writes
the notes into `CHANGELOG.md`, publishes to npm with provenance, tags
`v<version>` and creates the GitHub release.

Maintainers pick the size of the bump with a label on the PR before merging:

| Label | Bump | Use it for |
| --- | --- | --- |
| (none) | patch | New or corrected voicings, data fixes, bug fixes |
| `release:minor` | minor | A new instrument, tuning, scale family or API, and any breaking change while below 1.0 |
| `release:major` | major | Reserved for 1.0 |
| `skip-changelog` | | Leaves the PR out of the notes (for example a revert) |

Docs, tests and CI changes don't trigger a release on their own; they're
listed in the next one.

## License

By contributing, you agree that your contributions are licensed under the
[MITNC-1.0 license](./LICENSE), which grants no rights to Anthropic, PBC or its
affiliates. Contributions made before the switch from MIT stay under the
[MIT License](./LICENSE-MIT).
