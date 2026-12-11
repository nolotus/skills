# Linux 桌面调优手册（Fedora / Ubuntu / Arch）

## 1. 一键只读体检命令

```bash
# 系统 / 桌面 / GPU
cat /etc/os-release | grep -E '^(NAME|PRETTY_NAME|VERSION)='
echo "SESSION=$XDG_SESSION_TYPE DESKTOP=$XDG_CURRENT_DESKTOP"
lspci | grep -iE 'vga|3d|display|network|wifi|wireless'

# 显示（GNOME Wayland 优先 gdctl，X11 用 xrandr）
command -v gdctl >/dev/null && gdctl show -p || xrandr --query | head -n 30

# 音频（PipeWire 实时采样率与声卡能力）
pw-metadata -n settings 2>/dev/null | grep -iE 'clock\.rate|clock\.allowed-rates'
aplay -l 2>/dev/null
pw-top -b -n 2 2>/dev/null | tail -n 15

# 网络（Wi-Fi 速率 / 省电 / TCP 栈）
iw dev 2>/dev/null | grep -E 'Interface|ssid|channel|txpower'
for i in $(iw dev 2>/dev/null | awk '$1=="Interface"{print $2}'); do
  iw dev "$i" get power_save; iw dev "$i" link
done
sysctl net.ipv4.tcp_congestion_control net.core.default_qdisc net.core.rmem_max net.core.wmem_max

# CPU 能效 / 内存 / 磁盘 / 硬件解码
cat /sys/devices/system/cpu/cpu0/cpufreq/scaling_driver /sys/devices/system/cpu/cpu0/cpufreq/scaling_governor /sys/devices/system/cpu/cpu0/cpufreq/energy_performance_preference 2>/dev/null
tuned-adm active 2>/dev/null || powerprofilesctl get 2>/dev/null
df -h / /home; free -h; swapon --show
vainfo 2>/dev/null | head -n 12
```

## 2. 音频：PipeWire 无损多采样率直通 + EasyEffects

1. **解锁多采样率直通**（先查 `/proc/asound/card*/codec#0` 或 `/proc/asound/card*/stream0` 确认硬件支持的采样率）：
   - `~/.config/pipewire/pipewire.conf.d/60-hires-audio.conf`：
     ```conf
     context.properties = {
         default.clock.rate          = 48000
         default.clock.allowed-rates = [ 44100 48000 96000 192000 ]
     }
     ```
   - `~/.config/pipewire/client.conf.d/60-hires-resample.conf` 与 `~/.config/pipewire/pipewire-pulse.conf.d/60-hires-resample.conf`：
     ```conf
     stream.properties = {
         resample.quality = 10
     }
     ```
   - 生效与验收：`systemctl --user restart pipewire pipewire-pulse wireplumber`，用 `pw-top` 核实输出设备与播放器采样率一致且 `ERR = 0`。
2. **USB-C DAC 切换**：若用户接了带内置 DAC 的音箱/解码器（如漫步者 N300），先确认音箱顶部输入源已切到 USB 模式（N300 为红灯）且使用支持数据传输的 USB-C 线（纯充电线不会出现在 `lsusb`）；再用 `aplay -l` 与 `pactl list sinks short` 定位 USB Sink，`pactl set-default-sink <sink>` 切换，并检查 `/proc/asound/card*/stream0` 确认 `S24_3LE` 与 `Momentary freq = 96000 Hz`。
3. **EasyEffects 调音**：
   - Flatpak 用户级免密安装：`flatpak install --user -y flathub com.github.wwmm.easyeffects`
   - 后台常驻：`--service-mode`，并写入 `~/.config/autostart/easyeffects-service.desktop`
   - 预设放 `~/.var/app/com.github.wwmm.easyeffects/data/easyeffects/output/`，提供监听版与爽感版双预设，用 `--bypass-toggle` 方便用户 AB 盲听。

## 3. 显示与浏览器硬件加速

- **GNOME Wayland 强制 Full RGB (0-255)**：
  `gdctl set -P -L -p -s <scale> -M <CONNECTOR> -m <WxH@Hz> --rgb-range full`
- **Chrome / Chromium 原生 Wayland + VA-API 硬解**（`~/.config/chrome-flags.conf`）：
  ```text
  --ozone-platform-hint=auto
  --enable-features=AcceleratedVideoDecodeLinuxGL,AcceleratedVideoDecodeLinuxZeroCopyGL
  --enable-gpu-rasterization
  --enable-zero-copy
  ```

## 4. 网络、CPU 能效、存储与外设（桌面端可用 `pkexec` 弹窗授权）

- **网络 sysctl**（`/etc/sysctl.d/99-perf-net.conf`）：`net.core.default_qdisc = fq`、`net.ipv4.tcp_congestion_control = bbr`、`net.ipv4.tcp_fastopen = 3`、`net.ipv4.tcp_mtu_probing = 1`、`net.core.netdev_max_backlog = 16384`、`vm.vfs_cache_pressure = 50`。
- **Intel Wi-Fi 6 (AX200/AX210)**（`/etc/modprobe.d/iwlwifi-opt.conf`）：`options iwlwifi power_save=0 uapsd_disable=1`、`options iwlmvm power_scheme=1`。
- **高能效 CPU 策略**：AMD `amd-pstate-epp` / Intel `intel_pstate` 推荐 `tuned-adm profile balanced`（`powersave` 调速器 + `balance_performance` EPP），避免常驻 `performance` 白烧电。
- **Btrfs + 无缓存 SSD**：确认 `compress=zstd:1,discard=async,noatime`（改 `/etc/fstab` 前必备份并跑 `findmnt --verify`），尽量保持剩余空间 > 15%（100GB+）；清理大文件（如 `~/Downloads` 里的系统 ISO/旧安装包、`~/.gradle/caches`）后可执行 `sync` 稍等片刻再看 `df -h` 确认 Btrfs 空间回收完成。
- **鼠标 1:1 原始输入**：`gsettings set org.gnome.desktop.peripherals.mouse accel-profile 'flat'`。
- **双系统 GRUB 提速**：备份 `/etc/default/grub` 后改 `GRUB_TIMEOUT=2` 并重建 `grub.cfg`。
