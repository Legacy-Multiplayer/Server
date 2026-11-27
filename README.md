# Legacy Server

Ready-to-run Legacy Multiplayer server packages for Windows and Linux.
Each download includes the server, 20 built-in addons, configuration and
small Lua examples. Download a package from [Releases](https://github.com/Legacy-Multiplayer/Server/releases).

## Downloads

| Package | Platform |
| --- | --- |
| `Legacy-Server-Windows-x86.zip` | Windows x86, including the graphical server manager |
| `Legacy-Server-Linux-x86.tar.gz` | Linux x86 with glibc 2.17 or newer |
| `SHA256SUMS` | Checksums for both downloads |

These are 32-bit builds. A 64-bit operating system must support running x86
programs. Linux ARM and Alpine/musl are not supported by this package.
Use a matching current Legacy client.

## Windows

1. Extract the Windows ZIP into a new folder.
2. Install the [Microsoft Visual C++ x86 runtime](https://aka.ms/vc14/vc_redist.x86.exe) if needed.
3. Open `server.exe`, then start hosting in the manager.
4. Connect your Legacy client to `127.0.0.1:7777`.

To run without the manager, open a terminal in the extracted folder:

```powershell
.\server.exe --nogui
```

## Linux

Extract the Linux archive, enter its folder and run:

```sh
chmod +x server
./server
```

On a 64-bit system, install the 32-bit glibc runtime if it is missing.

Ubuntu and Debian:

```sh
sudo dpkg --add-architecture i386
sudo apt-get update
sudo apt-get install libc6:i386
```

CentOS, RHEL, Rocky Linux and AlmaLinux:

```sh
sudo dnf install glibc.i686
```

Older CentOS installations use `yum` instead of `dnf`. Distribution names alone
do not guarantee compatibility: x86 support and the required runtime must be
available. The Linux package uses a glibc 2.17 baseline and bundles its C++
runtime into the binaries.

## Configuration

Edit `setup.json` while the server is stopped. Change the name, player limit,
port and script list for your server. For remote connections, allow UDP 7777
through your firewall. The built-in asset downloader uses TCP 7777 by default
when downloadable content is registered. Forward these ports if hosting behind
a router. Do not run the Linux server as root.

The starter configuration does not announce the server to the public list.
Set `server.announce_server` to `true` when you want it listed.

## Included files

```text
server.exe / server
setup.json
addons/
main/
    main.lua
scripts/
    example.lua
includes/
assets/
resources/
README.md
THIRD-PARTY-NOTICES.txt
```

The `main` setting selects `main/main.lua`. Its callbacks configure daytime,
spawn players at Grove Street and send a welcome message.

The `scripts` array loads `scripts/example.lua` separately. It demonstrates
`onScriptInit`, `onScriptExit` and `onPlayerCommandText`. Type `/hello` in game
to receive its message. Add more script names to the array to load them.

Place shared Lua modules in `includes/` and load them with `require`.
Custom downloadable files belong in `assets/`; resource files used by your
scripts belong in `resources/`. Native addon binaries go in `addons/` and
are discovered automatically at startup.

Server collision datasets, custom models and third-party plugins are not
included. The starter scripts use the original GTA map and need no collision
dataset. All 20 built-in addons are included; loading an addon does not supply
extra data required by a feature such as server-side world raycasts.

## Updating

Stop the server and back up your configuration, scripts and content. Replace
the executable and all built-in addons together. Keep your own `setup.json`
and script folders rather than overwriting them with the starter examples.

Only this README is stored in the public repository. The complete packages
are release attachments; server and addon C++ source remains private.
