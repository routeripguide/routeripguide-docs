# Why Mesh Nodes Clash Between 10.0.0.1 Gateways and 192.168.1.1 Routers

Adding an aftermarket Wi-Fi mesh kit behind a cable or fiber ISP gateway regularly triggers intermittent packet drops, failing smart-home discovery, and unreachable router admin pages. Most of the confusion starts because ISP gateways commonly run on `10.0.0.0/24`, while consumer mesh systems ship on `192.168.1.0/24` or auto-shift subnets whenever WAN and LAN prefixes overlap.

Separating upstream modem routing from internal Wi-Fi distribution fixes both unreachable consoles and split-LAN device isolation cleanly.

## 1. Check Which Subnet Each Box Owns Before Cabling

Connect a laptop directly to your primary ISP modem/router Ethernet port first and inspect the assigned IPv4 default gateway:

```powershell
ipconfig /all      # Confirm active Default Gateway and DHCP Server (Windows)
tracert -d 1.1.1.1 # Inspect first two private hops for double-NAT subnets
```

- **ISP Modem / Fiber Gateway (`10.0.0.0/24`):** Xfinity, Rogers, Telstra, and several enterprise ONTs hand out `.2–.254` leases from `10.0.0.1`. Sign in at the [10.0.0.1](https://routeripguide.com/ip/10-0-0-1) gateway interface first to check whether **Bridge Mode** or **IP Passthrough** is active before connecting your own mesh node.
- **Aftermarket Primary Mesh / ASUS / Linksys Router (`192.168.1.0/24`):** When keeping the upstream ISP box in pure Bridge Mode, your own mesh base node handles WAN PPPoE or DHCP and runs the single LAN subnet behind its [192.168.1.1 admin login](https://routeripguide.com/ip/192-168-1-1) console.

## 2. Avoid Accidental Double-DHCP on Ethernet Backhaul

When two routers both run active DHCP servers on the same bridged Layer 2 domain, laptops randomly pull leases from the wrong gateway after sleep/wake cycles.

- **Clean Bridge + Mesh Router:** Keep the ISP gateway (`10.0.0.1`) in Bridge Mode with DHCP Off, and let your mesh base (`192.168.1.1`) run DHCP and routing for one unified LAN with zero double-NAT.
- **ISP Router + Mesh AP Mode:** Leave the ISP gateway (`10.0.0.1`) as DHCP master and switch the mesh unit into Access Point Mode (`DHCP Off`) so printers and NAS shares stay visible across one `10.0.0.x` subnet.
- **Routed Double-NAT Isolation:** Keep `10.0.0.1/24` on the upstream WAN link and `192.168.1.1/24` on the mesh LAN when you intentionally want a firewalled guest or lab subnet behind the primary ISP box.

## 3. Lock Static Reservations After Choosing One DHCP Master

Whichever device remains your single DHCP master, limit its dynamic client range (for example `.100–.220` or `10.0.0.50–10.0.0.200`) and create static MAC-to-IP reservations inside the lower range (`.2–.49`) for wired mesh satellites, network printers, and NAS appliances so firmware restarts never shift management addresses unexpectedly.
