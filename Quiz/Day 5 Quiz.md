# Day 5 — Linux Networking: Quiz

**Suggested time:** 35–45 minutes | **Total:** 25 questions

## Section A — Concepts

1. What is an IP address?
2. State one difference between IPv4 and IPv6.
3. List the three private IPv4 ranges.
4. What does a default gateway do?
5. What is DNS used for?
6. What is `/etc/hosts` used for?
7. Explain one difference between TCP and UDP.
8. What does a port number identify?
9. Give the default ports for SSH, DNS, HTTP, and HTTPS.
10. What is the difference between a timeout and connection refused?

## Section B — Commands

11. Display IP addresses assigned to network interfaces.
12. Display the routing table.
13. Test reachability to `example.com`.
14. Request HTTP response headers from `https://example.com`.
15. Resolve `example.com` using the system name-service lookup.
16. Show listening TCP and UDP sockets.
17. Identify the process listening on TCP port 8080.
18. Connect to a remote server using SSH.
19. Copy a local file to a remote server using SCP.
20. Check whether a hostname resolves to an IP address.

## Section C — Troubleshooting

21. A server responds by IP but not by hostname. What do you investigate?
22. An application works on localhost but not from another computer. Give likely causes.
23. A connection to port 22 times out. What do you check?
24. A connection to port 8080 is refused. What do you check?
25. Why might ping fail even when a website is accessible?

## Answer Key

1. A logical address identifying an interface on an IP network.
2. IPv4 uses 32-bit addresses; IPv6 uses 128-bit addresses.
3. `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`.
4. Forwards traffic to destinations outside the local network.
5. Resolves domain names to IP addresses and provides other DNS records.
6. Provides local static hostname-to-address mappings.
7. TCP is connection-oriented and reliable; UDP is connectionless and does not guarantee delivery.
8. A service/application endpoint on a host.
9. SSH 22, DNS 53, HTTP 80, HTTPS 443.
10. Timeout means no timely response; refused means the connection was actively rejected or no service accepted it.
11. `ip addr`
12. `ip route`
13. `ping -c 4 example.com`
14. `curl -I https://example.com`
15. `getent hosts example.com`
16. `ss -tuln`
17. `sudo ss -ltnp 'sport = :8080'`
18. `ssh username@server_ip`
19. `scp ./file.txt username@server_ip:/remote/path/`
20. `getent hosts hostname`
21. Check spelling, DNS resolver configuration, `/etc/hosts`, and DNS reachability.
22. Check whether the app binds only to `127.0.0.1`, its port, host firewall, cloud rules, and routing.
23. Check host reachability, SSH service, firewall/security rules, routing, and whether port 22 is listening.
24. Check whether the application is running/listening on 8080 and inspect firewall rules.
25. ICMP may be blocked while TCP/HTTPS is allowed.

## Practical Evaluation

In your Ubuntu/WSL lab:
- Run `ip addr` and identify the active interface and IP.
- Run `ip route` and identify the default route.
- Run `getent hosts example.com`.
- Run `curl -I https://example.com`.
- Run `ss -tuln` and identify listening ports.
- If you have a second machine or VM, practise SSH connectivity. Do not expose SSH publicly for this exercise.
