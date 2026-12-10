project('woodland-dde-session', 'c',
  version: '0.1.0',
  license: 'GPL-2.0-only',
  meson_version: '>=1.3',
  default_options: [
    'warning_level=0',
    'werror=false',
  ],
)

# woodland 的 DDE 会话集成包：只负责把 woodland 合成器接入 DDE 会话链
# （dde-session），合成器本体在独立的 woodland 仓库，二者解耦。
#
# 安装产物：
#   /usr/share/wayland-sessions/woodland.desktop       —— 登录管理器会话条目
#   /usr/share/wayland-sessions/woodland-debug.desktop —— 调试会话条目
#   /usr/bin/woodland-session                          —— DDE 会话 wrapper
#   /usr/lib/systemd/user/woodland.service             —— 挂 dde-session-pre.target
#   /usr/lib/systemd/user/woodland.socket              —— socket activation
#   /usr/lib/systemd/user/woodland-debug.service       —— 调试会话 service
#   .../dde-session-pre.target.wants/woodland.service   —— 接入 DDE 会话链
#   .../dde-session-pre.target.wants/woodland-debug.service
#
# 未来 noctalia / quickshell / lxqt 等轻量桌面各自独立写 session 仓库，
# woodland 本体不提供任何会话入口。

install_data(
  'wayland-sessions/woodland.desktop',
  'wayland-sessions/woodland-debug.desktop',
  install_dir: get_option('datadir') / 'wayland-sessions',
)

install_data(
  'woodland-session',
  install_dir: get_option('bindir'),
  install_mode: 'rwxr-xr-x',
)

# systemd 用户单元：Type=notify + socket activation（woodland.socket →
# woodland.service）。woodland 本体在 C 侧通过 sd_listen_fds 接 socket、
# sd_notify(READY=1) 报告就绪，这里只需要提供 unit 文件。
#
# 本仓库的存在意义就是 DDE 会话集成，systemd 是硬前提：强制依赖，
# 找不到就直接配置失败，不用 required: false 静默跳过（否则装了包却没装
# unit，DDE 会话里合成器根本不会被拉起）。
systemd_dep = dependency('systemd')
systemd_user_unit_dir = systemd_dep.get_variable('systemduserunitdir')
# ExecStart 要跟随合成器实际安装目录（prefix 默认 /usr/local，发行版打包常设
# /usr），用独立的 configuration_data 展开 @BINDIR@。
unit_data = configuration_data()
unit_data.set('BINDIR', get_option('prefix') / get_option('bindir'))
configure_file(
  input: 'systemd/woodland.service.in',
  output: 'woodland.service',
  configuration: unit_data,
  install: true,
  install_dir: systemd_user_unit_dir,
)
# 调试会话 service：不走 socket activation，--socket woodland-debug 起独立
# socket，同时打开 --trace / --self-check / --debug-ctl。与正式 service 靠
# XDG_SESSION_DESKTOP 值（woodland vs woodland-debug）互斥。
configure_file(
  input: 'systemd/woodland-debug.service.in',
  output: 'woodland-debug.service',
  configuration: unit_data,
  install: true,
  install_dir: systemd_user_unit_dir,
)
install_data(
  'systemd/woodland.socket',
  install_dir: systemd_user_unit_dir,
)
# 接入 DDE 会话链：dde-session-pre.target.wants 里装指向 woodland.service
# 的 symlink（与 treeland.service 在 treeland 包里同一位置的做法一致）。
# debug service 同样挂进去，靠 ExecCondition 二选一。
install_symlink(
  'woodland.service',
  pointing_to: '../woodland.service',
  install_dir: systemd_user_unit_dir / 'dde-session-pre.target.wants',
)
install_symlink(
  'woodland-debug.service',
  pointing_to: '../woodland-debug.service',
  install_dir: systemd_user_unit_dir / 'dde-session-pre.target.wants',
)
