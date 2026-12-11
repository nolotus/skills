# macOS 桌面调优手册（Apple Silicon / Intel）

## 1. 一键只读体检命令

```bash
# 系统与芯片
sw_vers
sysctl -n machdep.cpu.brand_string hw.memsize

# 显示器与缩放/刷新率
system_profiler SPDisplaysDataType | grep -E 'Resolution|UI Looks like|Main Display|Refresh|Color'

# 音频设备与当前采样率
system_profiler SPAudioDataType | grep -E 'Default Output|Current SampleRate|Manufacturer|Transport'

# Wi-Fi 信号 / 信道 / 协商速率
/System/Library/PrivateFrameworks/Apple80211.framework/Versions/Current/Resources/airport -I 2>/dev/null || wdutil info 2>/dev/null | head -n 25

# 电源模式与磁盘空间
pmset -g custom
df -h / /System/Volumes/Data
```

## 2. 音频优化（CoreAudio + EQ + 蓝牙）

1. **采样率与位深匹配**：
   - 打开 `Audio MIDI Setup`（音频 MIDI 设置），将外接 USB-C DAC / 音箱（如漫步者 N300）切换到 **24-bit Integer / 96.0 kHz**（或使用 LosslessSwitcher / Apple Music 独占自动切采样率）。
   - 提醒：若音箱支持 USB-C DAC，务必优先走 USB-C 直连而非 3.5mm 耳机口。
2. **系统级 EQ 调音**：
   - 推荐开源免费 **eqMac**（`brew install --cask eqmac`）或商业级 **SoundSource**（内置 AutoEQ 耳机库 + 逐应用音量）。
   - 桌面小口径 2.0 音箱同样遵循：45Hz 高通护单元 + 削减 180~220Hz 桌面轰鸣 + 适度提 65~90Hz 弹性与 3k/12kHz 清晰度。
3. **蓝牙音质**：确认开启 AAC（macOS 默认对 AirPods / 支持 AAC 的耳机最优），避免切进低码率 HFP 免提通话模式（麦克风输入尽量指定 Mac 内置麦或独立麦，不要占用蓝牙耳机麦）。

## 3. 显示与外接 4K 屏优化

- **外接 4K/2K 屏 HiDPI 与 RGB 色彩**：
  - macOS 外接部分 HDMI 显示器容易误输出 **YCbCr（文字发虚、色彩偏灰）** 而非 **Full RGB**。
  - 优先使用 **USB-C 转 DisplayPort (DP)** 线；若需解锁原生 HiDPI 缩放、强制 RGB 8/10-bit 或管理 DDC 硬件亮度，推荐 **BetterDisplay**（`brew install --cask betterdisplay`）。
- **外接屏字体平滑微调**（非 Retina 外接屏可按需调整）：
  `defaults -currentHost write -g AppleFontSmoothing -int 1`（0=关闭, 1=轻度, 2=中度，注销生效）。

## 4. 网络与能效平衡

- **Wi-Fi**：查看 `wdutil info` 确认是否连在 5GHz 80/160MHz 且 RSSI 优于 `-65 dBm`；优先开启 IPv6 自动与就近低延迟 DNS（如路由端统一管理）。
- **高能效策略（Apple Silicon 天然强项）**：
  - 电池下保持「自动」或「低电量模式」，插电保持「自动」（不要无脑装禁用睡眠的常驻工具）。
  - 浏览器（Chrome / Arc / Safari）确保开启 VideoToolbox 硬件视频解码（Safari 原生最省电）。

## 5. 磁盘腾空间与外设手感

- **安全缓存清理清单**（先查大小再清）：
  - `brew cleanup -s`（Homebrew 旧包缓存）
  - `~/Library/Caches/` 下的浏览器/包管理器缓存（`uv`、`pip`、`npm`、`pnpm`、`bun`）
  - 若装了 Xcode：`~/Library/Developer/Xcode/DerivedData` 与旧 Simulator 镜像（动辄 10~40GB）。
- **关闭鼠标加速（外接游戏鼠标）**：
  - macOS Sonoma 14+：`系统设置 → 鼠标 → 高级 → 关闭“指针加速”`（或终端 `defaults write .GlobalPreferences com.apple.mouse.scaling -1`），也可搭配 **LinearMouse**（`brew install --cask linearmouse`）分离触控板与外接鼠标滚轮方向。
