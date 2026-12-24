# NeatExe: free portable Windows tools

**Website: [neatexe.com](https://neatexe.com)**, with every tool, its download and its SHA-256 checksum.

Free, small, portable Windows 10/11 tools — one problem, one `.exe`, no installer, no tracking.
Every tool is open source in its own repository, with the released `.exe` and its SHA-256 checksum attached to a GitHub release, so you can read the code or build it yourself before running it.

**47 tools.** All are C# WinForms on .NET Framework 4.8 (built into Windows 10 and 11), 70–130 KB each, MIT licensed. They are not code-signed yet, so SmartScreen may warn on first run: check the SHA-256 first.

## Networking

| Tool | What it does |
|---|---|
| [DNS Switcher](https://github.com/tt3214/DnsSwitcher) | Switch your Wi-Fi or Ethernet connection between DNS providers such as Cloudflare, Google and Quad9, and go back with one click. |
| [Internet Checker](https://github.com/tt3214/InternetChecker) | Finds out why the internet is not working, step by step, and tells you what to do in plain English. |
| [IP Switcher](https://github.com/tt3214/IpSwitcher) | Switches a network adapter between automatic (DHCP) and a fixed IP address in a few clicks, with saved profiles and Undo. |
| [Network Device Finder](https://github.com/tt3214/NetworkDeviceFinder) | Lists the phones, TVs, printers and PCs connected to your home or office network, with their addresses and response times. |
| [Network Reset](https://github.com/tt3214/NetworkReset) | Runs the standard Windows network repairs, like clearing the DNS cache or getting a new IP address, safely and in one click. |
| [Port Finder](https://github.com/tt3214/PortFinder) | Shows which program is using a network port, such as 8080, and lets you end it so your own program can start. |
| [Public IP Checker](https://github.com/tt3214/PublicIpChecker) | Shows your public IP address, rough location and network, and your PC's local address and router, in one window. |
| [Route Tracer](https://github.com/tt3214/RouteTracer) | A friendly traceroute: see every stop between your PC and a website, with delays and a plain-English summary. |
| [Wi-Fi Connect](https://github.com/tt3214/WifiConnect) | Set up a Wi-Fi network once, then connect any Windows laptop with a single double-click. |
| [Wi-Fi Profile Manager](https://github.com/tt3214/WiFiProfileManager) | See every Wi-Fi network saved on a PC, show a forgotten password, back them all up and restore them. |

## Windows & System

| Tool | What it does |
|---|---|
| [Battery Health Report](https://github.com/tt3214/BatteryHealth) | Shows how worn a laptop battery is, with a plain Good, Fair or Replace verdict, in seconds. |
| [BSOD Analyzer](https://github.com/tt3214/BsodAnalyzer) | Shows your PC's blue screen history, reads the stop code from crash dump files and explains in plain English what it means and what to try next. |
| [Driver Information](https://github.com/tt3214/DriverInfo) | Lists the device drivers on your PC with version, date and signing, points out devices that have problems, and saves the list as CSV or a report. |
| [Hardware Monitor](https://github.com/tt3214/HardwareMonitor) | Live CPU, memory, disk, graphics, network and battery readings with small charts, without installing a driver. |
| [Installed Software List](https://github.com/tt3214/InstalledSoftware) | Shows every program installed on your PC, lets you search and sort it, and saves the list as a CSV file or a report. |
| [Monitor Information](https://github.com/tt3214/MonitorInfo) | Lists every connected display with its model, size, native resolution, refresh rate, scaling and connection type. |
| [Process Explorer Lite](https://github.com/tt3214/ProcessExplorerLite) | A light list of every program running on your PC, with a tree view and safe End process, for when something is stuck or using too much. |
| [Startup Manager](https://github.com/tt3214/StartupManager) | Shows the programs that start with Windows and lets you turn them off or on again, without deleting anything. |
| [System Info](https://github.com/tt3214/SystemInfo) | Shows your PC's model, Windows version, processor, memory, disks and more in one plain window you can copy or save. |
| [System Restore Manager](https://github.com/tt3214/SystemRestoreManager) | Shows your Windows restore points and System Protection status, creates a restore point before risky changes, and opens Windows System Restore. |

## File Management

| Tool | What it does |
|---|---|
| [Bulk File Renamer](https://github.com/tt3214/BulkRenamer) | Renames many files at once, such as photos and documents, and shows every new name before anything changes. |
| [Disk Space Finder](https://github.com/tt3214/DiskSpaceFinder) | Shows which folders and files are filling up your drive, biggest first, without deleting anything. |
| [Duplicate Finder](https://github.com/tt3214/DuplicateFinder) | Finds files with identical content in a folder, shows how much space the extra copies waste, and moves the ones you choose to the Recycle Bin. |
| [Empty Folder Finder](https://github.com/tt3214/EmptyFolderFinder) | Finds empty folders inside a folder you choose, including folders that only hold empty folders, and moves the ones you select to the Recycle Bin. |
| [File Extension Changer](https://github.com/tt3214/FileExtensionChanger) | Changes file endings such as .jpeg to .jpg for a whole folder at once, and shows every new name before anything changes. |
| [File Organizer](https://github.com/tt3214/FileOrganizer) | Sorts the files in Downloads or Desktop into folders by type or date, and shows every move before anything happens. |
| [Folder Comparison](https://github.com/tt3214/FolderCompare) | Compares two folders and shows what is only in one, what differs and what is the same, with counts, sizes and an export. It never changes your files. |

## Developer Tools

| Tool | What it does |
|---|---|
| [API Request Tester](https://github.com/tt3214/ApiRequestTester) | Sends HTTP requests, shows the response and copies the request as curl, without saving your tokens. |
| [Base64 Encoder/Decoder](https://github.com/tt3214/Base64Tool) | Encodes and decodes Base64 text and files on your PC, with strict error positions, Base64URL and data: URI support. |
| [Environment Variable Manager](https://github.com/tt3214/EnvVarManager) | Add, edit and delete Windows environment variables and tidy PATH one folder per row, with a preview, a backup and undo for every change. |
| [Git Backup Tool](https://github.com/tt3214/GitBackup) | Finds the Git repositories on your PC and backs them up as verified bundle files, with an optional copy of uncommitted changes. Your repositories are only read. |
| [Hash Checker](https://github.com/tt3214/HashChecker) | Checks that a downloaded file is genuine and undamaged by comparing its SHA-256 checksum, with a clear Match or No match. |
| [JSON Formatter](https://github.com/tt3214/JsonFormatter) | Formats, minifies, sorts and checks JSON on your PC, keeping every number and key exactly as written. |
| [JWT Decoder](https://github.com/tt3214/JwtDecoder) | Reads a JSON Web Token on your PC: shows the header, payload and expiry in plain words, and can check its signature offline. |
| [Localhost Port Scanner](https://github.com/tt3214/LocalhostPortScanner) | Scans your own PC for open ports and shows which program answers on each one, with its web page title or banner. |
| [Regex Tester](https://github.com/tt3214/RegexTester) | Tries out .NET regular expressions on your PC with live highlighting, groups, replace, split and a C# snippet. |
| [UUID Generator](https://github.com/tt3214/UuidGenerator) | Makes random (v4) and time-ordered (v7) UUIDs on your PC, in six formats, and shows what is inside any UUID. |

## Privacy & Productivity

| Tool | What it does |
|---|---|
| [Download Folder Watcher](https://github.com/tt3214/DownloadFolderWatcher) | Tells you when a download has finished, where it came from and, for programs and archives, gives you a SHA-256 to check. |
| [File Lock Utility](https://github.com/tt3214/FileLockUtility) | Shows which program is keeping a file or folder open, so you can close it and finally delete, rename or move the file. |
| [Keep Awake](https://github.com/tt3214/KeepAwake) | Stops your PC from going to sleep for as long as you choose, so downloads, copies and installs finish. |
| [Metadata Cleaner](https://github.com/tt3214/MetadataCleaner) | Shows the hidden location, camera and author details inside photos and Office files, and removes them without changing the picture or the document. |
| [Password Generator](https://github.com/tt3214/PasswordGenerator) | Creates strong random passwords and passphrases on your PC, with an honest strength check and no internet needed. |
| [QR Code Generator](https://github.com/tt3214/QrCodeGenerator) | Makes QR codes for web addresses, Wi-Fi, contacts, email and phone numbers on your PC, with no internet and no online service. |
| [Screenshot Organizer](https://github.com/tt3214/ScreenshotOrganizer) | Finds the screenshots scattered over your PC, shows them as thumbnails, and sorts them into year and month folders, renames them by date, or moves old ones to the Recycle Bin. |
| [Startup Delay Manager](https://github.com/tt3214/StartupDelayManager) | Starts slow startup programs a minute or two after you sign in, so Windows is usable sooner. Nothing is deleted. |
| [USB Device History](https://github.com/tt3214/UsbHistory) | Shows which USB drives and other USB devices have been plugged into your PC, and when, with search, sort and export. |
| [Window Layout Saver](https://github.com/tt3214/WindowLayoutSaver) | Saves where your windows are and puts them back after docking, undocking or a restart, with a preview first. |

## How to check a download

```powershell
(Get-FileHash .\ToolName.exe -Algorithm SHA256).Hash   # must equal the value in SHA256.txt on the release page
```

## Safety rules every tool follows
- Works offline unless its job needs the network, and says so.
- Administrator rights only when a feature truly needs them, offered with a clear prompt.
- Changes are previewed, confirmed and undoable where possible; files go to the Recycle Bin, never permanently deleted, except where the tool says otherwise.
- No telemetry, no accounts, no ads.

## Licence
MIT, per repository.
