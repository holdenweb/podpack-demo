# Installing podpack-lablog on podpack-demo

A log of adding [podpack-lablog](https://github.com/holdenweb/podpack-lablog)
0.1.0 to this site by following its README's *Installing it into a site*
section, kept as the work was done. Each step gives what was run, what came
back (trimmed), and what it showed. Times are GMT.

The aim is to exercise lablog's install instructions on a real site, its
container build included, before the same install on holdenweb.com.

## 0. Starting state — 2026-11-19 18:25

| | |
| --- | --- |
| podpack-demo | `7b2480f`, clean; podpack 0.10.1 from its git tag `r0.10.1`, podpack-notes 0.1.4 from PyPI |
| podpack-lablog | 0.1.0 on PyPI, uploaded 18:20 by the publish workflow from tag `r0.1.0` = `b594bba` |
| substrate | recorded at podpack 0.9.5; `podpack substrate status` reports `compose.yaml  update available` against 0.10.1. Not taken here: unrelated to the app, and a change of its own |

```bash
curl -s https://pypi.org/pypi/podpack-lablog/json
```

```
0.1.0 ['0.1.0']
podpack_lablog-0.1.0-py3-none-any.whl 2026-11-19T18:20:21Z
podpack_lablog-0.1.0.tar.gz           2026-11-19T18:20:22Z
```

lablog's `src/` is unchanged between the 0.1.0 commit `333cc3a` and the tag, so
what was tested in that repository is what was published.

One discrepancy noticed in passing: this site's README says PostgreSQL is on
port 5434, but `.env` sets `POSTGRES_HOST_PORT=5435`. Since podpack made the
port opt-in (the `postgres-port` profile), nothing is published on either
until asked for.

## 1. Baseline: the site as it stands — 19:23

So that anything that breaks later can be blamed on lablog, the site was
brought up before anything changed, with the command the README gives:

```bash
./scripts/prepare-host-dirs.sh && ./scripts/up.sh
```

```
building from 7b2480f
...
Container podpack-demo-migrate-1  Exited
Container podpack-demo-web-1  Started
```

The image and containers dated from 18:29, an earlier build of the same tree.
This rebuild produced an identical image, so compose left them running.

```bash
podman compose exec -T web alembic current
```

```
3c0fc7fe78f7 (head)
```

`/healthz` gives `{"database":"ok","status":"ok"}`, `/` gives 200, and
`/notes/` gives 302 to `/login?next=/notes/`.

The database, read with `psql` as the superuser (note `set search_path = app`
first: the bootstrap puts the site's tables in schema `app`, and `role`, `user`
and `notes` are "not found" without it):

```
role: admin
user: steve@holdenweb.com active=true roles=admin
notes rows: 10
table: alembic_version, notes, role, roles_users, user
```

## 2. Add the distribution (README step 1) — 19:27

```bash
uv add podpack-lablog
```

```
Resolved 38 packages in 739ms
 + markdown-it-py==4.3.0
 + mdurl==0.1.2
 + podpack-lablog==0.1.0
```

`pyproject.toml` gains `"podpack-lablog>=0.1.0"`. No source entry is needed,
because PyPI is where uv looks when none is named. `uv.lock` gains 39 lines and
loses none, so no package already locked has moved (podpack is still the
`r0.10.1` tag at `cd4481e`). The locked wheel's sha256 begins `e7c03b41...`,
the same digest PyPI reports for the file the publish workflow uploaded.

## 3. Enable it (README step 2) — 19:27

In `config/app.toml`:

```toml
apps = ["podpack_notes", "podpack_lablog"]

[apps.lablog]
timezone = "Europe/London"
```

`render.py` and `models.py` confirm that times are stored as UTC and only
converted for display. One thing to watch at the container build:
`ZoneInfo("Europe/London")` needs zone data on the image, and lablog does not
depend on the `tzdata` package.

## 4. Generate the schema (README step 3) — 19:27

This follows podpack's rule (ADR-0011): generate on the host against the engine
the site deploys on, with the full app list enabled. Here that means the
containerised PostgreSQL, reached through the opt-in port:

```bash
podman compose --profile postgres-port up -d postgres-port
```

```
5432/tcp -> 127.0.0.1:5435
```

The site's URI in `secrets.env` names `postgres:5432`, which only works inside
the compose network. For the host, the subshell below rewrites it to the
published port without ever displaying it:

```bash
(
  set -a; . ./secrets.env; set +a
  export SQLALCHEMY_DATABASE_URI="${SQLALCHEMY_DATABASE_URI/@postgres:5432\//@127.0.0.1:5435/}"
  export PODPACK_CONFIG=config/app.toml
  uv run --frozen alembic revision --autogenerate -m "lablog app schema"
)
```

```
Detected added table 'lablog_project'
Detected added table 'lablog_experiment'
Detected added table 'lablog_entry'
Detected sequence named 'user_id_seq' ... assuming SERIAL and omitting
Detected sequence named 'role_id_seq' ... assuming SERIAL and omitting
Detected sequence named 'notes_id_seq' ... assuming SERIAL and omitting
Generating alembic/versions/3afbadc24704_lablog_app_schema.py ...  done
```

The README asks for a check that the revision creates only `lablog_*` tables
and drops nothing. Read in full, `3afbadc24704` (revises `3c0fc7fe78f7`) does
three `create_table` calls and nothing else. Every foreign key is `RESTRICT`,
to `user.id` or between lablog's own tables, and `downgrade()` drops only
those three tables. The three "sequence" lines are alembic's normal note about
existing SERIAL columns, not proposed changes. Nothing was edited by hand.

## 5. Rebuild and migrate — 19:28

`uv add` puts the distribution in the lock, not in the image, so the image has
to be rebuilt. The suite's `migrate` service applies the history before `web`
starts:

```bash
./scripts/up.sh
```

```
building from 7b2480f-dirty
[1/2] STEP 7/10: RUN uv sync --frozen --no-install-project --no-dev
 + podpack-lablog==0.1.0
...
migrate-1  | Running upgrade 3c0fc7fe78f7 -> 3afbadc24704, lablog app schema
web-1      | Listening at: http://0.0.0.0:8000 (1)
```

(`-dirty` because the changes were not yet committed, which is expected at
this stage.)

The site booted with `timezone = "Europe/London"`, so the zone resolved. Where
the data comes from:

```bash
podman compose exec -T web python -c "..."
```

```
tzdata pkg: False
system zoneinfo: True
Europe/London
```

It comes from Debian's `tzdata`, which `python:3.12-slim` carries, not from a
Python package. That suffices here. A site built on an image without
`/usr/share/zoneinfo` would refuse to boot with any zone but UTC; see
*Findings*.

With nobody signed in, every lablog route sends the visitor to log in:

```
/lablog/     302 -> /login?next=/lablog/
/lablog/new  302 -> /login?next=/lablog/new
```

## 6. Create the role and grant it (README step 4) — 19:29

Inside the container, where the site's own configuration and database are:

```bash
podman compose exec -T web flask --app podpack_demo roles create lablog
```

```
Role "lablog" created successfully.
```

The README warns that a second `roles create` prints success and then fails.
Run again to see it happen:

```
Role "lablog" created successfully.
psycopg2.errors.UniqueViolation: duplicate key value violates unique constraint "role_name_key"
```

That is exactly as described, with exit status 1. The role is there either way.

```bash
podman compose exec -T web flask --app podpack_demo roles add steve@holdenweb.com lablog
```

```
Role "lablog" added to user "steve@holdenweb.com" successfully.
```

The checks below needed callers that could be signed in without anyone's real
password, so two accounts were made for them:
`test-lablog-holder@holdenweb.com`, which holds `lablog`, and
`test-lablog-stranger@holdenweb.com`, which holds nothing. Their generated
`test-` passwords are in `scratch/lablog-test-users.env` (gitignored, mode 600)
and were fed to `users create` on stdin, never on a command line.
flask-security refuses `example.com` as undeliverable, which is why the
addresses are on a real domain. Sending them mail would need a flow this site
does not enable.

## 7. Verify by driving it — 19:31

`scratch/verify_lablog.py` drives the running site over HTTP using only the
standard library. It signs in through `/login` with the CSRF token from the
form, never follows a redirect (so every 302 and its target is visible), and
prints PASS or FAIL for each check. Final run, against a fresh project:

```bash
python3 -I scratch/verify_lablog.py scratch/lablog-test-users.env "--name=Install checks, second run"
```

```
-- anonymous
PASS  anonymous GET /lablog/  [302 -> /login?next=/lablog/]
PASS  anonymous GET /lablog/new  [302 -> /login?next=/lablog/new]
PASS  anonymous GET /lablog/install-checks-second-run/  [302 -> /login?next=...]
-- holder (has the lablog role)
PASS  sign in as test-lablog-holder@holdenweb.com  [302 -> /]
PASS  GET /lablog/  [200]
PASS  GET /lablog/no-such-project/  [404]
PASS  POST /lablog/new  [302 -> /lablog/install-checks-second-run/]
PASS  start experiment 1  [302 -> .../experiments/1]
PASS  revise expectation before any entry (allowed)  [302 -> .../experiments/1]
PASS  conclude with no entries (refused)  [409]
PASS    ...with the reason on the page
PASS  record an observation  [302 -> .../experiments/1#entry-3]
PASS  revise expectation after an entry (refused)  [409]
PASS    ...with the reason on the page
PASS  record a Claude-output correction of entry 1  [302 -> .../experiments/1#entry-4]
PASS  entries link both ways (corrects / corrected by)
PASS  raw HTML shown as text, not run
PASS  javascript: link not made live
PASS  times shown in Europe/London (GMT in November)  [2026-11-19 19:32 GMT]
PASS  conclude after an entry  [302 -> .../experiments/1]
PASS  record an entry after the conclusion (refused)  [409]
PASS    ...with the reason on the page
PASS  GET the project's full log  [200]
-- stranger (signed in, without the role)
PASS  sign in as test-lablog-stranger@holdenweb.com  [302 -> /]
PASS  stranger GET /lablog/  [404]
PASS  stranger GET /lablog/new  [404]
PASS  stranger GET /lablog/install-checks-second-run/  [404]
PASS  stranger GET /lablog/install-checks-second-run/experiments/1  [404]
PASS  stranger GET /lablog/no-such-project/  [404]
PASS  stranger POST an entry  [404]
PASS  stranger GET /_status  [404]
exit 0
```

The first run (19:31, project "Installing lablog on the demo") failed on two
checks, and both failures were the script's fault. After a new entry, lablog
redirects to that entry's anchor (`.../experiments/1#entry-1`), and the check
had expected the URL without it. The check now compares the URL without the
fragment and still prints it. Project names are unique, so the re-run needed a
project of its own.

**Proving the gate can fail.** The stranger's 404s mean something only if
granting the role changes them. With `lablog` granted to the stranger, the same
checks:

```
FAIL  stranger GET /lablog/  [200]
FAIL  stranger GET /lablog/new  [200]
FAIL  stranger GET /lablog/install-checks-second-run/  [200]
FAIL  stranger GET /lablog/install-checks-second-run/experiments/1  [200]
PASS  stranger GET /lablog/no-such-project/  [404]
FAIL  stranger POST an entry  [409]
PASS  stranger GET /_status  [404]
```

With the role removed again, all PASS. (The 409 is the record rules turning
down an entry on a concluded experiment before the bogus CSRF token was looked
at, which is the order of judgement `views.py` documents.)

**`/_status`.** The holder was given `admin` for the duration of one run and
had it removed straight after. `apps.lablog` read:

```json
{"backs_up": {"data": false, "excludes": [], "extra": [], "reseedable": false},
 "data_dir": "/var/lib/podpack/apps/lablog", "data_dir_writable": true,
 "defines_tables": ["lablog_entry", "lablog_experiment", "lablog_project"],
 "installed_from": "podpack_lablog",
 "log_dir": "/var/log/podpack/apps/lablog", "log_dir_writable": true,
 "needs_tables": ["role", "roles_users", "user"],
 "reported": {"holders": 2, "role": "lablog", "role_exists": true},
 "site_content": [], "url_prefix": "/lablog"}
```

`holders: 2` is the account in step 6 plus the test holder. `backs_up.data:
false` matches the README's claim that a PostgreSQL dump is the whole backup.

**Schema and models agree**, from the host:

```bash
uv run --frozen alembic check
```

```
No new upgrade operations detected.
```

Then the database port was closed again:

```bash
podman compose --profile postgres-port rm -sf postgres-port
```

## 8. Where it was left — 19:33

```
user: steve@holdenweb.com                roles=admin,lablog
user: test-lablog-holder@holdenweb.com   roles=lablog
user: test-lablog-stranger@holdenweb.com roles=
project: installing-lablog-on-the-demo   experiments=1
project: install-checks-second-run       experiments=1
entries: 4
```

The two projects are the verification runs' records, each a concluded
experiment. They are harmless on a lab site, and can be kept as an example of
what the log looks like.

## Findings

1. **lablog's install section worked as written**, all four steps, on a
   container site. Its warning about `roles create` failing on a second run is
   exact.
2. **Zone data is borrowed from the base image.** lablog resolves
   `[apps.lablog] timezone` with `zoneinfo`, which reads the system's zone
   files. podpack's image has them because Debian's slim image ships
   `tzdata`. On an image or host without them, any zone but `UTC` stops the
   site booting, with lablog's own message. Depending on the `tzdata` PyPI
   package is the remedy the `zoneinfo` documentation gives, and would make the
   app self-sufficient. Not changed here: it belongs to a lablog release.
3. **Generating the revision on a container site** needs the opt-in database
   port and a host-side URI (step 4). lablog's README says "run the site's
   usual autogenerate", which is right for an app to say. podpack's README
   gives the recipe under *Generating* a revision. Step 4 differs only in
   deriving the URI from `secrets.env` inside a subshell, so the password is
   never typed or shown.
4. **This site's README says PostgreSQL is on 5434**, but `.env` says 5435.
   Not changed here.
