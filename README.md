# 印鉴工坊 · Windows 离线 PDF 电子盖章工具（公章 / 骑缝章 / 电子签名 / 日期章 / 批量盖章）

**PdfSealStudio** 是一款运行在 Windows 上的 **PDF 电子盖章软件**：给合同、标书、报价单、验收单盖上**电子公章（合同章）**、**骑缝章**、**手写签名**和**日期章**，支持**批量盖章**、**PDF 合并拆分**、**打印**与**导出图片**。全程**本地离线处理**，印章图片和文档**不上传任何服务器**。

> 免费试用一年，全部功能开放；到期后输入激活码继续使用（永久授权 ¥500，一次性买断）。安装版与**绿色版（免安装）**同时提供。

## About (English)

PdfSealStudio is a Windows desktop app for stamping PDF files with Chinese company seals (电子公章), seam stamps (骑缝章), handwritten signatures and date stamps. It supports batch stamping from CSV, PDF merge / split / rotate / delete pages, printing, PNG/JPG export, and PFX certificate digital signatures. Everything runs fully offline; a portable no-install build is available.

[![Release](https://img.shields.io/github/v/release/g18696696540-commits/pdf-seal-studio-releases?label=最新版本)](../../releases)
[![Downloads](https://img.shields.io/github/downloads/g18696696540-commits/pdf-seal-studio-releases/total?label=下载量)](../../releases)
![Platform](https://img.shields.io/badge/平台-Windows%2010%2F11%20x64-0078D4)
![Offline](https://img.shields.io/badge/联网-完全离线-success)

## 功能详情

### 1. 电子公章 / 合同章（PDF 盖章）

- 导入 PNG / JPG 印章图片，支持透明背景，按 300 / 600 / 1200 DPI 校验清晰度，低于 300 DPI 会提示更换；
- 鼠标拖拽定位、拖角缩放（锁定原始比例）、旋转、透明度调节（默认 92%）；
- **正片叠底**混合模式，模拟真实印泥压在文字上的效果；
- 一枚或多枚印章叠加，逐条管理，支持 **Ctrl+Z / Ctrl+Y 撤销重做**；
- 页面范围写法灵活：`全部`、`奇数页`、`偶数页`、`首页`、`末页`、`1-3,5,7-9`，兼容中文逗号、顿号与「第 1 至 3 页」；
- 位置预设：居中、贴左、贴右、整页自适应。

### 2. 骑缝章（跨页章 / 缝章）

- 一枚章自动**按页切分**，盖在装订侧，跨页拼合成完整印章；
- 每页宽度可**随机微调**，模拟真实纸张厚度差异，避免机械感；
- 支持指定起止页，适合合同、标书、协议等需要**骑缝**的文档。

### 3. 手写签名与日期章

- 签名库：导入手写签名图片，多次复用，支持删除、重命名；
- 日期库：导入日期章图片，快速落款；
- 签名 / 日期与公章使用同一套拖拽、缩放、透明度控制。

### 4. 批量盖章（CSV 驱动）

- 在「批量盖章」窗口导入 CSV，一次处理几十上百份 PDF；
- CSV 列：`input`（必填）、`output`、`pages`（`all/odd/even/first/last/1-3,5`）、`x/y/size`、`seal`、`mode`（`contract` / `seam`）；
- 相对路径按 CSV 所在目录解析；支持 **GBK / UTF-8** 编码（Excel 导出的中文路径不乱码）；
- 处理完成生成 `batch-report-时间.csv`，失败任务可一键**重试失败**；
- 支持全局输出目录、文件名冲突自动加序号，不覆盖已有文件。

### 5. 用印方案（模板）

- 把「哪枚章、盖哪些页、什么位置」保存为方案，下次一键套用；
- 换电脑后按印章名称匹配，缺少的印章会跳过并提示数量。

### 6. 页面工具（PDF 合并 / 拆分 / 整理）

- **合并 PDF**：把多个 PDF 合成一个；
- **提取页面**：按页码范围导出为新 PDF（拆分）；
- **删除页面**：移除不需要的页；
- **旋转页面**：顺时针 / 逆时针 90°；
- **插入空白页**：在当前页后插入同尺寸空白页，方便补签字页。

### 7. 输出质量与安全

- 印章像素与源图完全一致，**无重采样、无有损压缩**；
- 始终**另存为新文件**，不覆盖原始 PDF；
- 输出文件写入 **SHA-256**，可在完成窗口核对；
- 原文档加密时，可勾选「输出保持相同的打开密码」；
- 可选择是否写入 Producer 标识。

### 8. 打印与导出图片

- **打印**：按当前盖章设置生成临时 PDF，再交给 Windows 打印；未落章时禁止打印，避免误打原文件；
- **导出图片**：150 / 300 / 600 DPI，PNG 或 JPG，适合归档、邮件发送、系统上传。

### 9. 证书数字签名（PFX）

- 使用 PFX / P12 证书对 PDF 做 **PKCS#7 数字签名**，可填写签名原因、签署地点、联系方式；
- 支持 **RFC 3161 时间戳**（可选），满足需要可信时间证明的流程；

### 10. 盖章记录（合规留痕）

- 每次导出记录：时间、操作人、原始文件与输出文件路径、印章名称、页码范围、盖章次数、输出 SHA-256、成功/失败原因；
- 可导出 CSV 备查，满足内部用印登记需求。

### 11. 安全与隐私

- **完全离线**：不联网、不上传、不写云端；
- 印章、签名、日期图片存放在 `%LOCALAPPDATA%\PdfSealStudio`，仅在本机读取；
- 不把印章图片写入 PDF 元数据；临时文件在输出完成后立即删除；
- 卸载默认保留印章库与记录，避免误删。

## 适用场景

合同盖章 · 标书 / 投标文件 · 报价单 · 验收单 · 证明文件 · 内部审批单 · 需要骑缝章的多页协议 · 批量盖章的行政 / 财务 / 销售文档

## 常见问题（FAQ）

**Q：怎么给 PDF 盖公章？**
打开 PDF → 从印章库选章 → 在页面上拖到位置、调大小和透明度 → 选择页码范围 → 「导出盖章 PDF」。

**Q：骑缝章怎么盖？**
切到「骑缝」模式，选章、设定起止页，软件会把一枚章按页切分并盖在装订侧，打印后跨页拼合。

**Q：支持批量盖章吗？**
支持。用「批量盖章」导入 CSV，可一次处理大量 PDF，并输出成功/失败报告。

**Q：需要联网吗？会上传合同吗？**
不需要联网，所有处理都在本机完成，文档和印章不会离开这台电脑。

**Q：免费吗？**
首次启动自动开始**一年免费试用**，全部功能开放；满一年后输入激活码继续使用，激活离线完成、与机器码绑定。

**Q：支持 macOS / Linux 吗？**
目前只支持 Windows 10 / 11（64 位）。

**Q：印章图片有什么要求？**
PNG（推荐透明背景）或 JPG；建议 600 DPI 以上，软件会按 300 / 600 / 1200 DPI 校验并提示。

**Q：绿色版需要安装吗？**
不需要。解压后直接运行 `PdfSealStudio.exe`，无需管理员权限、无需安装 .NET。

**Q：盖章后的 PDF 还能编辑印章吗？**
输出是扁平化 PDF，印章已和页面内容合并，不能单独选中或移动；需要调整时请改完重新导出。

**Q：印章会变模糊吗？**
不会。印章按原始像素直贴，不重采样、不做有损压缩，导出分辨率取决于你的印章图片本身。

**Q：支持多大的 PDF？**
常规几十页合同无压力；数百页的大文件建议 8 GB 内存，导出前可先用「页面工具」拆分。

**Q：和 Adobe Acrobat 有什么区别？**
本工具只做「盖章 + 页面整理 + 打印/导图」，不做 PDF 编辑、Office 转换、压缩、加密等 Acrobat 类功能，体积小、离线、按印章流程设计。

**Q：印章图片从哪里来？**
用实体章在白纸上盖章后扫描或拍照，建议 600 DPI 以上；白底扫描件可在设置里开启「强制抠白底」后重新导入，导入时也会自动裁掉四周透明留白。

## 下载与安装

到 [Releases](../../releases) 页面下载最新版本（当前 **2.3.1**）：

| 文件 | 说明 |
| --- | --- |
| `PdfSealStudio-Setup-2.3.1.exe` | 安装版，含开始菜单与桌面快捷方式，需管理员权限 |
| `PdfSealStudio-Portable-2.3.1-win-x64.zip` | 绿色版，解压即用，无需安装 |
| `SHA256SUMS.txt` | 安装包与绿色版的 SHA-256 校验值 |

```powershell
Get-FileHash .\PdfSealStudio-Setup-2.3.1.exe -Algorithm SHA256
```

与 `SHA256SUMS.txt` 比对一致后再运行。绿色版首次运行如遇 SmartScreen「未知发布者」，选择「更多信息 → 仍要运行」。

## 系统要求

- Windows 10 / 11，64 位
- 自包含发布，**无需安装 .NET**
- 处理数百页大文件时建议 8 GB 内存

## 技术栈

WPF · C# · .NET 8 · PDFsharp · PDFium · SkiaSharp · win-x64 自包含发布（无需安装 .NET）

## 赞助支持

如果这个工具帮你省了时间，可以扫码请我喝杯咖啡。**赞助完全自愿，不影响任何功能。**

<table>
  <tr>
    <td align="center"><img src="assets/alipay.png" width="220" alt="支付宝收款码"><br>支付宝</td>
    <td align="center"><img src="assets/wechat.png" width="220" alt="微信支付收款码"><br>微信支付</td>
  </tr>
</table>

## 说明

- 本仓库只发布 Windows 安装包与绿色版，**不包含源代码**；
- 本工具不提供 CA 数字证书或可靠电子签名服务；电子印章的法律效力取决于印章备案与内部管理制度；
- 请仅对有权使用的文档与印章进行操作。

---

**关键词**：PDF盖章、PDF盖章工具、PDF 电子印章、电子公章、合同章、骑缝章、跨页章、手写签名、日期章、批量盖章、PDF 合并、PDF 拆分、提取页面、删除页面、旋转页面、PDF 打印、PDF 转图片、数字签名、PFX 证书、离线盖章、免安装绿色版、Windows 桌面工具、WPF、.NET 8、免费试用。

**Keywords**: PDF stamping tool for Windows, electronic company seal, Chinese seal stamp, seam stamp, batch PDF stamping, digital signature, PDF merge/split, offline, portable, no installation, WPF, .NET 8, free trial.
