# woodland-dde-session

把 [woodland](https://github.com/dwapp/woodland) 合成器接入 DDE 会话链（dde-session）的集成包。

woodland 本体只提供合成器二进制，不提供任何会话入口。本仓库负责 DDE 桌面环境下的会话集成：

- 登录管理器会话条目（`wayland-sessions/woodland.desktop`）
- 登录管理器调试会话条目（`wayland-sessions/woodland-debug.desktop`）
- DDE 会话 wrapper（`woodland-session`，exec `dde-session`）
- systemd 用户单元（`woodland.service` + `woodland.socket`，挂 `dde-session-pre.target`）
- systemd 调试单元（`woodland-debug.service`，带 trace / self-check / wctl 写命令）

## 为什么独立成仓库

woodland 的目标之一是兼容 treeland 生态、运行 DDE 桌面环境，但它本身是通用 Wayland 合成器，未来还会支持 noctalia / quickshell / lxqt 等轻量桌面。这些桌面环境各自需要不同的会话启动方式，因此：

- **woodland 本体**：只含合成器，会话无关。
- **woodland-dde-session（本仓库）**：DDE 专属会话集成。
- 未来的 noctalia / quickshell / lxqt 会话，各自独立写 session 仓库。

## 会话链路

```
登录管理器 (sddm)
  └─ woodland-session          ← wrapper，设 XDG_CURRENT_DESKTOP=DDE 等
       └─ exec dde-session     ← DDE 会话入口
            └─ dde-session.target
                 └─ dde-session-pre.target
                      └─ .wants/woodland.service   ← 本仓库安装的 symlink
                           └─ woodland（合成器，Type=notify + socket activation）
```

合成器本体通过 `sd_listen_fds` 接 `woodland.socket`、`sd_notify(READY=1)` 报告就绪，并通过 `systemctl --user set-environment` 导出 `WAYLAND_DISPLAY` / `DISPLAY`。

## 调试会话

登录管理器多一个 **Woodland (Debug)** 条目，合成器带全部调试面起来：

- `--trace` — 决策轨迹环形缓冲（`wctl get_trace`）
- `--self-check` — 每次状态变化后跑不变量断言
- `--debug-ctl` — wctl 写命令（`focus` / `move` / `inject_key` 等）

它用独立 socket（`woodland-debug`），并通过 `XDG_SESSION_DESKTOP`（`woodland-debug` vs `woodland`）与正式会话互斥。要排查真实 DDE 会话时从登录管理器选它即可，无需改配置、无需重建合成器。

## 构建与安装

```bash
meson setup build -Dprefix=/usr
meson install -C build
```

依赖：systemd（强制依赖——本仓库存在意义就是 DDE 会话集成，找不到会直接配置失败，而不是静默装出个缺 unit 的包）。

## 与 treeland 的关系

本仓库对齐 treeland 包里 `treeland-user-wrapper` / `treeland-user.desktop` / `dde-session-pre.target.wants/treeland.service` 的组织方式。区别在于：

- treeland user 模式用 `Type=dbus`（`BusName=org.deepin.Compositor1`）报告就绪，woodland 无 D-Bus 总线名，改用 `Type=notify` + `sd_notify(READY=1)`。
- 通过 `ExecCondition`（`XDG_SESSION_DESKTOP=woodland`）与 treeland 多用户/user 模式互斥，同一台机器可共存。

## 许可证

GPL-2.0-only
