# Coworking space network and servers

> Part of my portfolio: [ilangav.github.io](https://ilangav.github.io/projects/coworking-network.html)

Network architecture for a 100 m² coworking space in central Montpellier, then a working development environment on virtual machines (web server, database server, client). Second-semester project at IUT Montpellier-Sète (SAÉ S2.03, *Installing a networked web development environment*, May–June 2026).

## The brief

- About twenty fixed workstations, plus coworkers who bring their own laptop and must get online **without changing any setting** on their machine.
- Centralised services: a database, static and dynamic web servers, secure file transfer and e-mail.
- Protection against power cuts for everything on the critical data path.

## Architecture

![Network topology](docs/topology.png)

A hierarchical topology: the ISP router (firewall, NAT, DHCP) feeds a core Gigabit switch, which feeds four access switches, one per zone. Each zone has its own /24 subnet so traffic types are separated and easier to secure and troubleshoot.

| Zone | Subnet | Gateway | Addressing |
| --- | --- | --- | --- |
| Servers | 192.168.10.0/24 | 192.168.10.254 | Static (e.g. `.1` database, `.2` web) |
| Wi-Fi | 192.168.20.0/24 | 192.168.20.254 | Dynamic (DHCP) |
| Workstations | 192.168.30.0/24 | 192.168.30.254 | DHCP or static |
| Peripherals | 192.168.40.0/24 | 192.168.40.254 | Static reservations |

Public address: one fixed IP (79.125.12.46) shared by all private hosts through NAT/PAT.

The diagram comes from our design document, with its labels translated; the draw.io source is in [`docs/topology.drawio`](docs/topology.drawio).

### Addressing plan per device

| Device | Fixed IP | Notes |
| --- | --- | --- |
| ISP box / router (pfSense) | 192.168.10.254 (LAN), 79.125.12.46 (WAN) | Default gateway of the network, NAT to the public IP |
| Core switch (TL-SG1024D) | 192.168.10.10 | Management address |
| Server zone switch | 192.168.10.11 | |
| Wi-Fi zone switch (PoE+) | 192.168.20.10 | Powers the access points over Ethernet |
| Workstation zone switch | 192.168.30.10 | Connects the 20 workstations |
| Peripherals zone switch | 192.168.40.10 | Printers and video conferencing |
| Wi-Fi access points 1 and 2 (EAP670) | 192.168.20.20, 192.168.20.21 | Main coworking area, meeting room |
| Database server (MariaDB) | 192.168.10.1 | Port 3306, reachable only from the web server |
| Web server (Apache + PHP) | 192.168.10.2 | HTTP 80, HTTPS 443 |
| Mail server (Postfix/Dovecot) | 192.168.10.3 | SMTP 25/587, IMAP 143/993 |
| SFTP server (OpenSSH) | 192.168.10.4 | Port 22 |
| DHCP / DNS server (Bind9) | 192.168.10.5 | Address distribution, internal names (`.coworking.local`) |
| Network printers 1 and 2 | 192.168.40.1, 192.168.40.2 | Shared on the network |
| Video conferencing system | 192.168.40.3 | Meeting room |
| Workstations (×20) | 192.168.30.50 – .69 | DHCP reservations, PC-01 to PC-20 |
| Coworkers' laptops (Wi-Fi) | 192.168.20.100 – .199 | Dynamic DHCP, 4-hour lease |

### Equipment

- **Router / firewall**: WAN–LAN interface, NAT, blocks unsolicited inbound traffic, DHCP.
- **Core switch** and **four managed access switches**; the Wi-Fi zone switch supports PoE to power the access points through the network cable.
- **Two Wi-Fi access points** (802.11ac/ax) to cover the room.
- **Server block** (physical or virtualised): database, HTTP, SFTP, SMTP/IMAP, DHCP.
- **UPS** sized for the router, the core switch, the server switch and the servers, so data stays consistent during a power cut.

### Protocols

Ethernet 802.3 and Wi-Fi 802.11 at the link layer; IPv4, TCP (web, file transfer) and UDP (video calls) above; DHCP, NAT/PAT and internal DNS as infrastructure services; HTTP/HTTPS, SMTP/IMAP and SFTP/FTPS for the hosted services.

### "Plug and work" for coworkers

1. **DHCP** hands out address, mask, gateway and DNS server as soon as a cable is plugged in or the Wi-Fi joined.
2. **Internal DNS** so services are reached by name (`intranet.coworking`, `bdd.coworking`) rather than by IP.
3. **Captive portal** on the Wi-Fi to accept the terms of use without configuring keys in the operating system.
4. **mDNS / Bonjour** on the peripherals subnet so laptops discover the shared printers automatically.

## Implementation on virtual machines

We then built a reduced version of the server zone with VirtualBox: Ubuntu virtual machines on a host-only network, one running **Apache with PHP**, one running **MySQL** with a test database, and a client machine. We checked each service from the client: the Apache test page, a remote connection to the database with DBeaver, and a PHP page that reads the database.

The VMs could not reach each other at first: each one only had VirtualBox's default NAT adapter. I added a second adapter on a host-only network to each VM (web server `192.168.56.101`, database `192.168.56.102`). A Wireshark and tcpdump capture of the web server querying MySQL is in the [write-up on my portfolio](https://ilangav.github.io/projects/coworking-network.html#trace-network).

| Apache answering from the web server VM | Remote connection to the MySQL VM |
| --- | --- |
| ![Apache test page](docs/apache-it-works.png) | ![DBeaver connection settings](docs/dbeaver-connection.png) |

## My contribution

Team of four students. We wrote the design document together; I drew the network diagram. We then set up and tested the virtual machines; I connected them on a host-only network so they could reach each other.

## What I learned

- Turning user constraints ("no settings on their laptop") into network services (DHCP, DNS, captive portal).
- Subnetting and an addressing plan that is easy to read and to troubleshoot.
- Installing and connecting Linux servers, and testing a service from another machine instead of trusting the installation.
