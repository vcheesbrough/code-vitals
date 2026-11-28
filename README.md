# code-vitals

Measures of a project's code — size, complexity, change and functionality —
recorded at every trunk commit, so they can be explored over time.

A collector (Python, lizard, tokei), shipped as a container image, runs from
each project's trunk pipeline — one Woodpecker plugin step the project adds
itself (§ Measuring a repo) — and records every trunk commit not yet measured.
Measures are versioned plugins: bumping a version recomputes that measure over
the full git history. Results land in a Postgres star schema and are explored
in Apache Superset.

Status: pre-MVP. See [AGENTS.md](AGENTS.md) for working rules.

## Development

Needs [uv](https://docs.astral.sh/uv/) and Docker.

```sh
uv sync
uv run ruff format --check && uv run ruff check && uv run mypy
./scripts/with-test-postgres.sh uv run pytest   # database tests skip without it
for t in scripts/test-*.sh; do sh "$t"; done
uv run code-vitals --version
```

The image build runs all of the above in its test stage; AGENTS.md lists the
exact command CI uses.

## The collector image

`registry.desync.link/code-vitals-collector` carries:

| Tool | Pinned in |
| --- | --- |
| Python 3.13 (`python:3.13.16-slim`, by digest) | `Dockerfile` |
| lizard | `pyproject.toml` (`lizard==…`) and `uv.lock` |
| tokei (built from source) | `tool-versions.env` |
| git | Debian package of the base image |

Changing a pinned measuring tool changes measured values, so it is a measure
version bump, never a silent update.

`registry.desync.link/code-vitals-plugin` (`plugin/Dockerfile`) is that image
plus the docker CLI, with `code-vitals plugin` as its entrypoint: the
Woodpecker plugin of § Measuring a repo. It is built, checked and published with
the collector under the same version, and starts the collector of that version.

## Measuring a repo

A public repo is measured by adding one step to it (a private one adds a
token: § Measuring a private repo), in
`.woodpecker/code-vitals.yml` — no change to code-vitals and no secrets change
(the writer password is in the broker's shared layer):

```yaml
# code-vitals: record this repo's trunk commits (vcheesbrough/code-vitals).
when:
  - event: [push, manual]
    branch: main
skip_clone: true  # the collector clones the repo itself, with full history
steps:
  code-vitals:
    # Moving tag: code-vitals AGENTS.md § Deviations register.
    image: registry.desync.link/code-vitals-plugin:stable
    pull: true  # the tag moves: without it an agent keeps its cached image
    failure: ignore
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
    settings:
      trunk: main
      version_sources:            # optional; tried in order, the minor is the iteration
        - {path: Cargo.toml, kind: cargo-workspace}
      areas:                      # optional; without it: tests vs everything else
        version: 1                # bump whenever the rules change
        rules:
          - {glob: "crates/**", area: server}
          - {glob: "frontend/**", area: web}
      writer_password:
        from_secret: code_vitals_prod_writer_password
```

- `trunk` (required): the branch whose first-parent history is measured.
- `version_sources`: each `{path, kind}`, `kind` one of `cargo-workspace`,
  `cargo-package`, `pyproject`, `plain`.
- `areas`: `version` and `rules` (`{glob, area}`, first match wins, area names
  lower-case words). Shared excludes, the test rules and the `tooling`
  catch-all are added around them (`src/code_vitals/areas.py`). Changing the
  rules without a new `version` is refused; a new `version` re-measures the
  repo's history at the next deploy, and its fixed values in
  `expected_values.toml`, if any, are skipped until repinned.

The step must be in `.woodpecker/code-vitals.yml` (deployments read its
settings there; the plugin refuses to run from any other workflow). Keep
`pull: true`: Woodpecker otherwise pulls a step image only when the agent
lacks it, so the step would go on running the plugin — and the collector of
that plugin's version — from before the last prod deploy moved `:stable`. The plugin
validates the settings (`src/code_vitals/settings.py`; an unknown or invalid
setting fails the step with a message naming it), then starts the
collector on code-vitals' prod network through the socket. The first run
registers the repo under its name and URL (a second repo of the same name
from another URL is refused; if the repo itself moved, the database owner
updates `repo.url`, as the error says) and measures its whole history. Every
deployment then re-measures it from the same settings, read from that file at
its trunk head; a repo whose file has no plugin step is skipped (§
Collecting: it stops holding new measure versions back, and its history stays
visible). The
operations and e2e-suite rules of the `functionality` measures are still per
repo name in `src/code_vitals/measures/functionality.py`, so a new repo has
none until one is added there (a measure version bump).

Once the run is recorded, the step also counts the rows each dashboard chart
with an x-axis now queries (§ Superset) and **fails, naming the chart, when one
is past 80% of its row limit** — on the very push whose data takes it there,
with no code-vitals deploy in between (card #553). The data is recorded all
the same, and `failure: ignore` keeps the repo's pipeline green: the failed
step is the report, until a code-vitals change to `superset/dashboard/` makes
room.

### Measuring a private repo

A private repo adds one setting to the same step (card #602):

```yaml
      clone_token:
        from_secret: github_token
```

- **The token:** the broker's shared-layer `github_token`, which every repo's
  pipelines can read (as they can the writer password), so a private repo
  needs no broker change and no Woodpecker `netrc_trusted` change either. It
  must be able to read the repo (`contents:read`). Deployments clone the repo
  with the same secret: the deploy's `collect` step has it as
  `CODE_VITALS_CLONE_TOKEN`.
- **How it is used:** the plugin hands it to the collector on stdin
  (`collect --clone-token-stdin`); `scripts/run-collector.sh` does the same for
  `backfill-repo`. It is never an argument or a container variable (so not in
  `docker inspect`), never in the URL (`repo.url` refuses `@`), and never in
  the clone: git gets it from a credential helper set for the one `clone`
  command, with every configured helper cleared first so none stores it. It
  is never logged, put in a span or stored.
- **Private or public** is recorded on `repo.private` by each plugin run that
  cloned the repo: with `clone_token` it is private, without it public. A
  failed clone changes nothing. Deployments clone private repos with the token
  and public ones anonymously, exactly as before. A private repo whose
  deployment has no token, or whose token cannot read it, fails the
  deployment's `collect` step; it is never skipped.
- **Visibility:** its name, area rules, paths and sizes are shown on the
  dashboard like any other repo's, to everyone with Superset access (behind
  Authentik, groups managed by hand). Private repos are not filtered out.

code-vitals measures itself the same way (card #562): its own
`.woodpecker/code-vitals.yml` runs beside the build on every `main` push,
never gating it, with areas `collector` (`src/`, but the pinned values in
`expected_values.toml`, which are `tests`), `dashboard` (`superset/`),
`tests` and `tooling`, and no operations or e2e-suite rules. Two of its
commits are pinned in `expected_values.toml` like the other repos'.

## Versioning

Ported from bored (its `.woodpecker/build.yml`, card #461):

- **Version** = `MAJOR.MINOR` from `pyproject.toml` + the push pipeline's
  Woodpecker number as the patch. `MINOR` is the iteration number; pre-MVP
  versions are `0.N.<pipeline>`.
- **Every push** (any branch) builds the image, runs every test inside the
  build, then publishes `:<version>` and `:commit-<sha>`. An existing version
  is never overwritten.
- **Deployments** promote an already-published image and never rebuild; the git
  tag (same string as the version) is pushed only after a successful
  deployment.

## Collecting

```sh
CODE_VITALS_DATABASE_URL=postgresql://code_vitals_writer:…@code-vitals-db:5432/code_vitals \
CODE_VITALS_SETTINGS='{"trunk": "main", "version_sources": [{"path": "Cargo.toml", "kind": "cargo-workspace"}]}' \
  code-vitals collect --repo bored --url https://github.com/vcheesbrough/bored.git \
    --clone /path/to/full/clone --trigger push
```

`CODE_VITALS_SETTINGS` holds the repo's plugin settings as JSON (§ Measuring a
repo); the plugin passes them so. `--fetch` in place of `--clone` clones
`--url` into a temporary directory first (a failed clone is recorded as a
failed run). `--url` is recorded on the repo for deployments to clone.

Records every trunk commit (first-parent history of the repo's trunk) not yet
measured, for every registered measure version (`src/code_vitals/measures/`),
into the database as the writer role. Safe to rerun, to run concurrently (a
per-repo advisory lock), and to interrupt (each commit is one transaction; the
next run finishes the rest). The measured repos are the rows of the `repo`
table; each registers itself on its plugin step's first run. Then it counts
the dashboard charts' rows (§ Superset) and exits 1 when one is past 80% of
its row limit, or the rows cannot be counted — the run stays recorded.

A run with no failed commit records that the repo is caught up on every
version it ran (`measure_backfill`). A version turns `complete` once every
*active* repo has caught up on it, and a repo's area ruleset once a run under
it succeeds; that is when the `current_*` views switch to them. A
non-recomputable measure version is recorded only at commits from its
release on (`measure_recomputable` and `measure_released_at` in
`current_measurement` mark the break).

Every deployment runs this over every registered repo with the deployed
image, in parallel, then checks (`scripts/run-collector.sh`):

- `code-vitals list-repos` — the registered repos and their URLs, but the
  retired ones.
- `code-vitals backfill-repo --repo R --url U --trunk T` — clones the repo,
  reads its plugin settings from `.woodpecker/code-vitals.yml` at the trunk
  head (no plugin step: marked skipped, exit 3), collects with trigger `backfill`,
  then checks: a second catch-up finds nothing to do, the repo's area ruleset
  is `complete`, and the values at its fixed commits in
  `src/code_vitals/expected_values.toml` (a repo without an entry has none)
  are exactly those recorded. A change that alters values bumps the measure's
  version and updates the table in the same PR; on a mismatch the command
  prints the recorded entries to paste.
- `code-vitals check-status --repo R …` — every version this build registers
  is `complete`, and the last run of every repo collected (not skipped)
  succeeded.

A repo a deployment cannot re-measure — no plugin step at its trunk head, or
no URL — is **skipped** (`repo.skipped_at`, set by `backfill-repo` and
`list-repos`). A skipped repo does not count toward completing a version, so
a measure bump completes and deploys while it is away. Its history stays in
the views, frozen at the newest complete version of each measure it had
caught up on (so its charts can be one version behind the other repos';
`measure_version` says which), and `freshness.skipped_at` says since when.
Nothing un-skips it by hand: a run with no failed commit — its own plugin
step's, or a deployment's once the step is back — measures every registered
version at every trunk commit, and makes it active again once it has caught
up on every version the views show, at which point its charts switch to the
current versions whole. A clean run of an older collector, which lacks a
newer current version, leaves it skipped; so does a current version no build
registers any more, until it is retired (`code-vitals retire`). When
every registered repo is skipped, `check-status` does not check the versions
(nothing could backfill them).

A repo whose clone fails is never skipped: the deployment fails, because a
forge outage or a network fault looks exactly like a repo that is gone. A repo
that really is gone — deleted, made private without `clone_token`, or moved
without `repo.url` being re-pointed — would therefore fail every deployment,
so the owner **retires** it (card #586), as the writer, on prod's network
(dev is recreated from prod on every deploy, so a dev retirement does not
survive; retiring in prod covers both):

```sh
docker run --rm --network code-vitals_default \
  -e CODE_VITALS_DATABASE_URL=postgresql://code_vitals_writer:…@code-vitals-db:5432/code_vitals \
  registry.desync.link/code-vitals-collector:stable retire-repo <repo>
```

A retired repo (`repo.retired_at`) is skipped too, with everything above that
means — it stops counting toward completing a version (one waiting only for it
completes at once), and its history stays in the views, frozen — and
`list-repos` leaves it out, so deployments no longer clone it.
`freshness.retired_at` (*Retired since* on the Freshness tile) says since
when. It comes back by itself: the first run that clones it from its URL again
— its own plugin step's — clears the mark, and it is then a skipped repo,
active again once caught up. `code-vitals unretire-repo <repo>` clears the mark
by hand (the next deployment clones it, and fails while it is still gone). Its
rows are never deleted.

`code-vitals retire <measure> <version> [--delete-rows]` retires a version this
build no longer registers: it leaves the views; `--delete-rows` also deletes
its rows, as the owner.

Telemetry is configured by the standard `OTEL_*` variables only — none set
means off. In a deployment: `OTEL_EXPORTER_OTLP_ENDPOINT=http://monitor-alloy:4318`,
`OTEL_EXPORTER_OTLP_PROTOCOL=http/protobuf`,
`OTEL_RESOURCE_ATTRIBUTES=deployment.environment.name=<env>`; the container must
be on the stack network and `proxy-backend`.

## Measures

Snapshot measures, recorded at every trunk commit and split by area
(each repo's versioned area rules are in its plugin settings; shared
excludes and test rules in `src/code_vitals/areas.py`):

| Measure | Tool | Facet | What |
| --- | --- | --- | --- |
| `files` | git | — | regular files in the tree, unsplit |
| `lines_of_code` | tokei | language | code lines (not comments or blanks) |
| `source_files` | tokei | language | files tokei recognises |
| `nloc` | lizard | — | non-comment lines of the files lizard analyses |
| `functions` | lizard | — | functions and methods |
| `complexity_total` | lizard | — | sum of cyclomatic complexity |
| `functions_over_10` | lizard | — | functions with complexity over 10 |
| `max_function_complexity` | lizard | — | the most complex function's complexity |
| `function_complexity` | lizard | — | one row per function (hotspots), in `function_complexity` |
| `operations` | regex | kind | HTTP routes, gRPC methods (distinct `Service.Method`), MCP tools, outside the tests area |
| `e2e_scenarios` | regex | suite | Playwright scenarios, Kotlin `@Test`, Rust integration tests, per suite |

Flow measures (what each commit changed against its first parent, summed per
period): `lines_added`, `lines_deleted`, `files_changed`, by area, from
`git diff --numstat --no-renames`.

The operation and suite patterns are per repo, in
`src/code_vitals/measures/functionality.py`; their digest is part of each
measure's definition, so changing a pattern needs a version bump.

Ratios are not stored: complexity per 1,000 lines is `complexity_total / nloc`
(lizard's lines, as the prototype used), not over tokei's `lines_of_code`.

## Database

`code-vitals migrate` applies the schema (`src/code_vitals/db/migrations/`,
plain SQL, numbered) and then the role grants (`src/code_vitals/db/roles.sql`)
to the database named by `CODE_VITALS_DATABASE_URL`, as its owner. With
`CODE_VITALS_WRITER_PASSWORD` / `CODE_VITALS_READER_PASSWORD` set, those roles
get their login.

| Role | May |
| --- | --- |
| `code_vitals` (owner) | everything; used only by `migrate` and `retire --delete-rows` |
| `code_vitals_writer` (the collector) | read, insert and update the tables, and read the reader's views (to count the charts' rows, card #553); never alter, drop, delete or create |
| `code_vitals_reader` (Superset) | `SELECT` on `current_measurement`, `current_function_complexity` and `freshness` only |

The `current_*` views show only measure versions and area rulesets whose
backfill is `complete`, so a chart never mixes two definitions of a measure
within a repo. A skipped or retired repo (§ Collecting) stays at the versions
it had caught up on.

## Superset

https://code-vitals.desync.link (prod) and https://code-vitals-dev.desync.link
(dev). Sign in through Authentik; access needs membership of
`code-vitals[-dev]-users` (explore and build charts, Superset's Alpha role) or
`code-vitals[-dev]-admins` (Admin), granted in Authentik. Superset reads
code-vitals only as `code_vitals_reader`. The image (`superset/Dockerfile`) is
Apache Superset 6.1.0 plus the Postgres driver, authlib and
`superset/superset_config.py`.

The **code-vitals dashboard** (`/superset/dashboard/code-vitals/`) is code:
`superset/dashboard/` is Superset's import/export bundle (an export zip,
unzipped — `metadata.yaml`, `databases/`, `datasets/`, `charts/`,
`dashboards/`), and every deploy imports it over whatever is there
(`superset/code_vitals_dashboard.py`), so a deleted or edited dashboard comes
back on the next deploy, and a dataset, chart or dashboard dropped from the
bundle is deleted from Superset (one still used by a chart made in Superset is
kept and reported). To change it, edit the YAML (or build a copy in
Superset, export it and bring the YAML back) — never the `sqlalchemy_uri` in
`databases/code-vitals.yaml`, which stays masked: the deploy never imports the
database file, and the connection's URI is set by `set-database-uri`. The
datasets read only the reader's views; `tests/test_superset_dashboard.py`
checks that, the references, the filters and the colours, and
`tests/test_superset_datasets.py` runs the datasets' SQL as the reader.
A chart with an x-axis queries a row per x-value and group, counted over
every measure's groups, and Superset cuts a result off at its row limit
without an error. The rows are counted, and a chart past 80% of its limit
fails the check, naming it, in two places: each deploy's smoke
(`code_vitals_dashboard --check`, card #552, in Superset, reporting the
closest chart), and every `collect` — every measured repo's plugin step —
once its run is recorded (card #553, § Measuring a repo), since the rows grow
with every measured repo's commits and those never deploy code-vitals. The
collector reads no Superset: `src/code_vitals/chart_rows.toml` is its copy of
each such chart's count and limit (Superset's defaults, which
`superset_config.py` sets from `code_vitals_dashboard`), rendered from the
bundle and never edited by hand. A change to a chart or dataset re-renders
it in the same PR, or `tests/test_row_limits.py` fails:
`uv run python superset/code_vitals_dashboard.py --row-limits superset/dashboard > src/code_vitals/chart_rows.toml`.
The import itself is tested against the real Superset in the image before the push
pipeline publishes it (`superset/dashboard_import_test.py`, run by
`scripts/check-superset-import.sh`): the connection keeps its URI and gets the
bundle's UUID, a re-run changes nothing, the dashboard's charts are replaced
rather than merged, a failing import changes nothing, and what the bundle
dropped is deleted unless something made in Superset uses it, and the by-repo
size and complexity charts query each repo's totals through Superset. Locally, after
building both images:
`./scripts/with-test-postgres.sh ./scripts/check-superset-import.sh <superset-image> <collector-image>`.

| Dataset | What |
| --- | --- |
| `commit_snapshot` | snapshot measures at every trunk commit time (any repo's): each repo's last measured commit at or before it, carried forward, so a repo's series steps only at its own commits and totals never dip. Plot it with **no time grain** — a grain would sum several commits' states |
| `iteration_snapshot` | snapshot measures at each iteration's last commit |
| `current_measurement` | the view, for flow measures (churn): a bar per commit, or summed per iteration |
| `hotspots` | `current_function_complexity` plus the week and a commit label |
| `freshness` | the view: each repo's newest recorded commit, its age and the last run |

Ratios are Superset metrics (complexity per 1,000 lines, average complexity
per function, test share of lines). Every over-time chart has a point per
commit at its commit time (no time grain); snapshots are drawn as steps.
Size (lines) and total complexity are each drawn twice, side by side: by area
(stacked, over the repos selected) and by repo (a line per repo, over the
areas selected). A third, Size by language, stacks tokei's code lines by
language (the `language` column: the facet of `lines_of_code`), over the repos
and areas selected; it needs no new measure, so no repo is re-measured.
Filters: Repo, Area, Commit time (a time range on `committed_at`) and Iteration
apply to every chart whose dataset has the column, except Area on the test
share (a ratio across areas); Commit picks the moment of the Hotspots table
(newest first), which the Commit time range leaves alone. The **Freshness** table, one
row per repo, is the pipeline's health check (no alerts, by decision). Colours
come from the dataviz reference palette (`codeVitals` in
`superset_config.py`), one fixed slot per repo and per area.

## Deploying

A Woodpecker *Deploy* of a commit, with target `dev` (any branch) or `prod`
(`main` only), promotes the image its push already published and never
rebuilds. Each dev deploy starts from a fresh copy of prod. After migrating,
it collects and checks every repo (§ Collecting), so a bumped measure version
backfills in dev from the branch and in prod on release. A prod deploy moves
`code-vitals-plugin:stable` — what the measured repos' plugin steps run — and
`code-vitals-collector:stable` last, once its checks passed. See AGENTS.md
§ Environments and promotion.

## License

[PolyForm Noncommercial 1.0.0](LICENSE) — see [LICENSE-TIER.md](LICENSE-TIER.md).
