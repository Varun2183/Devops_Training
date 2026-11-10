# Day 4 — Linux Processes, Services & systemd

## 1. Linux Processes

A **process** is a running instance of a program.

- **PID (Process ID):** unique identifier assigned to a process.
- **PPID (Parent Process ID):** identifier of the process that created it.
- **Foreground process:** runs attached to the terminal and occupies its input.
- **Background process:** runs without holding the terminal foreground.

## 2. Inspect Processes

```bash
ps aux                 # list processes
ps -ef                 # full process listing
top                    # live process/resource view
pgrep -a nginx         # find matching processes
pkill nginx            # terminate matching processes by name
```

## 3. Manage Processes and Jobs

```bash
sleep 300 &             # start a background job
jobs                    # list jobs in this shell
fg %1                  # bring job 1 to foreground
bg %1                   # resume job 1 in background
nohup command &         # run through terminal hangup
```

- `Ctrl+C` sends an interrupt to the foreground process.
- `Ctrl+Z` suspends the foreground job.
- `kill PID` sends **SIGTERM** by default (requests graceful shutdown).
- `kill -9 PID` sends **SIGKILL** (forceful; use only as a last resort).
- `nohup` helps a command continue after terminal hangup. Redirect output when appropriate:
  ```bash
  nohup ./script.sh > script.log 2>&1 &
  ```

## 4. systemd and Services

**systemd** is a system and service manager used by many Linux distributions. It manages services and other units.

A **service** is typically a background application managed by a service manager. A process is the running program itself; a service may supervise or manage one or more processes.

### Common `systemctl` commands

```bash
systemctl status nginx       # inspect service
sudo systemctl start nginx  # start now
sudo systemctl stop nginx   # stop now
sudo systemctl restart nginx
sudo systemctl reload nginx # reload config, if supported
sudo systemctl enable nginx # start automatically at boot
sudo systemctl disable nginx
systemctl is-active nginx
systemctl is-enabled nginx
```

**Remember:**
- `start` changes runtime state now.
- `enable` configures automatic startup at boot.
- `restart` stops and starts the service.
- `reload` asks the service to reload configuration without a full restart, if supported.

## 5. View Service Logs with journalctl

```bash
journalctl -u nginx                 # all available logs for unit
journalctl -u nginx -n 50 --no-pager # last 50 entries
journalctl -u nginx -f              # follow logs live
journalctl --since today            # logs since today
```

## 6. Service Troubleshooting Checklist

When a service fails to start:

1. Check status:
   ```bash
   systemctl status SERVICE
   ```
2. Inspect logs:
   ```bash
   journalctl -u SERVICE -n 100 --no-pager
   ```
3. Validate service/application configuration.
4. Check dependencies and required files.
5. Check port conflicts, permissions, disk space, and memory.
6. Confirm whether the service is active and whether its process exists.

## 7. Practical Lab — Nginx

On Ubuntu where systemd is available:

```bash
sudo apt update
sudo apt install nginx
systemctl status nginx
sudo systemctl start nginx
sudo systemctl stop nginx
sudo systemctl restart nginx
sudo systemctl enable nginx
journalctl -u nginx -n 30 --no-pager
```

Try opening `http://localhost` in your browser after starting Nginx.

## 8. WSL Note

Some WSL Ubuntu installations do not run systemd by default. Check PID 1:

```bash
ps -p 1 -o comm=
```

If `systemctl` reports that the system was not booted with systemd, check your WSL version and configuration. Recent WSL versions support systemd when enabled in `/etc/wsl.conf`; do not assume it is enabled in every installation.

## 9. Safety

Practice process termination and service changes in your own lab. Avoid killing unfamiliar processes or changing system services on a machine you do not control.
