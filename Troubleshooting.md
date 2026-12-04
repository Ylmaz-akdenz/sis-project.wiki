# Troubleshooting

Troubles that I've faced during setup and work on the project and their solutions.

## WSL install fails with HCS_E_HYPERV_NOT_INSTALLED
Virtual Machine Platform was installed but the hypervisor didn't start.
Solution: In an admin PowerShell type `bcdedit /set hypervisorlaunchtype auto`, then restart (do not shutdown).

## docker: permission denied on /var/run/docker.sock (WSL)
User was added to the docker group by Docker Desktop but the open WSL session couldn't notice it.
Solution: `exit`, then open WSL once again with `wsl -d Ubuntu-24.04`.

## docker-credential-desktop.exe not found (WSL)
`~/.docker/config.json` contained the Windows credential helper which was not found by WSL.
Solution: Backup the file and create a new one with `{}`.

## docker: command not found on macOS after installing Docker Desktop
Terminal window was opened before Docker added itself to PATH.
Solution: Open a new terminal window.

## Committed to develop by mistake
Didn't create the feature branch before the commit and the commit ended up in local develop branch. Pushing failed.
Solution:
1. `git branch feature/<name>` (will preserve the commit in the new branch)
2. `git reset --hard origin/develop` (moves local develop back)
3. `git switch feature/<name>` and then push from there