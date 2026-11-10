# Day 4 — Linux Processes, Services & systemd: Quiz

**Suggested time:** 30–45 minutes | **Total:** 20 questions

## Section A — Concepts
1. Define a Linux process.
2. What do PID and PPID stand for?
3. State one difference between a process and a service.
4. What is the purpose of systemd?
5. Explain the difference between `start` and `enable`.
6. Explain `SIGTERM` versus `SIGKILL`.
7. What does `Ctrl+Z` do to a foreground job?
8. Why is `kill -9` generally a last resort?

## Section B — Commands
9. Display all processes in a detailed format.
10. Show a live, interactive process view.
11. Find processes whose command name contains `nginx`.
12. Send a graceful termination signal to PID `1234`.
13. Forcefully terminate PID `1234` (only when necessary).
14. Run `sleep 300` in the background.
15. List jobs started from the current shell.
16. Follow logs for the `nginx` systemd unit.
17. Check the status of `nginx`.
18. Start `nginx`, then configure it to start at boot.
19. Show recent journal entries for `nginx`.
20. Name three checks you would perform if a service fails to start.

## Answer Key
1. A running instance of a program.
2. Process ID and parent process ID.
3. A process is an executing program; a service is a managed background capability, often controlled by a service manager.
4. It initializes and manages system services and other resources on systems that use it.
5. `start` runs now; `enable` configures automatic startup at boot.
6. `SIGTERM` requests graceful shutdown; `SIGKILL` immediately terminates and cannot be handled.
7. Suspends the foreground job.
8. It prevents graceful cleanup and may leave temporary state/resources.
9. `ps aux` (or `ps -ef`).
10. `top`.
11. `pgrep -a nginx` (or `ps aux | grep nginx`).
12. `kill 1234` (default is SIGTERM).
13. `kill -9 1234`.
14. `sleep 300 &`.
15. `jobs`.
16. `journalctl -u nginx -f`.
17. `systemctl status nginx`.
18. `sudo systemctl start nginx` then `sudo systemctl enable nginx`.
19. `journalctl -u nginx -n 50 --no-pager`.
20. Check service status and journal; verify configuration, dependencies, ports, permissions, and resources.

## Practical Evaluation
In your Ubuntu lab (where systemd is available):
- Install Nginx: `sudo apt update && sudo apt install nginx`
- Check it: `systemctl status nginx`
- Start, stop, and restart it; verify each state.
- Enable it at boot: `sudo systemctl enable nginx`
- Inspect logs: `journalctl -u nginx -n 30 --no-pager`
- Start a background job and manage it with `jobs`, `fg`, and `bg`.

**WSL note:** If `systemctl` says the system was not booted with systemd, check whether systemd is enabled in WSL.
