*Repository guide by Claude, 19 December 2026, for Tensor Space 0.31 (commit 06d30d6). Hub: [[Tensor Space]]. For using the tool see [[Using Tensor Space]]. Map of both repositories: [[Guide to the repositories]].*

> **21 December.** The licence and the Pages workflow are now on the main branch, by a route other than pull request 2, which is superseded. At 0.102 there are 45 test suites, of which 34 run on bare Node.

This page is for someone who wants to run the tool from source, test it, change it, or release it. The commands are from the repository's own files. Where I have run something myself I say so; the last section is advice, marked as such.

## Getting the code

| You want | Do this |
|---|---|
| Only to use the tool | Download the single file `Tensor Space.html`. You do not need the rest |
| To read or test the source | On the [repository page](https://github.com/nemonesciat/Tensor-Space) choose **Code → Download ZIP**, or run `git clone https://github.com/nemonesciat/Tensor-Space.git` |
| To build or run the full tests | The above, plus [Node 24](https://nodejs.org) |

## What is where

| Location | Contents |
|---|---|
| `Tensor Space.html` | The built tool. It is committed, so a download always works |
| `main.ts`, `src/views/`, `src/workshops/` | Interface |
| `src/algebra/`, `src/geometry/`, `src/proofs/`, `src/schematic/`, `src/motion/` | The mathematics. None of it touches the browser, which is why it can be tested from a terminal |
| `src/library/`, `public/`, `examples/` | Guided examples, the portable catalog, sample files |
| `tests/` | Seventeen test suites |
| `tools/` | Checks run before a release: import boundaries, catalog freshness, Lean freshness, figure export |
| `formal/` | Five Lean files and the record of the run that checked them |
| `desktop/`, `tensor.mjs` | Windows wrapper; command-line runner |
| `*.md` at the top level | One guide per feature, plus `README`, `REVIEW`, `ROADMAP`, `ARCHITECTURE`, `HISTORY` |

## Commands

Run these from the top folder of the repository.

| Command | What it does | Needs packages |
|---|---|---|
| `npm ci` | Downloads the pinned packages (TypeScript, esbuild, three.js, KaTeX) into `node_modules/` | It is the download |
| `npm run verify` | Everything before a release: boundary check, Lean and catalog freshness, type check, rebuild, all tests | Yes |
| `npm test` | All test suites | Yes |
| `npm run build` | Rebuilds `Tensor Space.html` from the sources | Yes |
| `npm run site` | Builds, then writes `site/index.html` and `site/lessons.html` for hosting | Yes |
| `npm run lean` | Re-runs Lean on the five formal files (needs Lean 4.24 installed) | Yes |
| `npm run catalog` | Regenerates the public catalog | Yes |

**Testing without downloading anything.** Many suites import only the mathematical modules and run on a bare Node 24:

```
node --experimental-strip-types tests/memory.test.mjs
node --experimental-strip-types tests/workshop.test.mjs
node --experimental-strip-types tests/publication.test.mjs
node --experimental-strip-types tests/notation.test.mjs
```

I ran these four at version 0.20: 21 tests, all passing. `tests/test.mjs` and `tests/iteration.test.mjs` need the packages. I have not tried the suites added since.

**Checking the Lean files yourself.** Each file in `formal/` is self-contained and needs only Lean's standard library. With Lean 4.24 installed, `lean formal/Notebook3.lean` checks one. I checked all five at version 0.20: eight declarations, standard axioms only.

## Changing the tool

The repository's `ARCHITECTURE.md` gives the procedure. In short:

1. **Put the mathematics in a computational module** under `src/algebra`, `src/geometry`, `src/proofs` or `src/schematic`. It must not import interface code or use browser globals. A tool enforces this.
2. **Add a test beside it** covering a known result, an invalid input, and a save-and-reopen round trip where there is a file format. Add the new test file to the `test` command in `package.json`, or it will not run.
3. **Write one view** that takes a container and a session, and register it once in `src/workshops/workshops.ts`.
4. **Run `npm run verify`** and commit the rebuilt `Tensor Space.html` together with the source change.

Two rules from the roadmap about files:
- A change to a file format needs a sample in the old format and a test that a bad file is refused, in both this repository and the book's.
- Saved files hold data only. Nothing opened from disk is ever executed.

## How the tool is reviewed

- `REVIEW.md` lists, version by version, what each new feature claims and how to try to break it.
- Outside test results are on [issue 1](https://github.com/nemonesciat/Tensor-Space/issues/1) and on [[Tensor Space as a tool an assessment]], which has two test programs that run on bare Node.
- The book repository holds independent checkers for the tool's proof records and data: `companions/visual-proofs/` and `companions/price-geometry/`. See [[Scripts and what they check]].

## Publishing the hosted copy

[Pull request 2](https://github.com/nemonesciat/Tensor-Space/pull/2) adds a licence and a workflow that publishes the site. Once it is merged:

1. In the repository, **Settings → Pages → Source: GitHub Actions**. This is done once.
2. To publish, push a tag whose name starts with `v`, or open **Actions → Publish site → Run workflow**.

The tool then appears at `https://nemonesciat.github.io/Tensor-Space/`, with every lesson at an address ending in its short name. As of this writing the pull request is open and unmerged and the workflow has never run.

## Suggested release practice

*This section is advice from one reviewer. It describes nothing the project does yet.*

Versions 0.5 to 0.31 were committed in about four and a half hours. Nothing is wrong with building quickly; the difficulty is that no reader or reviewer can keep up with a version every nine minutes. A small amount of ceremony would fix that.

1. **Build on a working branch, release on `main`.** Let development commits go to a branch named, say, `dev`. Merge to `main` once a day or once a week. `main` then always holds a version someone could reasonably be asked to look at.
2. **One entry in `REVIEW.md` per release**, as now, but grouped: what is new, which claims are mathematical, the example that shows each, and what is known not to work.
3. **Tag the release.** The last tag is `v0.3.0`. A tag gives a release a permanent address, lets the wiki cite a version exactly, and is what triggers the hosted copy.
4. **Label each feature in the tool** with one of three words: *experimental*, *tested* (by the tool's own suite), *checked* (by an outside test). Today the Three legs tab and the bilinear-forms desk would carry the third.
5. **Keep the two audiences apart.** Features that serve the book (arithmetic, three legs, proofs, observation) need careful review because the book's readers will rely on them. Features that are a playground (quantum labs, spacetime, painting fields) can say so on their first screen and be reviewed lightly.
6. **Before each release, run `npm run verify` and say in the release note that it passed.**

With these in place a review becomes: read one release note, run one command, and spend the remaining time on independent checks of the new mathematical claims.
