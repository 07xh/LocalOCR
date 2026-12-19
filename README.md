<div align="center">

# LocalOCR

**离线优先的本地 OCR 引擎、回环鉴权 HTTP API 与数据标注/微调工作台（v0.2.0）**

[![LocalOCR regression and real RapidOCR inference](https://github.com/07xh/LocalOCR/actions/workflows/ocr-tests.yml/badge.svg)](https://github.com/07xh/LocalOCR/actions/workflows/ocr-tests.yml)
[![Windows portable EXE build and smoke test](https://github.com/07xh/LocalOCR/actions/workflows/windows-exe.yml/badge.svg)](https://github.com/07xh/LocalOCR/actions/workflows/windows-exe.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-Loopback%20API-009688?logo=fastapi&logoColor=white)

[项目简介](#项目简介) · [核心特性](#核心特性) · [架构与目录结构](#架构与目录结构) · [快速开始](#快速开始) · [HTTP API 与命令行](#http-api-与命令行) · [模型微调与评测](#模型微调与评测) · [相关文档](#相关文档)

</div>

---

## 项目简介

`LocalOCR`（包名 `localocr-lab`）是一个独立开源的本地图像 OCR、鉴权回环 API 与标注训练工作台项目，与既有私有仓库完全分离（不依赖也不修改 `campus-toolkit/tk_tool`）。

核心目标是在完全可控的本机环境中完成**用户有权处理的图像识别**、**为外部程序提供标准本地 HTTP API**，以及**构建可人工审核的训练集以支持自有 PaddleOCR 模型微调与独立评测**。

## 核心特性

### 1. 双后端本地识别与回环 API
- **双 OCR 引擎**：支持 **RapidOCR 3.x / ONNX**（已在 GitHub Actions Linux / Windows 真模型推理通过）与 **Tesseract OCR**（支持本地 `tesseract.exe` 识别）。
- **回环鉴权 FastAPI 服务**：仅绑定 `127.0.0.1:18765`，要求持久化随机 `X-API-Key`；支持 Base64 编码的 PNG / JPEG / WEBP / BMP / TIFF 图片输入。
- **离线环境诊断**：内置 `doctor` 命令与工作台「环境诊断」面板，检查 SQLite、数据目录、前端资源、OCR 后端与 ONNX 模型数量（诊断输出不含 API Key 或绝对路径）；`doctor --deep` 会使用程序生成的合成英文图实际执行一次本地 RapidOCR 推理。

### 2. 数据集管理与内置标注工作台
- **本地 SQLite 与原图管理**：自动将原图标准化为 PNG 保存，支持重复图片去重、人工审核状态、乐观锁版本冲突保护及 `train` / `val` / `test` 显式数据集划分。
- **浏览器标注界面**：访问 `http://127.0.0.1:18765/studio`，支持图片导入、预览、鼠标框选、OCR 预标注建议、手动纠错、保存与人工审核；**模型猜测不会自动写入真值**，仅人工审核通过的样本参与默认导出。
- **多格式训练集导出**：支持原 JSONL ZIP，以及标准 **PaddleOCR 文字检测集**（`GET /v1/datasets/export/paddle-det`）与按四点框矫正裁剪的 **PaddleOCR 文字识别集**（`GET /v1/datasets/export/paddle-rec`，输出 `rec_gt_train.txt`、`rec_gt_val.txt`、`rec_gt_test.txt`）。

### 3. 本地 PaddleOCR 微调、断点续训与独立评测
- **本地微调与断点续训**：工作台底部集成「本地模型训练」面板，通过直连本机 `tools/train.py`（不经过 Shell）调用官方 PaddleOCR 进行微调；支持配置预检、实时日志、取消任务、历史任务查询、产物登记（记录路径/哈希/来源，**不自动替换运行中的 RapidOCR 模型**）以及从 `latest` 或 `best_accuracy` 检查点断点续训。
- **已审核测试集直测与报告导出**：提供 `POST /v1/evaluation/reviewed-test` 直接对独立 `test` 集文字框裁剪进行本地 OCR 实测（分批或批量汇总），计算加权 CER、整行精确匹配率与耗时，并支持导出不含原图与参考文本的 JSON 评测报告；亦支持基于外部 `predictions.jsonl` 与 `rec_gt_test.txt` 对照评估。

## 架构与目录结构

```mermaid
flowchart LR
    UI["本地标注工作台 (/studio)"] -->|"X-API-Key"| API["FastAPI 回环服务 (127.0.0.1:18765)"]
    Ext["外部本地程序 / CLI"] -->|"X-API-Key"| API
    API --> Engine["engine.py (RapidOCR / Tesseract)"]
    API --> Dataset["dataset.py (SQLite + PNG + 审核/导出)"]
    API --> Train["training.py (本机 PaddleOCR 微调与续训)"]
    API --> Eval["evaluation.py / live_evaluation.py (CER & 精确匹配评测)"]
```

```text
LocalOCR/
├── localocr/
│   ├── api.py             # 鉴权 HTTP API、数据集接口、评测接口与内嵌工作台托管
│   ├── cli.py             # localocr 命令行入口（studio / serve / key / engines / recognize / doctor）
│   ├── engine.py          # RapidOCR / Tesseract 双后端封装
│   ├── dataset.py         # SQLite 元数据、原图存储、去重、审核与版本冲突保护
│   ├── paddle_export.py   # PaddleOCR 检测集导出
│   ├── rec_export.py      # PaddleOCR 识别集四点矫正裁剪与导出
│   ├── training.py        # 本机 PaddleOCR 微调任务管理、历史登记与断点续训
│   ├── evaluation.py      # 基于 predictions.jsonl 的独立测试集评估
│   ├── live_evaluation.py # 已审核 test 集分批本地 OCR 实测
│   ├── doctor.py          # 离线环境诊断与 --deep 推理链路自检
│   ├── image_io.py        # 图片安全解码
│   ├── settings.py        # 本机配置路径与 API Key 管理
│   └── web/               # HTML / CSS / JS 本地标注与训练工作台
├── scripts/               # Windows 安装启动脚本、EXE 打包入口与烟雾测试脚本
├── tests/                 # API、引擎、数据集、导出、训练/续训与评测回归测试
├── samples/               # 无个人信息的演示图片（sample.png）
├── docs/                  # API 文档、模型部署、路线图、审计修正与开源来源
└── pyproject.toml         # Python 包元数据与可选依赖
```

## 快速开始

### 方式一：Windows 源码一键安装（推荐 Windows 10/11，Python 3.10+）

在仓库根目录打开 PowerShell 执行：

```powershell
powershell -ExecutionPolicy Bypass -File .\scripts\install_windows.ps1
.\scripts\start_windows.bat
```

脚本会自动创建 `.venv`、安装依赖并打开工作台 `http://127.0.0.1:18765/studio`。随后在另一个 PowerShell 窗口获取本地 API Key 并粘贴到网页顶部连接栏：

```powershell
.\.venv\Scripts\python.exe -m localocr key
```

> [!NOTE]
> - API Key 持久化保存在 `%LOCALAPPDATA%\LocalOCR\auth.json`，数据集默认位于 `%LOCALAPPDATA%\LocalOCR\dataset\`。前端仅将 Key 保存在当前标签页的 `sessionStorage`，不上传外网。
> - RapidOCR 首次安装需包源可达以拉取模型文件，请在联网完成初始化后再做断网启动验收。
> - 如需改用 Tesseract 后端，可执行 `py -3 -m venv .venv` 后运行 `.\.venv\Scripts\python.exe -m pip install -e ".[tesseract]"`，并另行安装 `tesseract.exe`（加入 `PATH` 且配置语言包）。

### 方式二：Windows 便携 EXE（GitHub Actions 构建产物）

仓库提供 [Windows EXE CI](.github/workflows/windows-exe.yml)，通过 PyInstaller **onedir** 模式将 LocalOCR、网页资源、RapidOCR 与 ONNX 模型打包为 `LocalOCR-Windows-x64-portable.zip`。仅当 CI 中实际运行生成的 EXE 通过模型加载、合成图识别与本地 Studio API 验收后才上传产物（参考 [已通过验收的便携包运行记录](https://github.com/07xh/LocalOCR/actions/runs/45042249094/artifacts/14761314423)，需登录 GitHub 下载且受 Actions 保留期限制，**并非 GitHub Release**）。

使用注意：
- 逐层解压下载的 ZIP 后，双击 `LocalOCR.exe` 启动本地工作台；在解压目录终端运行 `LocalOCR.exe key` 查看 API Key。
- **切勿**单独复制 `LocalOCR.exe` 或删除同级 `_internal` 目录（模型与 DLL 均位于该目录）。
- 便携包不含 PaddlePaddle / PaddleOCR；若在便携版中使用训练面板，必须填写外部「训练环境 Python」（如 `D:\PaddleEnv\Scripts\python.exe`），软件启动前会校验该环境可导入 PaddlePaddle，防止误用 `LocalOCR.exe` 自身。

### 方式三：运行测试套件

```sh
python -m pip install -e ".[dev,tesseract]"
python -m pytest -q
```

## HTTP API 与命令行

### 常用 CLI 命令

```sh
python -m localocr studio                             # 启动 API 并自动打开标注工作台
python -m localocr studio --no-browser                # 仅启动服务，手动打开浏览器
python -m localocr serve                              # 仅启动回环 HTTP API
python -m localocr key                                # 输出本机 API Key
python -m localocr engines                            # 列出可用识别引擎
python -m localocr recognize samples/sample.png --engine auto
python -m localocr doctor                             # 快速环境自检（--deep 追加合成图推理）
```

### Python 调用示例

```python
import base64
import json
import subprocess
import sys
from pathlib import Path
from urllib.request import Request, urlopen

key = subprocess.check_output([sys.executable, "-m", "localocr", "key"], text=True).strip()
encoded = base64.b64encode(Path("samples/sample.png").read_bytes()).decode("ascii")
req = Request(
    "http://127.0.0.1:18765/v1/ocr",
    data=json.dumps({"image_base64": encoded, "engine": "auto"}).encode(),
    headers={"X-API-Key": key, "Content-Type": "application/json"},
    method="POST",
)
with urlopen(req, timeout=90) as response:
    print(json.load(response)["text"])
```

成功响应包含 `engine`、`text`、`lines`、`width`、`height`、`elapsed_ms`。完整接口列表见 [`docs/API.md`](docs/API.md)。

## 模型微调与评测

1. **标注与显式划分**：在工作台核对文字并人工审核，将样本明确划分至 `train` / `val`，并保持 `test` 集完全独立。
2. **导出与环境准备**：导出「PaddleOCR 识别集」ZIP 并解压；另行安装与设备兼容的 PaddlePaddle，从官方 [PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR) 获取源码与 **PP-OCRv5 mobile-rec** 预训练权重（`.pdparams`），切勿使用来源不明的权重。
3. **预检与训练**：在工作台「本地模型训练」面板填入源码目录、数据目录与权重路径，先点击「检查配置」（校验至少 2 条训练样本与 1 条验证样本、路径无越界、不自动纳入测试集），通过后「启动训练」（默认 CPU、10 轮、batch=4；支持任务历史、产物登记与基于 `resume_candidates` 的 `latest`/`best_accuracy` 断点续训）。
4. **独立测试集评估**：可直接通过「评估测试集（首批） / 批量汇总 / 导出 JSON 报告」（`POST /v1/evaluation/reviewed-test`，仅评估识别，不评估检测）或对照外部 `predictions.jsonl` 计算加权 CER 与整行精确匹配率。

## 隐私、合规与当前限制

- **纯本地与零外传**：API 仅监听 `127.0.0.1:18765`；所有图片存储、OCR 推理、训练与评测均在本机完成，不向云端发送标注图片或文本；不包含任何第三方网站验证码在线验证或自动注册功能。
- **使用范围**：请仅处理本人拥有或已获授权的图片，避免将评测报告中的样本 ID 与真实身份关联。
- **当前验收状态**：
  - 已通过 Python 单元/API 回归、Linux / Windows RapidOCR 真模型推理 CI、Windows 便携 EXE 打包冒烟，以及 Linux CI 基于合成数据的 PaddleOCR 真实训练、断点续训与推理链路验证。
  - Windows 便携包尚非 GitHub Release 正式发行版；不同 Windows 实机/杀软环境、物理完全断网启动以及实际业务图片的端到端准确率仍需在目标机器上实机验收。

## 相关文档

- [HTTP API 参考 (docs/API.md)](docs/API.md)
- [模型部署说明 (docs/MODEL_DEPLOYMENT.md)](docs/MODEL_DEPLOYMENT.md)
- [开发路线图 (docs/ROADMAP.md)](docs/ROADMAP.md)
- [开源来源与许可证核查 (docs/SOURCES.md)](docs/SOURCES.md)
- [审计与修正记录 (docs/AUDIT_CORRECTIONS.md)](docs/AUDIT_CORRECTIONS.md)
- [测试报告 (TEST_REPORT.md)](TEST_REPORT.md)

## 开源协议

本项目采用 [MIT License](LICENSE) 开源协议。
