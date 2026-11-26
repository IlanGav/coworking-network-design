# Coworking space network and servers

Network architecture for a 100 m² coworking space in central Montpellier, then a working development environment on virtual machines (web server, database server, client). Second-semester project at IUT Montpellier-Sète (SAÉ S2.03, *Installing a networked web development environment*, May–June 2026).

## The brief

- About twenty fixed workstations, plus coworkers who bring their own laptop and must get online **without changing any setting** on their machine.
- Centralised services: a database, static and dynamic web servers, secure file transfer and e-mail.
- Protection against power cuts for everything on the critical data path.

## Architecture

![Network topology](docs/topology.svg)

A hierarchical topology: the ISP router (firewall, NAT, DHCP) feeds a core Gigabit switch, which feeds four access switches, one per zone. Each zone has its own /24 subnet so traffic types are separated and easier to secure and troubleshoot.

| Zone | Subnet | Gateway | Addressing |
| --- | --- | --- | --- |
| Servers | 192.168.10.0/24 | 192.168.10.254 | Static (e.g. `.1` database, `.2` web) |
| Wi-Fi | 192.168.20.0/24 | 192.168.20.254 | Dynamic (DHCP) |
| Workstations | 192.168.30.0/24 | 192.168.30.254 | DHCP or static |
| Peripherals | 192.168.40.0/24 | 192.168.40.254 | Static reservations |

Public address: one fixed IP (79.125.12.46) shared by all private hosts through NAT/PAT.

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

We then built a reduced version of the server zone with VirtualBox: Ubuntu virtual machines on a host-only network, one running **Apache with PHP**, one running **MySQL** with the space's equipment database, and a client machine. We checked each service from the client: the Apache test page, a remote connection to the database with DBeaver, and a PHP page listing the equipment stored in MySQL.

| Apache answering from the web server VM | Remote connection to the MySQL VM |
| --- | --- |
| ![Apache test page](docs/apache-it-works.png) | ![DBeaver connection settings](docs/dbeaver-connection.png) |

## My contribution

Team of four students. We designed the architecture and wrote the design document together, then set up and tested the virtual machines.

## What I learned

- Turning user constraints ("no settings on their laptop") into network services (DHCP, DNS, captive portal).
- Subnetting and an addressing plan that is easy to read and to troubleshoot.
- Installing and connecting Linux servers, and testing a service from another machine instead of trusting the installation.
