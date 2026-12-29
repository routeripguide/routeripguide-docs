# Verifying DHCP Option 3, DNS Option 6, and Interface Metrics for 192.168.1.1

When a browser fails to reach `192.168.1.1` on a multi-homed workstation, dock, or VLAN-segmented home office, assuming the router defaults to `192.168.1.1` wastes time. Inspecting the actual DHCP lease returned to your operating system shows exactly which gateway and DNS resolver the LAN assigned under [RFC 2132](https://datatracker.ietf.org/doc/html/rfc2132).

## 1. Read the Live DHCP Lease (`Option 3` and `Option 6`)

Under RFC 2132, **Option 3** carries the router (default gateway) IPv4 address, **Option 6** carries the DNS servers, and **Option 15** carries the local domain suffix. Compare the lease directly on each OS:

**macOS (Terminal):**

```bash
ipconfig getpacket en0
```

Example output showing a DHCP server advertising `192.168.10.1` instead of `192.168.1.1`:

```text
op = BOOTREPLY
yiaddr = 192.168.10.48
subnet_mask (ip): 255.255.255.0
router (ip_mult): {192.168.10.1}
domain_name_server (ip_mult): {192.168.10.1}
```

**Windows (Command Prompt):**

```powershell
ipconfig /all
```

Look under the active Wi-Fi or Ethernet adapter for **Default Gateway**, **DHCP Server**, and **DNS Servers**. If **DHCP Server** and **Default Gateway** differ, check whether a managed switch, Pi-hole, or secondary router is serving DHCP on the same broadcast domain.

**Linux (`NetworkManager`):**

```bash
nmcli dev show wlan0 | grep -E "IP4\.(ADDRESS|GATEWAY|DNS)"
```

Replace `wlan0` with your active interface name from `ip link`.

## 2. Check Multi-Interface Metric Priority

Dual-NIC desktops (Ethernet plus Wi-Fi) and docked laptops frequently hold two valid [RFC 1918](https://datatracker.ietf.org/doc/html/rfc1918) gateways simultaneously. Traffic leaves via the interface with the **lowest route metric**:

**Windows (PowerShell):**

```powershell
Get-NetIPInterface -AddressFamily IPv4 | Sort-Object InterfaceMetric | Format-Table InterfaceAlias, InterfaceMetric, ConnectionState
```

**Linux:**

```bash
ip route show default
```

If Ethernet connects to an office VLAN (`10.20.0.1`, metric `25`) while Wi-Fi connects to a router you are configuring (`192.168.1.1`, metric `50`), packets bound for a different subnet prefer Ethernet. Disconnect the extra adapter temporarily or plug directly into a LAN port on the target router before running setup.

## 3. Common DHCP Lease Symptoms Mapped to Causes

| Lease Output | Meaning | Action |
| --- | --- | --- |
| `router = 192.168.10.1` or `10.0.0.1` | Router does not use `192.168.1.1` on this LAN | Open the advertised `Option 3` IP instead |
| `169.254.x.x` (APIPA, blank gateway) | Client received no DHCP reply | Check link LED, bad patch cable, or disabled DHCP server |
| `DHCP Server` != `Default Gateway` | Separate DHCP server (e.g., Pi-hole/Windows DHCP) | Verify static route and confirm admin UI lives on the gateway IP |
| Two `default via` lines with same metric | Unpredictable dual-uplink routing | Disable Wi-Fi while configuring over Ethernet |

## 4. Force a Clean Lease Renewal Before Resetting

Always renew the DHCP lease after moving cables or toggling Bridge/AP mode:

- **Windows:** `ipconfig /release` followed by `ipconfig /renew`
- **macOS:** `sudo ipconfig set en0 DHCP` (or **System Settings > Network > Details > TCP/IP > Renew DHCP Lease**)
- **Linux (`NetworkManager`):** `nmcli device reapply wlan0`

If `Option 3` explicitly confirms `192.168.1.1` and the login page loads without accepting credentials, cross-check the sticker and [gateway login and default credentials notes for 192.168.1.1](https://routeripguide.com/ip/192-168-1-1) before performing a hardware reset.
