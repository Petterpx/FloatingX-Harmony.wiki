# FloatingX-Harmony Wiki

原生 ArkTS / ArkUI 悬浮窗库，最低兼容 HarmonyOS 5.0.0（API 12），通过一个本地 HAR 接入。

[仓库首页](https://github.com/Petterpx/FloatingX-Harmony) · [Android 版文档](https://github.com/Petterpx/FloatingX/wiki)

## 先选择作用范围

| 模式 | 使用场景 | 接入入口 | 释放方式 |
| --- | --- | --- | --- |
| 局部 scope | 页面或组件范围内的悬浮工具 | `createScope` + `FloatingXHost` | 业务结束 `cancel()` |
| 应用内 app | 同一主窗口内跨页面浮层 | `installApp` + `FxWindowHost` | 业务结束 `cancel()`；Stage 结束 `host.dispose()` |
| 系统 system | 需要独立原生窗口的场景 | `installSystem` + `UIAbilityContext` | 拥有者显式 `cancel()` |

局部和应用内模式无需系统浮窗权限。系统模式依赖受限权限与目标设备能力，声明权限并不代表获得授权。普通商业手机 / 平板系统权限尚未验收。

## 文档导航

- [快速开始](https://github.com/Petterpx/FloatingX-Harmony/wiki/%E5%BF%AB%E9%80%9F%E5%BC%80%E5%A7%8B) — HAR 安装与完整最小示例
- [局部浮窗](https://github.com/Petterpx/FloatingX-Harmony/wiki/%E5%B1%80%E9%83%A8%E6%B5%AE%E7%AA%97) — 组件宿主与重挂
- [应用内浮窗](https://github.com/Petterpx/FloatingX-Harmony/wiki/%E5%BA%94%E7%94%A8%E5%86%85%E6%B5%AE%E7%AA%97) — WindowStage、页面黑白名单
- [系统浮窗](https://github.com/Petterpx/FloatingX-Harmony/wiki/%E7%B3%BB%E7%BB%9F%E6%B5%AE%E7%AA%97) — 权限、显式降级与释放
- [配置与交互](https://github.com/Petterpx/FloatingX-Harmony/wiki/%E9%85%8D%E7%BD%AE%E4%B8%8E%E4%BA%A4%E4%BA%92) — 定位、吸附、半隐藏、动画与手势
- [位置存储](https://github.com/Petterpx/FloatingX-Harmony/wiki/%E4%BD%8D%E7%BD%AE%E5%AD%98%E5%82%A8) — 内存、Preferences 与恢复
- [API 速查](https://github.com/Petterpx/FloatingX-Harmony/wiki/API-%E9%80%9F%E6%9F%A5) — 控制器、事件与错误
- [常见问题](https://github.com/Petterpx/FloatingX-Harmony/wiki/%E5%B8%B8%E8%A7%81%E9%97%AE%E9%A2%98) · [Android 迁移](https://github.com/Petterpx/FloatingX-Harmony/wiki/Android-%E8%BF%81%E7%A7%BB)

## 完整示例

- [ScopeDemo.ets](https://github.com/Petterpx/FloatingX-Harmony/blob/main/entry/src/main/ets/pages/ScopeDemo.ets)
- [AppDemo.ets](https://github.com/Petterpx/FloatingX-Harmony/blob/main/entry/src/main/ets/pages/AppDemo.ets)
- [MultipleDemo.ets](https://github.com/Petterpx/FloatingX-Harmony/blob/main/entry/src/main/ets/pages/MultipleDemo.ets)
- [SystemDemo.ets](https://github.com/Petterpx/FloatingX-Harmony/blob/main/entry/src/main/ets/pages/SystemDemo.ets)

在 DevEco Studio 打开仓库，选择 `entry` 模块运行；系统页应在具备对应权限和能力的环境使用。首页的 GIF 录自 API 24 模拟器，仅展示对应操作的效果。
