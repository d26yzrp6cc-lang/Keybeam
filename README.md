# Keybeam

用键盘灯光看懂 AI 的任务进度。写代码时亮黄灯，等待授权时切到红色呼吸，完成后亮绿灯。每个场景都可以单独选颜色和动画。

**[下载 Windows 安装包](https://github.com/d26yzrp6cc-lang/Keybeam/releases/download/v1.2.26/Keybeam-1.2.26-Setup.msi)　·　[下载完整源码](https://github.com/d26yzrp6cc-lang/Keybeam/releases/download/v1.2.26/Keybeam-1.2.26-source.zip)　·　[查看 1.2.26 发布说明](https://github.com/d26yzrp6cc-lang/Keybeam/releases/tag/v1.2.26)**

完整工程随版本发布，请选择 `Keybeam-1.2.26-source.zip`。GitHub 自动生成的 Source code 压缩包只包含仓库页面文件。

## 第一次使用

1. 用 USB 数据线连接键盘，在左上角确认型号和连接状态。
2. 打开设置，在「联动与设备」选择 Codex、WorkBuddy 或 Antigravity，点击「保存全部」。
3. 打开左下角的联动开关。依次选中需要的场景，调整灯光后先点「实机预览」，满意再保存。
4. 需要 Codex 授权提醒时，参照源码包中的 `examples/hooks.example.json` 配置 PermissionRequest。换成自己的安装路径，只合并所需条目并检查后再信任。Keybeam 只负责提醒，审批由你决定。

## 设备能力

| 型号 | 能做什么 |
| --- | --- |
| WOB Rainy 75 V2 | 逐键灯光、分区、组合和自定义公式。可读取当前板载配置的基础层键位 |
| EVO 75s | 主键区、灯条和按钮灯环，主键区支持自定义公式 |
| QK65 MK3 | 板载灯效和 5×5 点阵，暂不支持逐键公式输出 |
| 江湾 AE64 Pro 西湖水 | 离线预览和本地方案，轴体行程为模拟效果 |
| 荣源有线键盘 | 397 份硬件配置，支持 5 种板载灯效。模拟通信已通过，仍待实机验证 |

一次联动一把键盘。不同型号分别保存灯效，收藏跨型号共享。「我的键盘」可以按中文品牌、型号或 USB 编号搜索。仅有型号资料的设备会标为未适配。

## 使用提示

- 在「预设库」挑选灯效，前五个快捷位可以替换，第六个始终保留「自定义」。
- 屏幕取色和系统播放声分析需要分别允许。区域取色时请避开敏感窗口。
- Windows 改键默认关闭。启用后会影响所有键盘，切回 Keybeam 或退出软件时暂停。
- 荣源设备首次连接只读。板载灯效联动涉及存储写入，启用前请先阅读源码包中的 `docs/荣源适配.md`。

## 从源码构建

在 64 位 Windows 上解压完整源码包，进入包含 `build.cmd` 的目录。构建使用 .NET Framework 4.x 的 C# 编译器和 WPF，已包含动画资源。

```powershell
.\build.cmd
.\test.cmd
.\out\Keybeam.exe
```

详细步骤见源码包内的 `README.md` 和 `docs/使用说明.md`。实机测试工具位于 `tests/hardware/`。
