# FlowKit 0.8.3 安装指南

适用于 Apple 芯片 Mac，目标宿主为 Illustrator 2026（30.x）原生模式。请先保存工作，退出 Illustrator。

0.8.1 及以前的版本需要手动下载本次更新。安装后可从右下角版本菜单检查更新。若要收到本次测试版提醒，请开启「包含预发布版」。

## 下载和核对

从 GitHub Releases 下载插件 ZIP 和 SHA256SUMS.txt 到同一文件夹。若保存在「下载」，可在终端运行以下命令检查文件完整性。

```sh
cd ~/Downloads
shasum -a 256 -c SHA256SUMS.txt
```

看到 ZIP 文件名和 OK 后再解压。若校验失败，停止安装并重新下载。若浏览器自动解压，请保留原 ZIP 供核对。

## 安装

1. 解压后找到整个 **FlowKit.aip**。无需双击运行，也无需打开包内容。
2. 在 Finder 按 ⇧⌘G，粘贴下方目录并回车。这里以 Illustrator 2026 简体中文版为例。

   `~/Library/Application Support/Adobe/Adobe Illustrator 30/zh_CN/增效工具/`

3. 若路径不存在，先启动一次 Illustrator 再退出，在上级目录检查实际版本和语言。也可以在 Illustrator 首选项的增效工具设置中找到已配置的附加增效工具文件夹。只选一个加载位置，避免重复安装。
4. 升级前将旧 FlowKit.aip 移到加载目录之外备份，再复制新版 FlowKit.aip 到目标文件夹。不要合并新旧包。
5. 重新启动 Illustrator，打开「窗口 → FlowKit」。新建临时文档试用，确认操作和撤销正常后再处理正式文件。

## 无法加载时

检查芯片、宿主版本、安装层级与是否重复安装。此测试包采用本地签名，未经 Apple 公证。若系统拦截，请保留提示截图并联系作者，无需关闭系统安全保护。若 Illustrator 启动异常，请退出后移出插件，再启动并恢复旧版。

## 设置与卸载

快捷键等设置保存在 `~/Library/Application Support/FlowKit/FlowKit.json`。升级前可另存备份，不要用别人的配置覆盖自己的设置。卸载时退出 Illustrator，移出 FlowKit.aip 后重新启动即可。个人设置可保留。

反馈邮箱　100235858@qq.com
