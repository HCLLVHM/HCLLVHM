<p align="center">
  <img src="docs/banner.png" alt="HCLStudio banner" width="100%" />
</p>

<div align="center">

# HCLStudio

**本地工具 · 局域网服务 · 工程实践笔记**

[![Website](https://img.shields.io/badge/Website-labdrop.top-38bdf8?style=flat-square&logo=googlechrome&logoColor=white)](https://www.labdrop.top/)
[![LanShare](https://img.shields.io/badge/Release-LanShare%204.33.1-2ea44f?style=flat-square&logo=github&logoColor=white)](https://github.com/HCLLVHM/lanshare/releases/download/v4.33.1/LanShare-4.33.1.exe)
[![Teardown](https://img.shields.io/badge/Release-%E6%8B%86%E6%9C%BA%E6%8A%A5%E5%91%8A%E7%94%9F%E6%88%90%E5%99%A8%201.4.0-2ea44f?style=flat-square&logo=github&logoColor=white)](https://github.com/HCLLVHM/teardown-report-generator/releases/download/v1.4.0/teardown-report-generator-v1.4.0.zip)
[![Image Batch Processor](https://img.shields.io/badge/Release-Image%20Batch%20Processor%2015.28-2ea44f?style=flat-square&logo=github&logoColor=white)](https://github.com/HCLLVHM/image-batch-processor/releases/download/v15.28/ImgProc_V15.28_Multi_Lite.exe)
[![Image Batch AI](https://img.shields.io/badge/Release-Image%20Batch%20AI%2015.28-2ea44f?style=flat-square&logo=github&logoColor=white)](https://github.com/HCLLVHM/image-batch-processor/releases/download/v15.28/ImgProc_V15.28_Multi_AI.zip)
[![LabLink](https://img.shields.io/badge/Release-LabLink%202.0.0-2ea44f?style=flat-square&logo=github&logoColor=white)](https://github.com/HCLLVHM/labLink/releases/download/v2.0.0/LabLink-2.0.0-portable-20261219.zip)
[![GitHub](https://img.shields.io/badge/GitHub-HCLLVHM-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/HCLLVHM)
[![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)

</div>

---

## 概览

公开项目围绕四类本地工具展开：**批量图像处理**、**局域网文件分享与传输**、**文档自动化**。设计上优先离线可用与低依赖：核心服务使用 Python 标准库 HTTP + SQLite WAL，界面使用 Tkinter 或原生 HTML / JavaScript，按场景选择 PyInstaller 或 Nuitka 打包。

每个项目都附带可核对的信息：功能边界、发布清单、SHA-256 校验、更新记录，以及可以直接讨论实现细节的入口。项目详情与文档汇总在 **[www.labdrop.top](https://www.labdrop.top/)**，版本清单与下载优先见各项目 **GitHub Releases**，历史版本与兼容清单保留在 **[assets.labdrop.top](https://assets.labdrop.top/)**。

## 公开项目

<table>
<tr>
<td width="50%" valign="top">
<a href="https://www.labdrop.top/lanshare.html"><img src="docs/projects/lanshare.png" alt="LanShare 主界面" width="100%" /></a>
<br />
<b>LanShare · 局域网文件共享</b>
<p>把目录变成局域网文件服务：浏览器上传下载、WebDAV 挂载、分片续传、临时分享链接、回收站与审计；单进程 Tkinter，中 / 英 / 越三语，支持 HTTPS 与 mDNS 发现。</p>
<p>
<a href="https://github.com/HCLLVHM/lanshare">仓库</a> ·
<a href="https://github.com/HCLLVHM/lanshare/releases/download/v4.33.1/LanShare-4.33.1.exe">v4.33.1</a> ·
<a href="https://www.labdrop.top/lanshare.html">详情</a> ·
<a href="https://github.com/HCLLVHM/lanshare/discussions">讨论</a>
</p>
</td>
<td width="50%" valign="top">
<a href="https://www.labdrop.top/image-batch-processor.html"><img src="docs/projects/image-batch-processor.png" alt="图片批处理器主界面" width="100%" /></a>
<br />
<b>图片批处理器 · 批量改图与 AI 裁切</b>
<p>批量改尺寸、五种裁切策略、增强、水印与格式转换；本地算法开箱即用，可选 YOLO + Segment Anything 智能裁切。单文件 Python + Tkinter，中 / 英 / 越三语，475 项单元测试。</p>
<p>
<a href="https://github.com/HCLLVHM/image-batch-processor">仓库</a> ·
<a href="https://github.com/HCLLVHM/image-batch-processor/releases/download/v15.28/ImgProc_V15.28_Multi_Lite.exe">V15.28</a> · <a href="https://github.com/HCLLVHM/image-batch-processor/releases/download/v15.28/ImgProc_V15.28_Multi_AI.zip">V15.28 AI 版</a> ·
<a href="https://github.com/HCLLVHM/image-batch-processor/blob/main/docs/%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E.md">使用说明</a> ·
<a href="https://github.com/HCLLVHM/image-batch-processor/discussions">讨论</a>
</p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://www.labdrop.top/teardown-report-generator/"><img src="docs/projects/teardown-report-generator.png" alt="拆机报告生成器界面" width="100%" /></a>
<br />
<b>拆机报告生成器 · 照片与 Excel 生成 PPTX</b>
<p>按 SN 对照片文件夹与 Excel 记录分组，再映射到 PPTX 模板占位符；离线桌面程序 + CLI 双形态，支持单文件 exe 与模板复用。</p>
<p>
<a href="https://github.com/HCLLVHM/teardown-report-generator">仓库</a> ·
<a href="https://github.com/HCLLVHM/teardown-report-generator/releases/download/v1.4.0/teardown-report-generator-v1.4.0.zip">v1.4.0</a> ·
<a href="https://www.labdrop.top/teardown-report-generator/">项目主页</a> ·
<a href="https://github.com/HCLLVHM/teardown-report-generator/discussions">讨论</a>
</p>
</td>
<td width="50%" valign="top">
<b>LabLink · 局域网文件传输与协作</b>
<p>2.0.0 完成 WebView 界面迁移：hub / client 双角色、配对审批、Web 管理台与多语言界面；提供 Windows 便携包，支持直连局域网传输。</p>
<p>
<a href="https://github.com/HCLLVHM/labLink/releases/download/v2.0.0/LabLink-2.0.0-portable-20261219.zip">2.0.0 便携包</a> ·
<a href="https://github.com/HCLLVHM/labLink/releases/tag/v2.0.0">GitHub Release</a> ·
<a href="https://github.com/HCLLVHM/labLink">仓库</a>
</p>
</td>
</tr>
</table>

## 当前版本

| 项目 | 最新版本 | 获取 |
| --- | --- | --- |
| 图片批处理器 | V15.28 | [Windows Lite](https://github.com/HCLLVHM/image-batch-processor/releases/download/v15.28/ImgProc_V15.28_Multi_Lite.exe) · [AI 版](https://github.com/HCLLVHM/image-batch-processor/releases/download/v15.28/ImgProc_V15.28_Multi_AI.zip) · [GitHub Release](https://github.com/HCLLVHM/image-batch-processor/releases/tag/v15.28) |
| LabLink | 2.0.0 | [便携包](https://github.com/HCLLVHM/labLink/releases/download/v2.0.0/LabLink-2.0.0-portable-20261219.zip) · [GitHub Release](https://github.com/HCLLVHM/labLink/releases/tag/v2.0.0) |
| LanShare | 4.33.1 | [下载](https://github.com/HCLLVHM/lanshare/releases/download/v4.33.1/LanShare-4.33.1.exe) · [GitHub Release](https://github.com/HCLLVHM/lanshare/releases/tag/v4.33.1) |
| 拆机报告生成器 | 1.4.0 | [下载](https://github.com/HCLLVHM/teardown-report-generator/releases/download/v1.4.0/teardown-report-generator-v1.4.0.zip) · [GitHub Release](https://github.com/HCLLVHM/teardown-report-generator/releases/tag/v1.4.0) |

> 发布文件均附 SHA-256 校验；公开版本优先通过 GitHub Releases 分发，历史版本与兼容清单仍保留在 assets.labdrop.top。

## 技术栈

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![Tkinter](https://img.shields.io/badge/Tkinter-FFD43B?style=flat-square&logo=python&logoColor=black)
![HTML/CSS](https://img.shields.io/badge/HTML%2FCSS-E34F26?style=flat-square&logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![YOLO/SAM](https://img.shields.io/badge/YOLO%20%2B%20SAM-111827?style=flat-square)
![PyInstaller](https://img.shields.io/badge/PyInstaller-2B2B2B?style=flat-square)
![Nuitka](https://img.shields.io/badge/Nuitka-2B2B2B?style=flat-square)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Cloudflare R2](https://img.shields.io/badge/Cloudflare%20R2-F38020?style=flat-square&logo=cloudflare&logoColor=white)
![Windows](https://img.shields.io/badge/Windows-0078D6?style=flat-square&logo=windows&logoColor=white)

## 工程笔记与讨论

这些是当前公开项目中值得继续讨论的问题，欢迎在对应仓库的 **Discussions** 里补充场景或方案：

- **单进程局域网服务**：HTTP / SSE、SQLite WAL 与 mDNS / UDP 发现在同一进程内协作；并发上传与下载之间的锁粒度如何取舍？→ [LanShare Discussions](https://github.com/HCLLVHM/lanshare/discussions)
- **可续传上传与本地文件模型**：浏览器上传与 WebDAV 共享同一棵文件树，分片续传如何保证幂等？临时分享链接的权限边界、回收站与审计的一致性如何设计？→ [LanShare Discussions](https://github.com/HCLLVHM/lanshare/discussions)
- **批量图像处理流水线**：尺寸调整、裁切、增强、水印与格式转换如何在批处理中保持状态一致？五种裁切策略如何取舍，YOLO + SAM 调用链怎样组织？→ [Image Batch Processor Discussions](https://github.com/HCLLVHM/image-batch-processor/discussions)
- **PPTX 排版自动化**：图片与 Excel 记录按 SN 分组后如何稳定映射到模板占位符？图片旋转缩放、批量导出失败恢复与报告结构扩展如何做得更可靠？→ [Teardown Report Generator Discussions](https://github.com/HCLLVHM/teardown-report-generator/discussions)

## GitHub 数据

<p align="center">
  <img height="150" src="https://github-readme-stats.vercel.app/api?username=HCLLVHM&show_icons=true&hide_border=true" alt="GitHub stats" />
  <img height="150" src="https://github-readme-stats.vercel.app/api/top-langs/?username=HCLLVHM&layout=compact&hide_border=true" alt="Top languages" />
  <img height="150" src="https://streak-stats.demolab.com?user=HCLLVHM&hide_border=true" alt="GitHub streak" />
</p>

## 最近更新

- **2026-12-19** · 多款程序更新：LanShare 4.33.1、拆机报告生成器 1.4.0、图片批处理器 V15.28 AI 版与 LabLink 2.0.0 便携包已发布到 GitHub Releases（历史版本保留在 [assets.labdrop.top](https://assets.labdrop.top/)）
- **2026-12** · [LabLink 2.0.0](https://github.com/HCLLVHM/labLink/releases/tag/v2.0.0)：WebView 界面迁移，hub / client 双角色、配对审批、Web 管理台与多语言界面，提供 Windows 便携包
- **2026-12** · [图片批处理器 V15.28](https://github.com/HCLLVHM/image-batch-processor/releases/download/v15.28/ImgProc_V15.28_Multi_Lite.exe)：最新构建上线，Lite 与 AI 完整版均可从 [GitHub Releases](https://github.com/HCLLVHM/image-batch-processor/releases/tag/v15.28) 获取与校验
- **2026-12** · [拆机报告生成器 v1.4.0](https://github.com/HCLLVHM/teardown-report-generator/releases/download/v1.4.0/teardown-report-generator-v1.4.0.zip)：照片文件夹 + Excel 批量生成 PPTX，附单文件 exe 与 [项目主页](https://www.labdrop.top/teardown-report-generator/)
- **2026-12** · [LanShare 4.33.1](https://github.com/HCLLVHM/lanshare/releases/download/v4.33.1/LanShare-4.33.1.exe)：Windows 单文件 exe 发布，网页端、WebDAV、分片续传与回收站集成在单进程中
- **2026** · 项目文档站上线：[www.labdrop.top](https://www.labdrop.top/) 提供中英文项目页、使用说明与发布记录；下载与版本清单优先通过 GitHub Releases 分发，历史版本保留在 R2 发布通道

## 参与讨论

- 使用场景、实现细节与改进建议：各仓库的 **Discussions**（见上方项目卡片与工程笔记）
- 可复现的问题与缺陷：各仓库的 **Issues**
- 下载、版本清单与 SHA-256：各项目 **GitHub Releases**；历史版本与兼容清单：[assets.labdrop.top](https://assets.labdrop.top/)
- 项目文档与发布记录：[www.labdrop.top](https://www.labdrop.top/)

<div align="center">
<sub>HCLStudio · 本地工具与局域网服务</sub>
</div>
