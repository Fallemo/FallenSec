FallenSec v1.6 - Firewall and network monitor for Windows
(c) 2026 Fallen - https://github.com/Fallemo/FallenSec
=========================================================

INSTALL
-------
1. Extract the FallenSec folder anywhere (e.g. C:\Programs\FallenSec).
   Keep the files together (FallenSec.exe + dlls + wwwroot).
2. Run FallenSec.exe. Windows asks for administrator rights (UAC);
   they are needed for blocking and for measuring speeds.
3. On first start the DB-IP geolocation database (~60 MB) is
   downloaded, then the map fills in.

Requirements: Windows 10/11 x64, .NET 8 Desktop Runtime, Microsoft Edge
WebView2 (both are already installed on most Windows 11 PCs).

The interface is in English or Romanian: it follows the Windows language
and can be changed in Settings > General > Language.

WHAT IT DOES
------------
- Map: every live connection, with animated arcs from you to each
  destination. Click a point for details and blocking.
- Apps: every program with download/upload speeds, connections,
  countries and an Internet ON/OFF switch. OFF cuts the app off
  instantly (connections that are already open are cut too).
- Connections: process, port, domain, IP, city, country, state, speed.
- Rules: detailed rules per app or for the whole PC, by domain
  (with subdomains), IP/CIDR, country, ports, protocol, direction.
- Folder blocking: every program (.exe) in a folder and its subfolders
  loses internet access (Rules > "Block a folder", or "Block the whole
  folder" from the Apps page). Programs that appear later are blocked
  automatically.
- Internet-only blocking: an app can be cut off the internet while the
  local network (LAN) stays open, for programs that look for their license
  on a server in your network. Switch it per app, or set the default under
  Settings > Blocking.
- History: traffic charts, top apps, countries, destinations, ports,
  event log. History is kept forever (ranges from 1 hour to "All",
  plus a total for every month).
- Panic button: cuts all internet traffic, the LAN keeps working.
- Notification when an app goes online for the first time.

GOOD TO KNOW
------------
- Blocking goes directly through the Windows Filtering Platform (WFP)
  with persistent filters: they stay active after you close FallenSec
  and after a reboot. It works even when Windows Firewall is off, so it
  also runs alongside Bitdefender, ESET, Kaspersky and other firewalls.
- To remove all blocks: delete the rules on the Rules page (or switch
  the apps back ON) BEFORE you delete the app.
- The app is not code-signed, so SmartScreen or your antivirus may warn
  on first run: "More info" > "Run anyway".
- Network requests made by the app itself: the DB-IP database download
  and api.ipify.org (your public IP, for the map). Turn off
  "Detect my location automatically" in Settings to avoid the latter.
  It also asks api.github.com for the latest version (at startup and
  once a day) unless "Check automatically" is off in Settings > Updates.
- Data (rules, settings, history) is stored in C:\ProgramData\FallenSec.
- Updates: Settings > Updates (or the tray menu) checks GitHub, downloads,
  verifies (SHA-256) and installs the new version, then restarts the app.
  The automatic check can be turned off in Settings.

CREDITS
-------
IP Geolocation by DB-IP (https://db-ip.com), CC BY 4.0.
Map: Natural Earth / world-atlas. Charts: d3.js.
