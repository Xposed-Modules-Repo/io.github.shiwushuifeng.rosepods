<p align="center">
  <img src="images/icon.png" width="112" alt="RosePods">
</p>

<h1 align="center">RosePods</h1>

<p align="center">
  为 HyperOS 设备提供 <b>弱水时砂 CERAMICS-U（琉璃U）</b> 耳机的系统级控制<br>
  <sub>System-level controller for roseselsa CERAMICS-U earbuds on Xiaomi HyperOS</sub>
</p>

<p align="center">
  <img alt="LSPosed API 102" src="https://img.shields.io/badge/LSPosed-API%20102-3B5F94">
  <img alt="Android 12+" src="https://img.shields.io/badge/Android-12%2B%20HyperOS-3DDC84">
  <img alt="GPL-3.0" src="https://img.shields.io/badge/license-GPL--3.0-blue">
</p>

---

<p align="center">
  <img src="images/main.png" width="230" alt="主页">
  <img src="images/control.png" width="230" alt="设备控制">
  <img src="images/volume.png" width="230" alt="音量面板">
</p>

<p align="center">
  <sub>主页状态 · 设备控制小窗 · 音量面板降噪行</sub>
</p>

---

把第三方的弱水时砂 CERAMICS-U 耳机伪装成小米 TWS，从而**复用系统自带的耳机 UI**：
音量面板的降噪控制行、设置页的耳机入口、通知栏耳机卡片、状态栏耳机图标、快捷磁贴，
全部由系统原生界面承载。协议由本项目独立逆向整理，**不依赖 RoseLink**。

## 功能

- **降噪模式**：降噪 / 普通 / 通透 / 风噪 / 自适应 / 深度 / 动态（7 种）
- **降噪强度**：轻度 / 均衡 / 深度
- **实时电量**：左耳 / 右耳 / 充电仓，含每只耳机各自的充电状态
- **状态实时同步**：设备主动上报，无需轮询
- **系统级集成**（HyperOS 4 / Android 17 实测通过）
  - 音量面板：原生磨砂玻璃按钮，点击循环 降噪 → 通透 → 关闭
  - 系统设置：点耳机名称弹出悬浮控制小窗
  - 通知栏：原生样式耳机通知（左/右/仓分行 + 断开按钮）
  - 状态栏：点亮小米耳机图标 `wireless_headset`
  - 快捷磁贴：下拉通知栏一键切换降噪
- **框架状态检测**：主页显示框架 API 版本与各进程加载情况

<p align="center">
  <img src="images/notification.png" width="620" alt="耳机通知">
</p>

<p align="center">
  <sub>原生耳机通知：仓 / 左 / 右分三行，右侧标签随当前降噪模式更新</sub>
</p>

## 作用域

静态作用域已声明，安装后无需手动勾选：

```
com.android.bluetooth     蓝牙栈，建立 SPP 连接
com.xiaomi.bluetooth      小米蓝牙扩展，向系统提供数据
com.android.settings      设置，弹出控制小窗
com.android.systemui      系统界面，音量面板控制行
```

## 环境要求

| 项目 | 要求 |
| --- | --- |
| 系统 | Android 12+ 的 HyperOS（小米 / 红米 / POCO） |
| 框架 | LSPosed（libxposed API 102+）或 Vector |
| 耳机 | ROSE Ceramics U（弱水时砂 琉璃U） |

## 安装

1. 从 [Releases](../../releases/latest) 下载最新 APK 并安装（装过旧包名的版本请先卸载）
2. 在 LSPosed / Vector 中启用模块，重启设备（或 `su -c 'stop; start'`）
3. 打开 App，确认各进程加载状态为正常

## 链接

- 源码与完整文档：<https://github.com/shiwushuifeng/RosePods>
- 协议说明：[docs/PROTOCOL.md](https://github.com/shiwushuifeng/RosePods/blob/main/docs/PROTOCOL.md)
- 问题反馈：<https://github.com/shiwushuifeng/RosePods/issues>

## 致谢

- [OppoPods](https://github.com/1812z/OppoPods)（GPL-3.0）—— 小米耳机原生设置页与蓝牙 `HeadsetBinder` 接管思路
- [HyperVolumeAnc](https://github.com/zhhhyyyyyy/HyperVolumeAnc)（Apache-2.0）—— 音量面板原生布局注入
- [LSPosed](https://github.com/LSPosed/LSPosed) / [libxposed](https://github.com/libxposed/api) —— 模块框架与 API

## 声明

个人非商业开源项目，与小米、弱水时砂及其关联公司**无任何关系**，未获其授权或背书。
通过 Xposed 注入系统进程存在风险，请仅在**你自己拥有**的设备与耳机上使用，风险自负。

本仓库仅用于分发已构建的模块安装包；源码、许可与第三方归属见
<https://github.com/shiwushuifeng/RosePods>（**GPL-3.0**）。
