# Keybeam

用键盘灯光看懂 AI 的任务进度。写代码时亮黄灯，等待授权时切到红色呼吸，完成后亮绿灯。每个场景都可以单独选颜色和动画，同时支持 120 FPS 界面动画、4K 60 FPS 显卡直通动态壁纸、屏幕取色、音频频谱与多款开源 RAM-only 键盘逐键灯光。

**[下载 Windows 绿色版 (win-x64.zip)](https://github.com/d26yzrp6cc-lang/Keybeam/releases/download/v1.2.34.0/Keybeam-1.2.34.0-win-x64.zip)　·　[下载完整源码 (source.zip)](https://github.com/d26yzrp6cc-lang/Keybeam/releases/download/v1.2.34.0/Keybeam-1.2.34.0-source.zip)　·　[查看 1.2.34.0 发布说明](https://github.com/d26yzrp6cc-lang/Keybeam/releases/tag/v1.2.34.0)**

> 解压 `Keybeam-1.2.34.0-win-x64.zip` 后请保留同目录内的 `Keybeam.WallGpu.dll` 与 WebView2 依赖文件（三个 DLL 与两份许可文件），直接运行 `Keybeam.exe` 即可。完整工程随版本发布，请选择 `Keybeam-1.2.34.0-source.zip`；GitHub 自动生成的 Source code 压缩包只包含仓库页面文件。

## 第一次使用

1. 用 USB 数据线连接键盘，在左上角确认型号和连接状态（使用扩展开源协议机型前请先退出原厂灯控软件）。
2. 打开设置，在「联动与设备」选择 Codex、WorkBuddy 或 Antigravity，点击「保存全部」。
3. 打开左下角的联动开关。依次选中需要的场景，调整灯光后先点「实机预览」，满意再保存。
4. 需要 Codex 授权提醒时，参照源码包中的 `examples/hooks.example.json` 配置 PermissionRequest。换成自己的安装路径，只合并所需条目并检查后再信任。Keybeam 只负责提醒，审批由你决定。

## 设备能力

| 型号 / 协议家族 | 能做什么 |
| --- | --- |
| WOB Rainy 75 V2 | 逐键灯光、分区、组合和自定义公式。可读取当前板载配置的基础层键位 |
| EVO 75s | 主键区、灯条和按钮灯环，主键区支持自定义公式与 60 FPS 实时发送；支持有线（`19F5:A037`）与 **2.4G 接收器（`19F5:8F17&MI_02`）自动识别与热切换**，同时接入时优先有线 |
| QK65 MK3 | 板载灯效和 5×5 点阵，暂不支持逐键公式输出（当前 2.4G 接收器 `514B:4D05` 无灯控 HID/串口通道，需有线 `514B:4D03`） |
| 江湾 AE64 Pro | 实机 `05 05` 纯内存实时逐键直驱（可选 30 / 45 / 60 FPS，显示实际发送帧率，高精度定时器节流防丢包闪灯）、64 键与 38 颗底部氛围灯同步、完整 406 项 Lumo 预设实时播放、磁轴触发/RT（0.001–3.200 mm）与按键校准；不写 Flash，退出恢复原厂灯效 |
| 扩展开源协议（220 条实验配置） | Wooting V2/V3、Keychron QMK、QMK OpenRGB、Windows 动态光效（LampArray）、Razer Chroma、ASUS ROG Aura、SteelSeries Apex、HyperX、Corsair、CHERRY、Sinowealth 010C（狼蛛 F75/F87/F99、LEOBOG Hi75C Pro）、EVision V2、Logitech G、Ducky、Anne Pro 2；全程仅写 RAM，不写 Flash，退出恢复原装灯效（待对应实机逐一复测灯位） |

**支持多把键盘同时并行联动**，每把键盘独立保持各自上次保存的灯效与发送上限；新插入键盘时自动切换 UI 显示而不中断原键盘灯光，在「我的键盘」内切换也仅切换调节界面。不同型号分别保存灯效，收藏跨型号共享。「我的键盘」可以按中文品牌、型号或 USB 编号搜索。仅有型号资料的设备会标为未适配（已移除仅支持写 Flash 的荣源板载写盘方案）。

## 使用提示

- 在「预设库」挑选 406 套灯效，前五个快捷位可以替换，第六个始终保留「自定义」。
- 支持动态主题与 Wallpaper Engine 壁纸（4K 60 FPS D3D11/D3D9Ex 显卡共享纹理直通，界面动画独立 120 FPS 目标调度，自动检测灰帧与闪帧，循环前预热备用播放器）。
- 屏幕取色和系统播放声分析需要分别允许一次，所有键盘共用，可在「设置 → 功能偏好 → 实时灯效权限」单独撤销。区域取色时请避开敏感窗口。
- Windows 改键默认关闭。启用后会影响所有键盘，切回 Keybeam 或退出软件时暂停。

## 从源码构建

在 64 位 Windows 上解压 `Keybeam-1.2.34.0-source.zip`，进入包含 `build.cmd` 的目录。主程序使用 .NET Framework 4.x 的 C# 编译器和 WPF，编译显卡壁纸模块 `Keybeam.WallGpu.dll` 需要 Visual C++ x64 与包含 C++/WinRT 的 Windows SDK。

```powershell
.\build.cmd
.\test.cmd
.\out\Keybeam.exe
```

详细步骤见源码包内的 `README.md` 和 `docs/使用说明.md`。实机测试工具位于 `tests/hardware/`。
