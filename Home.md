# LayerScape 用户手册

<p align="center">
  <img src="https://raw.githubusercontent.com/splrad/LayerScape/main/chore/assets/brand/layerscape-hero.png" alt="LayerScape CAD Toolkit／叠境 CAD 工具集" width="100%" />
</p>

LayerScape CAD Toolkit（叠境 CAD 工具集）是一套面向 CAD 的模块化效率工具。目前提供的首个功能是 **AFR · 缺失字体自动替换**。

本 Wiki 是 LayerScape 的在线用户手册，面向安装和使用软件的普通用户。当前内容以最新稳定版 **v9.2.2** 为准，支持 **AutoCAD 2018–2027**。

## 从这里开始

- 第一次使用：阅读 [[快速开始]]
- 安装、覆盖更新或卸载：阅读 [[安装、更新与卸载|安装更新与卸载]]
- 了解字体自动处理方式：阅读 [[AFR 字体替换|AFR-字体替换]]
- 检查并调整当前图纸：阅读 [[AFRLOG 结果复核|AFRLOG-结果复核]]
- 遇到异常：阅读 [[常见问题]]

## 产品与功能的关系

### LayerScape

LayerScape 是软件整体。兼容性、统一部署工具、安装、更新和卸载属于 LayerScape 的公共能力，今后新增功能也会共用这些基础能力。

### AFR

AFR 是 LayerScape 当前内置的字体修复功能，负责：

- 检测图纸中缺失的 SHX 主字体、SHX 大字体和 TrueType 字体；
- 按用户配置自动替换缺失字体；
- 处理多行文字（MText）中的内联字体映射；
- 通过 `AFRLOG` 提供替换记录和人工复核入口。

## 建议的使用顺序

1. 使用部署工具安装与本机 AutoCAD 版本对应的插件。
2. 启动 AutoCAD，先用一份可恢复的图纸检查效果。
3. 打开含有缺失字体的图纸，查看命令行中的字体修复结果。
4. 如果替换结果不合适，先不要保存图纸，使用 `AFRLOG` 调整。
5. 确认文字显示和排版正常后再保存。

> [!IMPORTANT]
> 字体替换只能修复字体资源缺失造成的显示问题。如果文字内容已经以错误编码保存，软件无法还原原文。

## 下载与反馈

- [下载最新版本](https://github.com/splrad/LayerScape/releases/latest)
- [报告使用问题](https://github.com/splrad/LayerScape/issues/new?template=bug-report.yml)
- [提出功能建议](https://github.com/splrad/LayerScape/discussions/new?category=ideas)
- [支持项目](https://github.com/splrad/LayerScape/blob/main/SUPPORT.md)
