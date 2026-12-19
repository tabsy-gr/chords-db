# Contributing

Thanks for helping. This is a general-purpose, open-source (MIT) chord and
scale database, so a good change is one that's useful to any project that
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

You need Node.js 22.11 or later (CI uses 24 and 26).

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
- Add a changeset if the change affects the published package (see below).
- Every PR is reviewed by a maintainer. The review process is in
  [docs/copilot-code-review.md](./docs/copilot-code-review.md).

## Changesets

Releases and the changelog are managed with
[Changesets](https://changesets.dev). A changeset is a small Markdown file in
`.changeset/` that says what your PR changes for people who use the package,
and how big the change is.

### When you need one

Add a changeset when your PR changes what ships to npm: anything in `data/`,
`lib/`, `schema/` or `src/`, or the package's dependencies and exports.

You don't need one for docs, tests, CI or scripts that aren't published. A
bot comments on every PR to say whether it has a changeset; a maintainer can
add one for you from that comment.

### How to add one

    npx changeset

Pick the bump type and write one or two sentences for the changelog. Commit
the file it creates with your PR.

While the package is below 1.0:

| Bump | Use it for | Example |
| --- | --- | --- |
| `patch` | New or corrected voicings, data fixes, bug fixes | "Adds two Ab major guitar voicings: x-11-10-8-9-x and x-11-13-13-13-x." |
| `minor` | A new instrument, tuning, scale family or API, and any breaking change | "Adds the mandolin (G D A E)." |
| `major` | Reserved for 1.0 | |

Write the summary for someone reading the changelog, not the code: what
changed and what they need to do, if anything.

### Credit

The changelog line and the GitHub release credit the PR's author
automatically ("Thanks @you!"). If someone else should be credited too, for
example the person who reported a wrong voicing, list them in the changeset:

    ---
    "@tabsy-gr/chords-db": patch
    _:
      author: [your-login, reporter-login]
    ---

    Corrects the fingering of guitar/C/major/3.

Co-authors of a commit can also use a `Co-authored-by:` trailer.
[AUTHORS](./AUTHORS) lists everyone who has ever contributed a commit
(`npm run authors`).

## Releases

Maintainers release; contributors don't need to do anything after their PR
is merged.

1. When a PR with a changeset is merged, a bot opens (or updates) a
   "chore(release): version package" PR. It bumps the version and adds the
   new section to `CHANGELOG.md`, built from all pending changesets.
2. When a maintainer merges that PR, CI builds, tests and publishes the
   package to npm with provenance, tags `v<version>`, and creates a
   [GitHub release](https://github.com/tabsy-gr/chords-db/releases) with the
   same notes.

The changelog ships in the npm package (`CHANGELOG.md`) and is linked from
the README.

## License

By contributing, you agree that your contributions are licensed under the
[MIT License](./LICENSE).
