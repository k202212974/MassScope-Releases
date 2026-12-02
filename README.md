# MassScope 通用版

MassScope Windows 桌面质谱软件的正式下载与更新页面。

当前版本 **2.0.1** · 2026-12-02 · Windows 64 位。

**[下载 2.0.1 完整包](https://github.com/k202212974/MassScope-Releases/releases/download/v2.0.1/MassScope-2.0.1-Universal-Windows-x64.zip)**

## 本版更新

- 修复批量高斯重建后个别主峰被遗漏的问题。经验峰形未通过主瓣质量检查时，可自动使用通过同一质量门槛的高斯拟合。
- 项目默认无损压缩。实测一份 30 条谱的项目由 29.0 MB 减少至 13.3 MB，原始谱、处理结果和撤销历史逐位一致。
- 支持无表头三列 TXT／DAT，依次读取 m/z、信号强度和采样坐标。
- 在右上角「⋯ → 关联 .massscope 项目文件」可设置 Windows 打开方式。选为默认应用后，双击项目即可打开。
- 质量轴校准移到右侧，参考峰用双行列表显示。峰值提取等大型弹窗适配屏幕，常用参数和结果表布局更紧凑。
- 图外滚轮只滚动面板内容。滚动条使用圆头滑块，透明边缘也可抓取。

## 下载与项目兼容

首次使用或从 1.x 升级，请下载 Windows 64 位完整包，解压到新目录并运行 MassScope.exe，保留同目录的 _internal 文件夹。

2.0.0 用户可在软件的「关于 → 检查更新」下载安装匹配的增量补丁。

2.0.1 可打开以前保存的项目。用 2.0.1 保存的压缩项目需要 2.0.1 或更新版本打开。

资源中的 .sha256、MassScope-update.json 和 .sig 用于更新校验，无需单独下载。

[查看 2.0.1 发布说明](https://github.com/k202212974/MassScope-Releases/releases/tag/v2.0.1) · [查看历史发行版](https://github.com/k202212974/MassScope-Releases/releases)
