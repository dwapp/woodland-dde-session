# woodland-dde-session

Session integration package that hooks the [woodland](https://github.com/dwapp/woodland) compositor into the DDE session chain (dde-session).

woodland itself only ships the compositor binary and provides no session entry points. This repository handles the DDE desktop session integration:

- Login manager session entry (`wayland-sessions/woodland.desktop`)
- Login manager debug session entry (`wayland-sessions/woodland-debug.desktop`)
- DDE session wrapper (`woodland-session`, exec `dde-session`)
- systemd user units (`woodland.service` + `woodland.socket`, hooked to `dde-session-pre.target`)
- systemd debug unit (`woodland-debug.service`, with trace / self-check / wctl write commands)

## Why a separate repository

One of woodland's goals is to be compatible with the treeland ecosystem and run the DDE desktop environment, but it is a general-purpose Wayland compositor that will also support lightweight desktops such as noctalia / quickshell / lxqt in the future. Each of these desktops needs a different session startup mechanism, therefore:

- **woodland core**: compositor only, session-agnostic.
- **woodland-dde-session (this repo)**: DDE-specific session integration.
- Future noctalia / quickshell / lxqt sessions will each have their own session repository.

## Session chain

```
Login manager (sddm)
  └─ woodland-session          ← wrapper, sets XDG_CURRENT_DESKTOP=DDE etc.
       └─ exec dde-session     ← DDE session entry point
            └─ dde-session.target
                 └─ dde-session-pre.target
                      └─ .wants/woodland.service   ← symlink installed by this repo
                           └─ woodland (compositor, Type=notify + socket activation)
```

The compositor accepts `woodland.socket` via `sd_listen_fds`, reports readiness via `sd_notify(READY=1)`, and exports `WAYLAND_DISPLAY` / `DISPLAY` through `systemctl --user set-environment`.

## Debug session

A second login-manager entry **Woodland (Debug)** starts the compositor with all debug facilities enabled:

- `--trace` — decision trace ring buffer (`wctl get_trace`)
- `--self-check` — invariant assertions after every state change
- `--debug-ctl` — wctl write commands (`focus` / `move` / `inject_key` ...)

It uses a separate socket (`woodland-debug`) and is mutually exclusive with the normal session via `XDG_SESSION_DESKTOP` (`woodland-debug` vs `woodland`). Pick it from the login manager when you need to troubleshoot a real DDE session — no config changes and no compositor rebuild required.

## Build & install

```bash
meson setup build -Dprefix=/usr
meson install -C build
```

Dependencies: systemd (required — this repo's whole purpose is DDE session integration, so it fails at configure time rather than silently producing a package without the units).

## Relationship with treeland

This repo mirrors how treeland's package organizes `treeland-user-wrapper` / `treeland-user.desktop` / `dde-session-pre.target.wants/treeland.service`. The differences:

- treeland user mode reports readiness via `Type=dbus` (`BusName=org.deepin.Compositor1`); woodland has no D-Bus bus name and instead uses `Type=notify` + `sd_notify(READY=1)`.
- An `ExecCondition` (`XDG_SESSION_DESKTOP=woodland`) keeps it mutually exclusive with treeland's multi-user/user mode, so both can coexist on the same machine.

## License

GPL-2.0-only
