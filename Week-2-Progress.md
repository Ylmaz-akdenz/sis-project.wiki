# Week 2 Progress

**Dates:** 02/12/2026 - 09/12/2026

**Milestone:** Week 2 - Docker & Bash (all issues closed)

## Done
- `scripts/lib.sh` with shared helpers and `.env.example` with all configuration.
- `start.sh`: create network and volume, start PostgreSQL (`postgres:latest`), wait for readiness with `pg_isready`, build the app image, start `sis-app` and check connectivity with `sis-db`. Can be executed multiple times without any problems. (#14, #16, #18)
- `stop.sh`: remove containers and network but not the volume. (#19)
- `status.sh`: display containers, network and volume in a table. (#15)
- `./sis`: run the CLI in `sis-app` via `docker exec`. (#18)
- `push.sh`: build the image for amd64 and arm64 and push tags `v0.1` and `latest` to Docker Hub. (#21)
- GitHub Actions CI with a shellcheck job and a build job. (#20)

## Tests I ran
- `start.sh` and `stop.sh` two times in a row, no errors.
- Wrote a row, ran stop and start, the row was still there.
- Made a mistake in `DB_HOST` deliberately: `start.sh` failed, removed partially started `sis-app` but left `sis-db`.
- Downloaded the image from Docker Hub and ran `sis --version`.

## Problems and how they were resolved
- PostgreSQL 18+ changed its data directory, therefore mounting the volume to `/var/lib/postgresql`. (#17)
- `pg_isready` responded "ready" during the very first init. `-h 127.0.0.1` (TCP) solved the problem.
- Docker Desktop assigns a new image ID to every build, thus comparing image IDs did not work. `sis-app` contains no data, so it is recreated on every start.
- After a reboot there were complaints in the database log about the database not being properly shut down. `stop.sh` now shuts down `sis-db` properly using `docker stop -t 30`.

## Next week (Week 3)
- libpqxx, connecting to the database and `sis init`
- adding / listing / updating / deleting with validations, transactions and logging
- unit and integration tests in CI
- `reset.sh`, README / INSTALL / MANUAL, v1.0 release