# Resolving Duplicate WSD Queues and Shifting Default Printers on Windows

After replacing a router, updating firmware, or renewing a DHCP lease, Windows 10 and Windows 11 often end up with two queues for the same physical printer (for example `Office Printer` and `Office Printer (Copy 1)`). When the default flag stays bound to the stale Web Services for Devices (WSD) queue, print jobs pile up as **Offline** even though the printer responds normally on the LAN.

## 1. Audit Registered Queues and Port Types

Run [Get-Printer](https://learn.microsoft.com/en-us/powershell/module/printmanagement/get-printer) in PowerShell to inspect every installed queue alongside its port binding and current printer status:

```powershell
Get-Printer | Sort-Object Name | Format-Table Name, PortName, PrinterStatus, Shared -AutoSize
```

Example output showing an orphaned WSD queue alongside an active TCP/IP queue:

```text
Name                     PortName                                 PrinterStatus Shared
----                     --------                                 ------------- ------
Office LaserJet          WSD-9c2a4f10-3b1e-4d89-9a00-001122334455 Offline       False
Office LaserJet (Copy 1) IP_192.168.1.85                          Normal        False
```

WSD ports track printers through dynamic UUID discovery rather than a fixed IPv4 address. Whenever multicast discovery hiccups or a router hands out a new DHCP lease, Windows can lose contact with the original WSD binding and leave the default pointing at an offline queue.

## 2. Check the Active Default Registry Entry

Windows stores the current user's active default printer inside `HKEY_CURRENT_USER\Software\Microsoft\Windows NT\CurrentVersion\Windows` under the `Device` value (separate from remote-session redirection under `SessionDefaultDevices` on RDS, AVD, or Citrix hosts):

```powershell
reg query "HKCU\Software\Microsoft\Windows NT\CurrentVersion\Windows" /v Device
```

If the returned string still names the offline `WSD-...` queue, jobs printed from desktop apps continue routing into the dead queue until you remove it and bind a stable port.

## 3. Replace WSD With a Reserved Standard TCP/IP Port

1. **Reserve the printer's IP on your router:** Find the printer's MAC address on its network status sheet and create a static DHCP reservation (for example `192.168.1.85`) inside your router's LAN settings so future reboots keep the same IPv4 address.
2. **Create a matching Standard TCP/IP port** using [Add-PrinterPort](https://learn.microsoft.com/en-us/powershell/module/printmanagement/add-printerport) from an elevated PowerShell window (skip if `IP_192.168.1.85` already exists):

```powershell
Add-PrinterPort -Name "IP_192.168.1.85" -PrinterHostAddress "192.168.1.85"
```

3. **Move the live queue onto that port or remove the stale duplicate:** Point the working queue to `IP_192.168.1.85`, then delete the orphaned offline copy (`Remove-Printer -Name "Office LaserJet"`).

## 4. Quick Triage Table

| Symptom | Cause | Action |
| --- | --- | --- |
| Original queue shows `Offline` after router reboot | Dynamic WSD port lost UUID match | Reserve printer IP on router and bind a Standard TCP/IP port |
| Duplicate `(Copy 1)` queue appears automatically | Windows re-discovered the printer on a new protocol | Remove the dead `WSD-` duplicate after confirming test print works |
| Default resets inside RDS / AVD / Citrix sessions | Virtual agent rewrites `SessionDefaultDevices` | Check session printer redirection policy rather than local ports |

Once only the healthy queue remains on the reserved IP port, use the Settings menu [steps to choose a default printer in Windows](https://routeripguide.com/howto/set-default-printer-windows) to lock it as your active default.
