# judo-versions — module agent doctrine

## Module purpose

`judo-versions` is the estate's version manifest publisher: its `pom.xml`
`<properties>` block is the one place a released version number of every judo-ng
artifact is recorded, and the build filters that block into a flat
`versions.properties` plus two versions-maven-plugin rulesets, so consuming
projects pin a whole consistent dependency set instead of hand-editing POMs.

Artifact: `hu.blackbelt.judo:judo-versions`, packaging `jar`, version
`${revision}` (default `1.0.0-SNAPSHOT`), Java 17. It carries no Java sources —
its deliverable is the filtered resources under `src/main/resources` plus the
checksum/ruleset artifacts attached by profiles.

## Reactor map

`pom.xml` declares **no `<modules>`** — `judo-versions` is a single-module
(non-aggregator) reactor. Nothing to descend into; the module's whole output is
produced by resource filtering plus profile-attached artifacts in this one POM.

<modules>
  (none — single-module jar reactor)
</modules>

## Build commands

Use the bundled Maven wrapper (`./mvnw`), never a repo-root `mvn`.

```bash
# Standard build — filters src/main/resources into target/classes
./mvnw clean install

# Skip checksum generation (generate-checksum profile is on unless disabled)
./mvnw clean install -Dignore_checksum=true

# Resolve the current version
./mvnw help:evaluate -Dexpression=project.version -q -DforceStdout

# Deploy the version manifest artifacts to Judo Nexus
./mvnw -Psign-artifacts -Prelease-judong deploy

# Upload target/ contents to the raw judo-versions repository (public site)
./mvnw -Prelease-judong -Prelease-versions deploy

# Upload only the filtered version-ruleset-*.xml files
./mvnw -Prelease-judong -Prelease-rulesets deploy
```

### Maven profiles

| Profile | Effect |
|---|---|
| `generate-checksum` | Active unless `-Dignore_checksum=true`. Runs `checksum-maven-plugin`, then attaches `artifacts-checksums.csv`/`.xml` (classifier `checksum`) and `target/classes/versions.properties` (classifier `versions`, type `properties`). |
| `sign-artifacts` | GPG-signs artifacts via `sign-maven-plugin`. |
| `release-dummy` | Redirects distributionManagement to `file:///tmp/...` for dry runs. |
| `release-judong` | Skips `maven-deploy-plugin`, deploys via `nexus-staging-maven-plugin` to `https://nexus.judo.technology/repository/maven-judong-snapshots/`. |
| `release-central` | Deploys via `nexus-staging-maven-plugin` to OSSRH with `autoReleaseAfterClose`. |
| `release-versions` | `wagon-maven-plugin` uploads all of `target/` to `dav:.../repository/judo-versions/${project.version}`. |
| `release-rulesets` | `wagon-maven-plugin` uploads `target/classes/version-ruleset-*.xml` to `dav:.../repository/judo-versions`. |

`flatten-maven-plugin` runs at `process-resources` in `resolveCiFriendliesOnly`
mode, so `${revision}` is resolved into the deployed POM; `.flattened-pom.xml`
is git-ignored.

**Contract:** `src/main/resources` is declared with `<filtering>true</filtering>`.
Every `${...}` placeholder in those files is substituted from the POM
`<properties>` at build time — a placeholder with no matching property survives
literally into `target/classes` and ships broken.

See `CONTRIBUTING.md` for the JDK/Maven toolchain expectations and the
issue/PR submission process.

<!-- dox-doctrine -->
## Documentation Update Protocol (WRITE discipline)

Per-directory `AGENTS.md` files form a tree. Each directory `AGENTS.md` is the
per-file record for the files in that directory. This module-root `AGENTS.md`
holds doctrine + architecture pointers only — never a per-file index.

**Keep the root lean.** This file loads into every agent turn — every byte costs
tokens on every turn. A verbose root file buries the rules the model must follow
(signal dilution) and measurably degrades adherence; a lean file keeps doctrine
salient. Default assumption: your update does NOT belong in the root — route it
by the table below.

**Route every doc update by kind:**

