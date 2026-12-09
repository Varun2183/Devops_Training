# Day 5 — Linux Networking Fundamentals

## 1. Networking and IP Addresses

A network allows devices to exchange data. An **IP address** identifies a network interface.

- **IPv4:** 32-bit address, e.g. `192.168.1.10`.
- **IPv6:** 128-bit address, e.g. `2001:db8::10`.
- **Public IP:** globally routable on the internet.
- **Private IP:** used within private networks.

### Private IPv4 ranges

- `10.0.0.0/8`
- `172.16.0.0/12`
- `192.168.0.0/16`

## 2. Subnets, CIDR and Default Gateway

A subnet mask separates the network portion of an IPv4 address from the host portion. CIDR notation expresses the network prefix length, for example `192.168.1.0/24`.

A **default gateway** is the router used to reach destinations outside the local network.

```bash
ip addr
ip route
```

## 3. DNS and Hostname Resolution

**DNS** translates domain names into IP addresses and provides other records. `/etc/hosts` stores local static hostname mappings.

```bash
getent hosts example.com
getent ahosts example.com
cat /etc/resolv.conf
cat /etc/hosts
```

`getent` checks name resolution through the system's configured lookup path.

## 4. TCP, UDP and Ports

- **TCP:** connection-oriented, reliable, ordered delivery.
- **UDP:** connectionless; does not guarantee delivery or ordering.
- **Port:** identifies an application/service endpoint on a host.

| Service | Default port | Transport |
|---|---:|---|
| SSH | 22 | TCP |
| DNS | 53 | UDP and TCP |
| HTTP | 80 | TCP |
| HTTPS | 443 | TCP |

## 5. Essential Network Commands

### Reachability and HTTP

```bash
ping -c 4 example.com
curl https://example.com
curl -I https://example.com
curl -v https://example.com
```

`ping` uses ICMP; a failed ping does not prove a website is unavailable. `curl -I` requests response headers, while `curl -v` shows connection details.

### Interfaces and routes

```bash
ip addr
ip route
```

### Listening sockets and ports

```bash
ss -tuln
sudo ss -tulnp
sudo ss -ltnp 'sport = :8080'
```

- `-t`: TCP
- `-u`: UDP
- `-l`: listening sockets
- `-n`: numeric addresses and ports
- `-p`: process details (may require elevated privileges)

## 6. SSH — Secure Remote Access

SSH provides encrypted remote terminal access.

```bash
ssh username@server_ip
ssh-keygen -t ed25519
ssh-copy-id username@server_ip
```

Key-based authentication avoids repeatedly using a reusable account password. Protect the private key and use a passphrase. `ssh-copy-id` requires authorized access and may not be installed by default.

## 7. SCP — Secure File Copy

SCP transfers files over SSH.

```bash
scp ./file.txt username@server_ip:/remote/path/
scp username@server_ip:/remote/path/file.txt ./
```

Only connect to systems and accounts you are authorized to use.

## 8. Network Troubleshooting

### Hostname fails but IP works
1. Check spelling.
2. Run `getent hosts hostname`.
3. Inspect `/etc/resolv.conf` and `/etc/hosts`.
4. Check resolver reachability and DNS configuration.

### Application works locally but not remotely
1. Check whether it listens only on `127.0.0.1`.
2. Inspect sockets with `ss -tulnp`.
3. Confirm the correct port and bind address.
4. Check host firewall and cloud security rules.
5. Verify routing and client connectivity.

### Timeout versus refused
- **Timed out:** no timely response; possible filtering, routing issue, unreachable host, or unresponsive service.
- **Connection refused:** the host responded but rejected the connection, commonly because no service is listening or a firewall actively rejected it.

## 9. Practical Lab

Run in your Ubuntu/WSL environment:

```bash
ip addr
ip route
getent hosts example.com
ping -c 4 example.com
curl -I https://example.com
ss -tuln
```

Record your active interface/IP, default route, resolved IP for `example.com`, HTTP response status, and listening ports. If you have a second Linux machine or VM, practise SSH and SCP between the systems.

## 10. WSL Notes

WSL networking is virtualized and may differ from physical Linux networking. Interface names, IP addresses, DNS settings, and Windows-to-WSL connectivity depend on WSL version and configuration. Inspect your environment rather than assuming a fixed interface name or IP.
