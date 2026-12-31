# 轻记（Qingji）1.0.4

Windows 上的轻量 Markdown 记事本。纯 Rust 全自绘：不用 WebView2、不用 Electron，双击即开，首屏约 70ms。

## 下载

| 文件 | 大小 | SHA256 |
| --- | --- | --- |
| [`Qingji-1.0.4-setup.exe`](https://github.com/zqan/qingji-release/releases/download/v1.0.4/Qingji-1.0.4-setup.exe) | 5,457,768 字节 | `1456337febde4aa9d860f18cc341e4118038c27d282d1787bd0f373373f6287e` |

- 原始直链：<https://github.com/zqan/qingji-release/releases/download/v1.0.4/Qingji-1.0.4-setup.exe>
- 代理直链：<https://ghproxy.io/https://github.com/zqan/qingji-release/releases/download/v1.0.4/Qingji-1.0.4-setup.exe>
- 校验文件：<https://github.com/zqan/qingji-release/releases/download/v1.0.4/Qingji-1.0.4-setup.exe.sha256>
- 发行页：<https://github.com/zqan/qingji-release/releases/latest>

下载后可以先核对哈希：

```powershell
Get-FileHash "$env:USERPROFILE\Downloads\Qingji-1.0.4-setup.exe" -Algorithm SHA256
```

## 自动更新清单

- [update-qingji-win.json（ghproxy 代理）](https://ghproxy.io/https://raw.githubusercontent.com/zqan/xiaogongju/main/update-qingji-win.json) · [GitHub 原始直链](https://raw.githubusercontent.com/zqan/xiaogongju/main/update-qingji-win.json)
- 轻记客户端读取 GitHub Pages 升级站 `zqan/xiaogongju` 的 `update-qingji-win.json` 获取最新版本、安装包地址、大小与 SHA256；清单读取按 GitHub Pages → ghproxy.io 代理 raw → GitHub raw 直连 三级回退；下载优先走 ghproxy.io 代理直链、失败回退 GitHub 原始直链。

## 系统要求

- Windows 10 x64 及以上（Win7/8 不支持，缺 `api-ms-win-core-synch-l1-2-0.dll`）
- 无需 .NET、无需 WebView2、无需联网

## 安装

双击运行，一路下一步即可。安装包会做这几件事：

- 装到 `C:\Program Files\轻记\轻记-rs.exe`，可选桌面图标
- 勾选「关联」后，10 种常见文本格式（8 种 Markdown + `.txt` `.text`）默认用轻记打开，但**文件图标全部保持系统默认**
- 注册进 Windows「默认应用」，可在「按文件类型指定默认应用」里选到轻记
- 给**任意文件**的右键菜单加一条「用轻记编辑」（`.log` `.ini` `.json`、无扩展名的文件都有）
- 工具栏「设置」里可勾选 36 种常见文本扩展名，也能手填任意扩展名，勾选即时生效

静默安装（脚本里用）：

```powershell
& ".\Qingji-1.0.4-setup.exe" /VERYSILENT /SUPPRESSMSGBOXES /NORESTART /TASKS="desktopicon,assoc,ctxmenu"
```

卸载：「设置 → 应用」里找「轻记」，或运行 `C:\Program Files\轻记\unins000.exe`。右键菜单和文件关联会一起清掉，文档不动。

## 关于签名

安装包和主程序都用**自签名证书**签名（`CN=Qingji Studio`），不是公共 CA 签发，首次运行 Windows 可能提示「未知发布者」，点「仍要运行」即可，之后不再提示。

## 功能

- **macOS 浅色风格界面**：浅灰画布、圆角白纸与柔和投影、系统蓝强调色、圆角工具条与浮层、细滚动条
- **文本 / 代码双模式**：文本模式按 Markdown 排版、A4 纸张分页；代码模式整篇按专业代码编辑器展示——行号槽、语法高亮、当前行高亮、代码折叠、连续白底滚动不分页；打开常见源码/配置文件自动进入代码模式，`.md`/`.txt` 保持文本模式
- **代码高亮与颜色显示**：文本模式编辑时颜色文字按所选颜色显示、行内代码保持强调色、代码块编辑继续语法着色；导出 HTML 的代码块带语法配色
- **编辑器右键菜单**：系统原生菜单，含撤销/重做、剪切/复制/粘贴/删除、全选、查找替换；文本模式「格式」子菜单，代码模式行注释、复制/删除/上下移行、配对括号跳转
- **编辑增强**：括号/引号自动配对、自动缩进与缩进风格识别、逐步撤销重做、全文查找/替换（区分大小写、整词、正则）、跳行、按词移动、整行与多行操作、匹配项高亮
- **Markdown 渲染**：标题、列表、任务、表格、代码高亮、行内/块级公式、分栏、24 色字色与自定义色号
- **编码原样写回**：UTF-8 / UTF-8 BOM / GBK / UTF-16 LE·BE，老 txt 打开不乱码
- **导出**：单文件 HTML（公式图片内嵌、代码带语法配色）、A4 分页 PDF（正文可选可搜）
- **自动更新**：工具栏「更新」从 GitHub Pages 升级站读取版本清单，一键下载、校验 SHA-256 并静默安装
- **桌面集成**：中文输入法、未保存提示、设置面板管文件关联、拖入文件打开

## 更新记录

**1.0.4**（2026-12-31）— 新增自动更新（GitHub Pages 清单 `update-qingji-win.json`，ghproxy 代理下载 + SHA-256 校验）；编辑器内部右键菜单对标主流编辑器；代码高亮与按颜色显示完善（源码文件自动进入代码模式、编辑态颜色文字与行内代码上色、代码块编辑保留高亮、HTML 导出代码带语法配色；升级清单增加 ghproxy 代理 raw 兜底，GitHub Pages 不可达时仍可检查更新）。

**1.0.3**（2026-12-30）— 界面按 macOS 浅色风格重做；补齐 1.0.2 之后的 13 批编辑器增强：查找替换支持大小写/整词/正则、括号配对跳转与高亮、编辑内逐步撤销重做、右键菜单撤销/重做、多行移动与复制、选区整行操作、缩进风格自动识别、智能回车与自动缩进等；新增 GitHub 发布渠道。

**1.0.2**（2026-12-22）— 修复空 txt 点白色页面空白处无法粘贴（含 Markdown 表格）的问题；修复编辑 txt 时输入中文后点击段间或段落下方空白插入新段导致程序闪退的问题。

## 授权协议

本成品库的全部内容按 [个人自用许可](LICENSE) 发布：可以自用，不能转发、推广、商用或修改后再分发；软件按现状提供，不附带担保。