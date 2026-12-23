![Smart Rockets 宣传插画](Cover.png)

# Smart Rockets 智能火箭

**0.80.0 · Windows PC · 公开测试版**　[English](README.md) · [问题反馈模板](Bug-report.md)

为《Spaceflight Simulator》提供自动发射、分级、变轨、交会对接和无大气天体降落。你可以让飞船自动完成对接，也可以在最后约 200 米接管。

> [**下载 0.80 公开测试版**](https://github.com/Jackkkkk0/Smart-Rockets/releases/tag/v0.80.0) · 在 Assets 中选择一个玩家安装包。封面为宣传插画，下方为游戏实拍。模组面板使用英文。

**60 秒实机演示** · 0:00 发射与分级 · 0:18 自动对接 · 0:36 月面定点降落

https://github.com/user-attachments/assets/a48fdc6f-9d4e-44b9-b4e6-031ac94741ca

**版本选择** · 使用原版着陆腿可选 DLL-only，使用智能着陆腿请选择完整包。两版的自动驾驶 DLL 相同。旧存档若依赖零件包，请保留它。下方第二个安装路径仅适用于完整版。

[在 Ko-fi 支持开发](https://ko-fi.com/jack708084) · 模组免费，赞助自愿。

## 安装与首次飞行

1. 备份存档和蓝图，先使用测试世界。模组声明的最低游戏版本为 1.6.00.16。另行安装 [UITools 1.1.6](https://github.com/cucumber-sp/UITools/releases)。
2. 退出游戏，把玩家包中的 Mods 合并到游戏根目录。升级时替换原路径文件，保留其他模组。旧文件名用于兼容已有设计。
3. 在保留级安装 Auto Probe 或 Auto Capsule。飞行中按 **F8** 打开面板，检查分级，开启 **Record Log** 后按 **START**。
4. **STOP** 取消自动驾驶。**F8** 只切换面板显示。已经点燃的固体发动机无法中途关闭。

```text
Mods/AutoDock/AutoDock.dll
Mods/Custom_Assets/Parts/AutoDockLegs.pack
```

| 功能 | 操作要点 |
|---|---|
| 自动发射 | 设置方向和目标高度。起飞推重比须超过 1.10，检查两侧助推器燃尽时间。 |
| 变轨 | 以公里填写最终高度，入轨后复核近远地点。 |
| 自动对接 | 选择目标，确认 RCS 与空闲对接口。想自行完成最后一段时开启手动接管。 |
| 自动降落 | 仅适用于无大气天体。选中静止的着陆器作为信标，或清除目标。Max error 表示最大允许误差。 |

自动分级可能提前抛离仍有燃料的部件。务必确保保留级具备控制部件、发动机、供油和着陆腿。地形筛选无法保证安全，请避开陡坡与基地。

## 实机记录

| 约 50 公里自动交会 | 手动接管 |
|---|---|
| ![完成对接](Long-037.png) | ![交还控制](Manual2-019.png) |
| 两艘各 21 件的飞船合并为 42 件。 | 距离 198.6 米、相对速度 0.71 m/s 时交权。 |

以上为两次 Hard 难度测试。另有一份 0.76 测试存档完成对接并重载，仍保留 42 件。其他构型和存档可能不同。

## 已知问题与反馈

Realistic 制动时可能多次点火或提示转向未收敛。部分测试退出场景时出现粒子系统异常。接管后的持续手动转向仍需复核。

请按[反馈模板](Bug-report.md)在 [Issues](https://github.com/Jackkkkk0/Smart-Rockets/issues) 记录问题。按 **Ctrl+Shift+C** 复制日志目录路径。分享同名 TXT 与 CSV 前请检查个人信息。

---

独立社区模组 · 作者 **Jack** · 辅助开发 **ChatGPT**
