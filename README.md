# podpack demo

A [podpack](https://github.com/holdenweb/podpack) site whose only job is to be a
worked example: it installs [podpack-notes](https://github.com/holdenweb/podpack-notes)
and [podpack-lablog](https://github.com/holdenweb/podpack-lablog), each published
from its own repository, which is the one thing podpack's repository cannot
demonstrate. podpack is a framework and installs no app; installing apps is what
a *site* is for.

It was built by following podpack's `creating-a-site.md` step by step rather
than by copying podpack — so if the guide stops working, this stops building,
which is the point.

```bash
./scripts/prepare-host-dirs.sh && ./scripts/up.sh
```

Then <http://localhost:8459/> — the site, with `/notes/` wearing its chrome.
`/lablog/` answers only holders of the `lablog` role, and 404s everyone else
who is signed in.
Ports are 8459 and 5434, clear of podpack's own lab on 8458/5433, so both can
run at once.

## What is worth looking at

| | |
| --- | --- |
| `pyproject.toml` | the apps from PyPI, the framework from git. An app does not pull in its framework, so a site names both. |
| `config/app.toml` | `apps = ["podpack_notes", "podpack_lablog"]` — import names — and `[apps.notes]`, `[apps.lablog]`, keyed by each app's own name |
| `docs/installing-podpack-lablog.md` | a log of adding the second app by its README, step by step, with what each step printed |
| `src/podpack_demo/templates/base.html` | the site's chrome, which the installed app extends without knowing whose it is |
| `alembic/versions/` | this site's own history. The migrations creating the notes and lablog tables were **generated here**, not copied: a migration history belongs to the site, not to the app. |

Local development, without containers, is in podpack's `creating-a-site.md`.
The one trap worth repeating: use an **absolute** SQLite path, because
Flask-SQLAlchemy resolves a relative one against the instance folder while
alembic resolves it against the working directory, and migrations then appear to
succeed against a different file from the one the site reads.
