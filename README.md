# FlowPaste Helper

[FlowPaste](https://flowpaste.app) 剪贴板管理器的自动粘贴助手。

## 为什么需要 Helper？

Mac App Store 沙盒限制（Guideline 2.4.5）禁止应用模拟键盘按键。FlowPaste 主应用（App Store 版）只能将内容写回剪贴板，无法替你按下 ⌘V。FlowPaste Helper 是一个独立的 macOS 后台代理，通过系统「辅助功能」权限完成这最后一步。

## 安装

1. 下载 `FlowPaste-Helper-x.x.x.zip`（Developer ID 签名并通过 Apple 公证，解压后可直接打开）
2. 解压后将 FlowPaste Helper.app 拖入应用程序文件夹
3. 打开 FlowPaste Helper，授予辅助功能权限
   （从 1.1.1 及更早版本升级：新版换了签名证书，先在「辅助功能」列表里移除旧的 FlowPaste Helper 条目，再重新添加）
4. 在 FlowPaste 的设置菜单（点菜单栏图标，或呼出面板后按 ⌘,）里勾选「启用自动粘贴」
5. 需要开机自启的话，在同一个菜单里勾选「登录时自动启动 FlowPaste」，Helper 的开机自启跟随这个开关
   （1.1.1 及更早版本的 FlowPaste 按 ⌘, 打开的是「设置」窗口，这两个开关分别在「自动粘贴」和「通用」区块）

## 工作原理

```
用户按 Enter 选中条目
    ↓
FlowPaste（沙盒应用）写回剪贴板
    ↓
FlowPaste 发送分布式通知信号
    ↓
FlowPaste Helper（非沙盒）收到信号
    ↓
Helper 向前台应用投递 ⌘V 键盘事件
    ↓
目标应用粘贴内容
```

## 安全

- 仅监听 FlowPaste 主应用的 3 个通知名称（粘贴信号、登录项开/关指示），仅执行两个动作：发送 ⌘V、注册/取消注册自己的登录项
- 不读取屏幕、不监控键盘、不上传数据
- 代码开源，可自行审计

## 卸载

建议先在 FlowPaste 设置菜单里关闭「登录时自动启动 FlowPaste」（1.1.1 及更早版本在「设置」窗口里；Helper 的登录项会一并移除），再删除应用程序中的 FlowPaste Helper。
直接删除应用不会自动移除登录项，如「系统设置 → 登录项与扩展」里留下失效记录，在那里移除即可。

## License

MIT
