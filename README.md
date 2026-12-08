# uvpn-windows

> [!WARNING]
> Under active development and **not yet ready for production use**.

[uvpn](https://github.com/clavenza/uvpn) packaged for Windows: a service that
runs uvpn, a small tray GUI, and an MSI installer that also installs the
[ovpn-dco-win](https://github.com/OpenVPN/ovpn-dco-win) driver.

uvpn and [libdco](https://github.com/clavenza/libdco) stay portable and
Linux-first; everything Windows-only above them lives here.

## Layout

| Path | What |
| --- | --- |
| `subprojects/libdco` | libdco (submodule): the data channel, ovpn-dco-win backend |
| `subprojects/uvpn` | uvpn (submodule): the VPN daemon, `uvpn.exe` |
| `service/` | `uvpn-service.exe`: the Windows service, the only elevated part |
| `gui/` | `uvpn-gui.exe`: tray app, runs as the user |
| `common/` | the pipe protocol shared by the service and the GUI |
| `installer/` | WiX MSI: driver, adapter, service, GUI |
| `driver/` | which signed ovpn-dco-win package the MSI ships (version + hashes) |

## Design

```
 user session                    LocalSystem
 +-----------+   named pipe    +---------------+  starts, stops,  +----------+
 | uvpn-gui  | <-------------> | uvpn-service  | ---------------> | uvpn.exe | x N
 +-----------+  \\.\pipe\uvpn  +---------------+  reads its log   +----------+
                                                                     |
                                                     libdco, IP Helper API
                                                                     |
                                                              ovpn-dco adapter
```

**Service** (`uvpn-service`). Runs as LocalSystem and owns everything that
needs privileges:

- runs one `uvpn.exe` per connection, with that connection's config, on its
  own ovpn-dco adapter (`dev` names it); creates adapters when more
  connections run at once than adapters exist;
- stops a connection cleanly, and reloads one, through a per-process named
  event (uvpn has no `SIGHUP` on Windows);
- reads each uvpn's log, keeps connection state, and forwards both to the GUI;
- relays what uvpn asks of the user (username/password, challenge-response,
  web login) to the GUI and the answers back;
- keeps configs in `%ProgramData%\uvpn\config`, readable by the service and
  administrators only.

**GUI** (`uvpn-gui`). A tray icon and one small window, no privileges:
import a `.conf`/`.ovpn`, connect, disconnect, show state and the log, ask
for credentials or a challenge answer, open the web-login URL.

**Pipe protocol** (`common/`). One named pipe, `\\.\pipe\uvpn`, its ACL
granting the interactive user and administrators. Messages are
length-prefixed UTF-8 lines of `key=value` fields; the protocol is
versioned in its hello message.

**Installer** (`installer/`). A WiX MSI that installs the signed
ovpn-dco-win driver package named in `driver/`, creates one adapter,
installs and starts the service, and adds the GUI to the Start menu and to
autostart.

## Building

Windows only, MSVC only (as libdco and uvpn). From a Developer Command
Prompt, with OpenSSL 3.5 or later for Windows (e.g. vcpkg
`openssl:x64-windows`) on the pkg-config path:

```sh
git clone --recurse-submodules https://github.com/lestisoftware/uvpn-windows.git
meson setup build --vsenv
ninja -C build
```

## License

To be decided.
