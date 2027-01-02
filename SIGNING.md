# 代码签名策略 / Code Signing Policy

## Windows 安装包 / Windows installers

[GitHub Actions 工作流](./.github/workflows/build-installer.yml) 从本仓库的源代码构建 Windows 安装包（`.exe`）。当前工作流未启用 SignPath 签名步骤。<br>
The [GitHub Actions workflow](./.github/workflows/build-installer.yml) builds Windows installers (`.exe`) from this repository's source code. The SignPath signing step is disabled in the current workflow.

## 按版本验证 / Release-specific verification

请以对应版本的发布说明和附件为准。[v1.2.2](https://github.com/yilaitd-web/markitdown-converter/releases/tag/v1.2.2) 的发布说明提供了安装包的 SHA-256。仓库中的 [GPG 签名](./SHA256SUMS.txt.asc) 对应 [v1.1.4 校验表](./SHA256SUMS.txt)，不覆盖 v1.2.2 安装包。<br>
Check the release notes and assets for your version. The [v1.2.2 release notes](https://github.com/yilaitd-web/markitdown-converter/releases/tag/v1.2.2) provide the installer's SHA-256. The [detached GPG signature](./SHA256SUMS.txt.asc) is for the [v1.1.4 checksum manifest](./SHA256SUMS.txt), not the v1.2.2 installer.

文件校验不能代替 Windows 代码签名。若要查看安装包的 Windows 签名状态，请在文件所在目录打开 PowerShell，运行以下命令（以 v1.2.2 为例），查看 `Status` 和 `SignerCertificate`。<br>
File integrity checks do not replace Windows code signing. To inspect the installer's Windows signature, run this command in PowerShell from the download folder and review `Status` and `SignerCertificate`. This example uses v1.2.2.

```powershell
Get-AuthenticodeSignature .\MarkItDownConverter_Setup_v1.2.2.exe | Format-List Status, SignerCertificate
```

## 团队角色 / Team Roles

单人维护项目 / Single-maintainer project：

- **提交者与审查者 / Committers and Reviewers**：[yilaitd-web](https://github.com/yilaitd-web)
- **批准者 / Approvers**：[yilaitd-web](https://github.com/yilaitd-web) — 每次签名请求须经维护者本人明确批准。/ Every signing request requires explicit approval by the maintainer.
- 所有外部 Pull Request 须经维护者审查后方可合并。/ All external pull requests are reviewed by the maintainer before merging.

## 隐私政策 / Privacy Policy

This program will not transfer any information to other networked systems unless specifically requested by the user or the person installing or operating it.

本软件完全离线运行，不收集、不上传任何个人数据；详见 [README 隐私说明](./README.md#-隐私说明--privacy)。

## 分发渠道 / Distribution

- 官方下载渠道仅为 [GitHub Releases](https://github.com/yilaitd-web/markitdown-converter/releases)。
- The only official distribution channel is [GitHub Releases](https://github.com/yilaitd-web/markitdown-converter/releases).
