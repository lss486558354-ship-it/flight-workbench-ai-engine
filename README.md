# flight-workbench-ai-engine

飞行编程台（FlightWorkbench）内置 AI 识别引擎的下载仓库。

本仓库不存放程序源码，只通过 Releases 提供引擎分卷：

- Release：`ai-engine-v1`
- 下载清单：`ai-engine.manifest.json`
- 体积：下载约 1.6 GB，解压安装后约 2.7 GB
- 内容：PaddleOCR-json v1.4.1（PP-OCRv5）、RapidOCR-json v0.2.0、detect_server 检测服务、色块/形状/水果/动物/灾情/人脸/小字识别模型

## 使用

在飞行编程台（Electron 版）首次启动时按提示点击「立即下载」，或从菜单「连接 → 下载 AI 识别引擎…」打开下载窗口。工作台会自动下载分卷、校验 SHA-256 并用附带的 7-Zip 解压到 `ai-engine\` 子目录，支持暂停和断点续传。

下载器默认读取应用内置清单；也可以在 `config.json` 中用 `aiDownloadBase` 指向自建镜像，或用 `aiDownloadManifest` 指向本仓库的 `ai-engine.manifest.json` 以获取更新。

## 分卷

每个分卷约 80 MB，manifest 中记录了文件名、大小、SHA-256 以及两个下载地址（`github.com/.../releases/download/...` 直链与 `api.github.com/.../releases/assets/...` API 地址）。

## 版权说明

引擎组件（PaddleOCR-json、RapidOCR-json、detect_server 及兔行 AI 识别模型）版权归浙江兔行科技及相关开源项目作者所有；本仓库仅用于飞行编程台按其原有下载方式获取运行所需资源。如权利人要求下架，请联系仓库所有者。
