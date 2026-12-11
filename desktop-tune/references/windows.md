# Windows 10 / 11 桌面调优手册

## 1. 一键只读体检命令（PowerShell）

```powershell
# 系统 / CPU / 内存 / GPU
Get-CimInstance Win32_OperatingSystem | Select-Object Caption, Version
Get-CimInstance Win32_Processor | Select-Object Name, NumberOfCores, NumberOfLogicalProcessors
Get-CimInstance Win32_VideoController | Select-Object Name, CurrentHorizontalResolution, CurrentVerticalResolution, CurrentRefreshRate, DriverVersion

# 音频设备
Get-CimInstance Win32_SoundDevice | Select-Object Name, Status

# Wi-Fi 连接速率 / 频段 / 信号
netsh wlan show interfaces

# 电源计划与磁盘剩余空间
powercfg /getactivescheme
Get-PSDrive -PSProvider FileSystem | Select-Object Name, @{N='UsedGB';E={[math]::Round($_.Used/1GB,1)}}, @{N='FreeGB';E={[math]::Round($_.Free/1GB,1)}}
```

## 2. 音频优化（WASAPI 独占 + Equalizer APO）

1. **避免 Windows 混音器强制重采样**：
   - 进入 `mmsys.cpl`（声音控制面板）→ 选中 USB-C DAC / 音箱（如漫步者 N300）→ `属性 → 高级`：
     - 将默认格式设为 **24 位，96000 Hz（录音室音质）**（或与主力音源一致）；
     - 勾选「允许应用程序独占控制该设备」；
     - 在「增强」页签关闭主板自带的劣质“响度均衡/虚拟环绕”。
   - 网易云音乐 / Foobar2000 / Apple Music 等播放器内直接开启 **WASAPI 独占模式**，绕过系统混音器实现 Bit-Perfect 直通。
2. **系统级专业 EQ**：
   - 安装 **Equalizer APO** + **Peace Equalizer**（`winget install EqualizerAPO.EqualizerAPO`），支持直接导入 AutoEQ 耳机曲线或套用桌面 2.0 音箱调音（45Hz 高通 + 削 180~220Hz 桌面反射 + 限幅防削波）。
3. **蓝牙高清编码**：Windows 11 默认对部分蓝牙耳机只走 SBC/AAC；若用索尼/漫步者等支持 LDAC 的蓝牙耳机，可考虑 **Alternative A2DP Driver** 解锁 LDAC。

## 3. 显示质量与显卡设置

- **强制 Full RGB (0-255) 与最高刷新率**：
  - **NVIDIA**：NVIDIA 控制面板 → 更改分辨率 → 使用 NVIDIA 颜色设置 → 输出动态范围选 **完全 (Full)**，输出颜色格式 **RGB**，颜色深度选面板支持的最高值（8bpc / 10bpc）。
  - **AMD**：AMD Software: Adrenalin → 游戏 → 显示器 → 像素格式选 **RGB 4:4:4 像素格式 PC 标准 (完全 RGB)**。
  - **刷新率**：`设置 → 系统 → 显示 → 高级显示`，确认跑满显示器原生最高刷新率（常见误停在 60Hz）。
- **浏览器硬解**：Chrome / Edge 确认开启「使用图形加速」，访问 `chrome://gpu` 核实 Video Decode 为 `Hardware accelerated`。

## 4. 网络、高能效与 SSD 清理

- **Wi-Fi 6 网卡高级属性**（设备管理器 → 无线网卡 → 属性 → 高级）：
  - `首选频带` → 首选 5GHz；
  - `5GHz 信道宽度` → 自动（支持 160MHz）；
  - `电源管理` → 取消勾选「允许计算机关闭此设备以节约电源」；
  - 可选关闭 `U-APSD 支持` 降低游戏/视频会议延迟抖动。
- **高能效电源策略**：
  - 优先使用 **「平衡 (Balanced)」** 电源计划（AMD Ryzen / Intel 12代+ 现代架构在「平衡」下待机极省电、负载瞬时满睿频；「卓越性能」只增加待机功耗和发热，收益极小）。
- **磁盘安全清理**（尤其是占用 > 85% 的无缓存 NVMe SSD）：
  - 开启「存储感知」；
  - 清理临时文件与 Windows 更新残留：`cleanmgr` 或管理员运行 `Dism.exe /online /Cleanup-Image /StartComponentCleanup`；
  - 确认 NVMe TRIM 已开启：`fsutil behavior query DisableDeleteNotify`（返回 `0` 表示已开启）。
- **关闭鼠标加速**：`main.cpl`（鼠标属性）→ 指针选项 → 取消勾选「提高指针精确度」。
