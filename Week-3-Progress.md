# Week 3 Progress

**Dates:** 10/12/2026 - 15/12/2026

**Milestone:** Week 3 - C++, Tests, Docs

## Done
- `sis ping`: connect to PostgreSQL with libpqxx. (#31)
- `sis init`: create the `students` table. (#32)
- Input validation: id only digits and > 0, names max 50 characters and no digits, email with one `@` and a dot after it. (#33)
- `sis add` and `sis list` with `--key value` options. (#34)
- `sis update` in a transaction with `SELECT ... FOR UPDATE`. (#35)
- `sis delete --id`. (#36)
- Logging to `/var/log/sis/sis.log` in the named volume `sis-app-logs`, and named exit codes: 0 ok, 1 usage, 2 invalid input / duplicate / not found, 3 database. (#37)
- `start.sh` works on a fresh clone: it creates `.env` from `.env.example` and the `students` table on the first run. (#47)
- `reset.sh`: removes containers, network, both volumes and the app images; asks first (or `--yes`). (#40)
- 14 unit tests with GoogleTest, run in the test stage of the Dockerfile. (#38)
- 22 integration checks in `scripts/integration_test.sh` with a temporary network and database; new `tests` job in CI. (#39)
- `README.md`, `INSTALL.md` and `MANUAL.md`. (#41)
- Presentation materials in `docs/presentation/`: demo script, Q&A and slides. (#57)
- v1.0 release: version 1.0.0, `develop` merged into `main` (#59), image `v1.0` and `latest` on Docker Hub, GitHub release `v1.0`. (#42)

## Tests I ran
- `./scripts/test.sh`: 14 unit tests and 22 integration checks passed, exit code 0.
- The whole demo script from a clean state: `start.sh` two times, add / list / update / delete, error cases with the right exit codes, data still there after `stop.sh` and `start.sh`.
- Opened the Docker Hub page in a private browser window without logging in: tags `v1.0` and `latest` are public.

## Problems and how they were resolved
- When I changed the version to 1.0.0, `CMakeLists.txt` still had 0.1.0. I found it with `grep` and fixed it in an extra commit.
- `slides.pdf` was copied from Windows with the execute permission. I fixed it with `chmod 644` before the commit.
- In the release PR the first `tests` run failed: `apt-get` could not download packages inside the Docker build (exit code 100). The unit tests had passed. I re-ran the job without any change and it passed, so it was a temporary network problem.

## Next steps
- Submit the project zip (deadline 18/12/2026).
- Presentation and live demo on 22/12/2026.