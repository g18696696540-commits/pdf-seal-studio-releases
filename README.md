# 印鉴工坊 · PDF 电子盖章系统（下载页）

本仓库**只发布 Windows 安装包与绿色版**，不包含源代码。

## 下载

请到 [Releases](../../releases) 页面下载最新版本：

| 文件 | 说明 |
| --- | --- |
| `印鉴工坊-Setup-x.y.z.exe` | 安装版，按向导安装，含开始菜单与桌面快捷方式 |
| `印鉴工坊-Portable-x.y.z-win-x64.zip` | 绿色版，解压后直接运行 `PdfSealStudio.exe`，无需安装 |
| `SHA256SUMS.txt` | 安装包与绿色版的 SHA-256 校验值 |

## 系统要求

- Windows 10 / 11，64 位
- 自包含发布，**无需安装 .NET**
- 安装版需要管理员权限；绿色版不需要安装，也不需要管理员权限

## 免费与激活

- 首次启动自动开始**一年免费试用**，期间全部功能开放；
- 到期后输入激活码继续使用，激活完全离线，激活码与机器码绑定；
- 所有文档、印章、签名都在本机处理，不上传任何服务器。

## 赞助支持

如果这个工具帮你省了时间，可以扫码请我喝杯咖啡。**赞助完全自愿，不影响任何功能。**

<table>
  <tr>
    <td align="center"><img src="assets/alipay.png" width="220" alt="支付宝收款码"><br>支付宝</td>
    <td align="center"><img src="assets/wechat.png" width="220" alt="微信支付收款码"><br>微信支付</td>
  </tr>
</table>

## 校验下载

```powershell
Get-FileHash .\印鉴工坊-Setup-x.y.z.exe -Algorithm SHA256
```

与 `SHA256SUMS.txt` 比对一致后再运行。

## 说明

- 本工具不提供 CA 数字证书或可靠电子签名服务；电子印章的法律效力取决于印章备案与内部管理制度。
- 绿色版首次运行可能触发 Windows SmartScreen「未知发布者」，选择「更多信息 → 仍要运行」即可。
