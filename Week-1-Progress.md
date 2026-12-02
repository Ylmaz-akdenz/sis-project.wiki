# Week 1 Progress (check-in 02.12)

## Done
- Repository created with README, LICENSE and .gitignore. Main and develop branches are protected and every change goes to PR (#1).
- Dev environment setup: WSL2 with Ubuntu 24.04, Docker Desktop with WSL integration, Git and GitHub CLI (#2).
- Project board created with Backlog, Todo, In Progress, In Review and Done statuses and one milestone per week (#3).
- Pull request template with a self-review checklist and task and bug issue templates added (#4, PR #8).
- Basic start.sh and stop.sh files with set -euo pipefail, an exit trap and main() function. Shellcheck is clean (#5, PR #9).
- Docker Hub account created using my school email.
- Added a minimal C++ CLI (--help, --version), CMake build with C++17 and a multi-stage Dockerfile. The image builds and runs as a non-root user (#6, PR #11).
- Decided how the CLI runs inside Docker: the app container stays up and ./sis uses docker exec (#7).

## Problems
- WSL installation failure with HCS_E_HYPERV_NOT_INSTALLED. Fixed with `bcdedit /set hypervisorlaunchtype auto` and a reboot.
- `docker` reported "permission denied" for docker.sock inside WSL. Fixed by opening a new WSL window after WSL integration was enabled.
- `docker-credential-desktop.exe` not found from WSL. Fixed by resetting `~/.docker/config.json`.

## Next week
- Real start.sh: network, volume, PostgreSQL container, pg_isready wait, application container
- stop.sh, status.sh and .env.example
- First image on Docker Hub (multi-arch)