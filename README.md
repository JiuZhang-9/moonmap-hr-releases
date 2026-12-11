# 活点地图人力系统 · Releases

Windows 安装包与自动更新 feed。源码保持在私有仓库，这里只发布二进制与更新清单。

## 下载安装

- 最新安装包：见右侧 Releases，或直接访问：
  https://github.com/JiuZhang-9/moonmap-hr-releases/releases/latest
- 安装后从桌面/开始菜单打开「活点地图人力系统」。
- 安装包未做代码签名，SmartScreen 提示“未知发布者”时选择「更多信息 → 仍要运行」。

## 自动更新

- feed：`https://github.com/JiuZhang-9/moonmap-hr-releases/releases/latest/download/latest.yml`
- 客户端启动后自动检查；也可在「设置 → 桌面客户端」手动检查。
- 下载完成后提示重启安装；业务数据保存在 `%APPDATA%\moonmap-hr-desktop\data`，升级不覆盖。

## 说明

- 仅支持 64 位 Windows 10/11。
- 当前版本未签名；正式分发建议补代码签名。
