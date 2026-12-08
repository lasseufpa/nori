# NORI versioning and release process

This file defines how NORI versions are numbered and the steps to publish one.
API and behavior changes are listed in [CHANGES.md](CHANGES.md); features, fixes and known
issues in [RELEASE_NOTES.md](RELEASE_NOTES.md).

## Version numbers

A NORI version is `vX.YY`: `X` is the major number and `YY` the two-digit minor number
(`v3.00`, `v3.01`, ..., `v4.00`).

| Item | Format | Example |
|---|---|---|
| Git tag | `nori-vX.YY` | `nori-v3.00` |
| Docker image (dev) | `ghcr.io/lasseufpa/nori:X.YY-dev` | `nori:3.00-dev` |
| Docker image (CI) | `ghcr.io/lasseufpa/nori:ci-X.YY` | `nori:ci-3.00` |
| Section in `CHANGES.md` and `RELEASE_NOTES.md` | `## NORI vX.YY (ns-3.NN, nr vA.B)` | `## NORI v3.00 (ns-3.48, nr v5.1)` |

Each release is tested with one ns-3 release and one nr version, listed in the
Compatibility table of the README.

### Major release (`X+1.00`)

Increase `X` and reset `YY` to `00` when at least one of these holds:

- **Dependencies:** the required ns-3 release or nr version changes.
- **E2 interface:** an xApp written for the previous release must be changed to keep
  working. Examples: a new ASN.1 version of E2AP or of an E2SM; a RAN function ID or OID
  changed; a Control Style, Action or RAN parameter ID changed or removed; a KPM
  measurement renamed or removed; a new message the xApp must route or answer.
- **C++ API:** a scenario written for the previous release no longer compiles, or an
  attribute default changes the simulated behavior. Examples: a public class, method,
  attribute or helper removed or renamed; an option of an example removed or renamed.

### Minor release (`X.YY+1`)

Increase `YY` for changes that keep xApps and scenarios of the same major release working:

- new attribute whose default keeps the previous behavior;
- new example, new option of an example, new KPM measurement or new RAN function;
- bug fixes.

A bug fix that changes reported values (KPM measurements, throughput, PRB usage) is
still a minor release, but it is listed under "Changed behavior" in `CHANGES.md`, because
results before and after the fix are not comparable.

### No release

Changes only to the documentation, the README or the CI workflows do not need a version. They reach `main` through a pull request and the `docs` workflow
publishes the manual.

## Between releases

- Every change reaches `main` through a pull request, with the `ci` workflow passing.
- A pull request that changes the API or the behavior adds an entry to the
  `## Unreleased` section of `CHANGES.md`.
- A pull request with a user-visible feature or fix adds an entry to the `## Unreleased`
  section of `RELEASE_NOTES.md`.
- The `Unreleased` entries decide the next number (major or minor) with the rules above.

## Release checklist

1. **Number and coverage.** Read the `Unreleased` sections and choose `vX.YY` with the
   rules above. The notes of a release cover every change since the previous tag: compare
   them with `git log --no-merges nori-vPREV..main` and
   `git diff --stat nori-vPREV main -- model helper examples`.
2. **Release pull request** (branch `release/nori-vX.YY`) into `main`:
   - rename `## Unreleased` to `## NORI vX.YY (ns-3.NN, nr vA.B)` in `CHANGES.md` and
     `RELEASE_NOTES.md`;
   - add or update the row of the Compatibility table in `README.md`;
   - set `version` and `release` in `doc/source/conf.py`.
3. **Checks on the merge commit in `main`:**
   - the `ci` and `docs` workflows pass;
   - test with a Near-RT RIC, which the CI does not cover: run
     `nori-testbed-scenario --enableE2=true` against the RIC and check the E2 Setup, a KPM
     subscription with periodic indications and an RC slice quota answered with RIC
     Control Acknowledge. Write the RIC and xApp versions used in the release notes.
4. **Tag.** Create an annotated tag on the merge commit of `main` and push it:

   ```bash
   git switch main && git pull
   git tag -a nori-vX.YY -m "NORI vX.YY (ns-3.NN, nr vA.B)"
   git push origin nori-vX.YY
   ```

5. **Images.** Check that the `image` workflow published `nori:X.YY-dev` and `nori:ci-X.YY`
   on GHCR.
6. **GitHub release.** Create a release from the tag, with the text of the version section
   of `RELEASE_NOTES.md`.
7. **Next version.** The first pull request after the release adds empty `## Unreleased`
   sections at the top of `CHANGES.md` and `RELEASE_NOTES.md`.

## Rules for tags

- Tag only commits of `main`. A tag on a branch that is not merged leaves the release
  outside the history of `main`.
- Do not move or delete a published tag. If a release has a defect, fix it in `main` and
  publish the next minor release.
