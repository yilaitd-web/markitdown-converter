# MarkItDown 转换器 / MarkItDown Converter

一键将 PDF、Word、PowerPoint、Excel、图片（含 OCR）、音频等文件批量转换为 Markdown 的 Windows 桌面工具。
A Windows desktop tool that batch-converts PDF, Word, PowerPoint, Excel, images (with OCR), audio and more into Markdown.

> 基于微软开源项目 [MarkItDown](https://github.com/microsoft/markitdown)（MIT 协议）构建。
> Built on Microsoft's open-source [MarkItDown](https://github.com/microsoft/markitdown) under the MIT license.

## ✨ 功能特性 / Features

- 📄 支持 PDF / DOCX / PPTX / XLSX / 图片（含 OCR）/ 音频 / HTML / CSV 等多种格式 / PDF, DOCX, PPTX, XLSX, images (with OCR), audio, HTML, CSV and more
- 📁 支持批量转换整个文件夹 / Batch-convert entire folders
- 🖥️ 图形界面，免命令行操作 / GUI, no command line required
- 🌐 完全离线运行，无需联网（OCR 语言包除外）/ Fully offline (except OCR language packs)

## 📂 源码结构 / Source Code

本仓库包含完整源代码，基于 Python 3.12 + customtkinter 构建。
The complete source code is included. The app is built with Python 3.12 + customtkinter.

```
src/                    应用源代码 / Application source
├── markitdown_gui.py   主程序：图形界面 + --worker 后台转换进程 / Main GUI + worker process
├── update.pyw          更新器与日志中心（--view 仅打开日志中心）/ Updater & log center
├── logtools.py         日志导出工具（TXT/PDF，纯标准库）/ Log export utilities (stdlib-only)
└── app.ico             程序图标 / Application icon
installer/setup.iss     Inno Setup 安装包构建脚本 / Installer build script (Inno Setup)
launch.bat              开发用启动器（无控制台窗口）/ Dev launcher (no console)
requirements.txt        Python 依赖清单 / Python dependencies
```

## 🔧 自行构建 / Building from Source

1. 安装 Python 3.12（64 位）/ Install Python 3.12 (64-bit)
2. 安装依赖 / Install dependencies：

   ```bash
   pip install -r requirements.txt
   ```

3. 开发模式运行 / Run in dev mode：双击 `launch.bat`（或执行 `pythonw src/markitdown_gui.py`）
   Double-click `launch.bat` (or run `pythonw src/markitdown_gui.py`)

4. 打包安装包 / Build the installer：
   - 安装 [Inno Setup](https://jrsoftware.org/isdl.php) / Install [Inno Setup](https://jrsoftware.org/isdl.php)
   - 将 `src/` 下全部文件与使用说明书 PDF 放入 `installer/src/` / Copy everything under `src/` plus the user-manual PDF into `installer/src/`
   - 离线依赖（可选）：下载 Python 3.12 离线安装包及 `pip download -r requirements.txt` 得到的 wheels，放入 `installer/src/redist/` 与 `installer/src/wheels/`
     Offline deps (optional): fetch the Python 3.12 offline installer and wheels via `pip download -r requirements.txt` into `installer/src/redist/` and `installer/src/wheels/`
   - 用 Inno Setup 编译 `installer/setup.iss` / Compile `installer/setup.iss` with Inno Setup

## 📥 下载安装 / Download & Install

1. 在 [GitHub Releases](https://github.com/yilaitd-web/markitdown-converter/releases) 选择版本，从 **Assets** 下载安装包（`.exe`）。<br>
   Choose a release on GitHub Releases and download the Windows installer (`.exe`) from **Assets**.
2. 运行前，按下方说明核对该版本的安装包。<br>
   Before running the installer, verify it against the same release as described below.
3. 确认文件来源和校验结果无误后，双击安装包并按向导操作。<br>
   Once you trust the source and the checksum matches, double-click the installer and follow the wizard.

## 🔐 安装包完整性验证 / Integrity Verification

### SHA-256

以 [v1.2.2](https://github.com/yilaitd-web/markitdown-converter/releases/tag/v1.2.2) 为例，在安装包所在文件夹打开 PowerShell，运行以下命令。其他版本请替换为实际下载的文件名。<br>
For [v1.2.2](https://github.com/yilaitd-web/markitdown-converter/releases/tag/v1.2.2), open PowerShell in the download folder and run the command below. For other versions, substitute the exact installer filename.

```powershell
Get-FileHash .\MarkItDownConverter_Setup_v1.2.2.exe -Algorithm SHA256
```

将输出中的 `Hash` 与**同一版本发布页上该安装包的 SHA-256** 逐位比对，字母大小写不影响结果。若不一致，请勿运行安装包。<br>
Compare the full `Hash` value with the **SHA-256 for that installer on the same release page**. Letter case does not matter. If the values differ, do not run the installer.

> 仓库根目录的 [`SHA256SUMS.txt`](./SHA256SUMS.txt) 只列出 v1.1.4 的文件，不能用于校验 v1.2.2。<br>
> The repository's [`SHA256SUMS.txt`](./SHA256SUMS.txt) lists only v1.1.4 files. It does not cover v1.2.2.

### GPG 签名 / GPG signatures

仅当校验表列出所下载的文件，且有对应的签名文件时，才适用以下步骤。v1.2.2 的发布附件未提供独立的 GPG 签名，请使用上面的 SHA-256 校验。<br>
Use these steps only if a checksum manifest lists your download and has a matching detached signature. The v1.2.2 release assets do not include a detached GPG signature. Use the SHA-256 instructions above for that release.

以 v1.1.4 为例，先通过可信渠道核对[发布公钥](./keys/release-signing-key.asc)的指纹。将校验表中列出的文件放在仓库根目录，在该目录用装有 GnuPG 和 `sha256sum` 的 Bash 依次运行以下命令。签名验证失败时，请勿继续。<br>
For v1.1.4, confirm the [release key](./keys/release-signing-key.asc) fingerprint through a trusted channel. Place the files listed in the manifest in the repository root and run these commands there in Bash with GnuPG and `sha256sum` installed. Stop if signature verification fails.

```bash
gpg --import keys/release-signing-key.asc
gpg --verify SHA256SUMS.txt.asc SHA256SUMS.txt
sha256sum -c SHA256SUMS.txt
```

> 公钥指纹 / Fingerprint：`EB35 A51D BF23 C7C5 B64E 807A 3CA4 11B8 02EE FF79`

## 🔏 代码签名策略 / Code Signing Policy

SHA-256 用于核对文件内容，GPG 签名用于验证校验表，两者都不是 Windows 发布者签名。构建流程和签名状态见 [SIGNING.md](./SIGNING.md)。<br>
SHA-256 checks file contents. A GPG signature authenticates the checksum manifest against a trusted key. Neither is a Windows publisher signature. See [SIGNING.md](./SIGNING.md) for the build process and signing status.

## 🔒 隐私说明 / Privacy

This program will not transfer any information to other networked systems unless specifically requested by the user or the person installing or operating it.

- 本软件完全离线运行，**不收集、不上传任何个人数据**，不包含任何遥测、分析或跟踪代码。
- 转换过程全部在本地完成，你的文件不会离开你的电脑。
- This software runs **entirely offline**. It collects and uploads **no personal data** and contains no telemetry, analytics or tracking code.
- All conversion happens locally — your files never leave your machine.

## 📖 使用说明 / Documentation

请在对应版本的 [Releases](https://github.com/yilaitd-web/markitdown-converter/releases) 页面查看 **Assets** 下的 PDF 使用说明书。<br>
Look under **Assets** on the corresponding release page for the PDF user guides.

## 📋 系统要求 / Requirements

- Windows 10 / 11（64 位）/ Windows 10 / 11 (64-bit)
- 无需预装 Python / No pre-installed Python

## 📜 开源协议与归属 / License & Attribution

本项目以 [MIT License](./LICENSE) 发布，基于微软 [MarkItDown](https://github.com/microsoft/markitdown)（MIT）构建，感谢原作者与社区。
This project is released under the [MIT License](./LICENSE) and is built on Microsoft's [MarkItDown](https://github.com/microsoft/markitdown) (MIT). Thanks to the original authors and community.

## ⚠️ 免责声明 / Disclaimer

本软件按"原样"提供，不附带任何明示或默示的担保；使用本软件所产生的风险由使用者自行承担。
This software is provided "as is", without warranty of any kind; users assume all risks arising from its use.