| Kind of update | Goes in |
|---|---|
| New file in a directory, or its per-file detail / change history | Nearest directory `AGENTS.md`. Add a `` | `<basename>` | <purpose> | `` row, path-alphabetical. |
| Data flow, protocol, architecture rationale | `docs/architecture.md` or a `docs/<topic>.md` |
| End-user / developer setup | `README.md` |
| Cross-cutting rule every agent needs every turn (rare) | this module-root `AGENTS.md` |

**Read before editing (chain walk).** Before editing a file, read the nearest
`AGENTS.md` chain root→leaf so you know the file's recorded purpose, contracts,
and change history. Do not edit blind.

**Update after editing (closeout pass).** After changing a file, update its row
in the nearest directory `AGENTS.md`: find the file's row, update its purpose in
place; if absent, add it in path-alphabetical order. New directory → scaffold
its `AGENTS.md`. One row per file. The purpose carries a one-line summary, key
exported symbols, contracts/invariants, and `See change: <id>` history.

**Row style (caveman).** Short declarative fragments. Drop articles. Subject →
verb → object, present tense. One fact per row. Prefer concrete tokens (paths,
symbols, env vars) over prose. Keep identifiers verbatim.

**Size rule — split an over-large directory `AGENTS.md` file-based.** pi
auto-injects a directory `AGENTS.md` on every turn when cwd sits at/below it, so
an over-large directory `AGENTS.md` is not supported. Split it file-based: a row
exceeding the length threshold promotes to a per-file `<File>.AGENTS.md`
sidecar carrying that file's full detail (including every `See change:`). The
sidecar is pull-only — its name is not `AGENTS.md`, so pi never auto-injects it
— yet it stays search-indexed (`agents` doc_type). The directory `AGENTS.md`
keeps a one-line summary plus a `→ see `<File>.AGENTS.md`` pointer. Rows within
the threshold stay verbatim (lossless).

## Finding docs (READ discipline)

`kb_*` tools are faster and cheaper than raw search — they return a one-line
purpose + key exports per file, not raw bytes. **This fires on the ACTION, not
the intent** — before you `grep`/`rg` for a symbol, `cat`/read a file to learn
what it does, or chase an import, the kb call goes first. It fires **even
mid-task when you already know the file**; knowing the file does not exempt you.
When your reflex is the left column, run the right column instead:

| You're about to… | Do this FIRST instead |
|---|---|
| `grep -rn "SymbolName" src/` — find where a fn / type / const lives | `kb_search --doc-type agents "SymbolName"` — tree indexes key exports per file |
| `grep -rn "feature\|topic" src/` — how does X work / where's X handled | `kb_search "feature topic"` |
| `cat` / read a file just to learn its purpose before editing | `kb agents <path>` — one-line purpose + exports + change history |
| chase imports / callers across files | `kb_neighbors <path\|heading>` |
| read one doc section in full | `kb_get <path> <section>` |

**Fall-through (explicit):** if the kb call returns nothing relevant, `rg` /
source read is allowed — then add the missing directory `AGENTS.md` row per the
WRITE discipline. kb does NOT replace grep; it goes first.

## Scope guard

Version numbers in this module are propagated by tooling (`judoctl` version
fetch/propagate, `judo-version-updater-maven-plugin`). Hand-editing a
`*-version` property here changes what every consuming project resolves — treat
it as a release action, not an edit.

<!-- dox-check -->
## Pull request check for `AGENTS.md` rows

Which files need a row: files in a directory that has an `AGENTS.md`. Files in the repository root need none, and files
in an existing directory without an `AGENTS.md` need none until it gets one; never add them to this file. A new source
directory gets its own `AGENTS.md`. Without the `kb_*` tools, search with `rg` and read the files directly.

`.github/workflows/dox.yml` reports on a pull request: a changed file whose row was not updated, a deleted file that still
has a row, and in `src/` also a new file without a row, a new directory without an `AGENTS.md`, and a new row that
names a missing file. It does not ask for changes to `pom.xml` rows. With `--mode warn` in the workflow it only reports, with `--mode fail` it fails the pull request.
Run it before you push: `python3 .github/scripts/check-dox.py --base origin/develop` (`origin/master` in a repository
without `develop`).

Rows still right after the change? End a commit message with an empty line and then this line:
`Dox-Unchanged: <reason>`
It counts for every unchanged row of the pull request, so read them all first.
