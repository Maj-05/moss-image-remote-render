# MOSS-Image 本地部署 · 内网穿透 · 云端调用方案

> **公开设计方案，未提供运行中的服务。** 本地 NVIDIA GPU 负责推理。远程模式下，提示词、可选输入图和生成结果会经网络及隧道传输，TLS 终止方可能看到明文。只处理获授权的数据，未经许可不得公开输入、输出或日志。
>
> [单图调用示例](API_USAGE.md) · [接口约定与候选扩展](API_CALL.md)

## 一、方案概述

默认只在本机调用。以下是可选远程架构，Guard、鉴权、队列和 HTTP 路由均需自行实现。

```
云端 AI / 程序
      │  HTTPS POST /generate
      ▼
公网域名 (内网穿透, 如 cpolar / ngrok)
      │
      ▼
本地守护进程 (按需启动调度器, Guard)
      │  │
      │  ├── 有请求 → 自动拉起文生图主服务
      │  └── 闲置超时 → 自动停止主服务, 释放显存
      ▼
文生图主服务 (MOSS-Image + CUDA GPU)
      │
      ▼
返回 PNG 图片
```

## 二、环境要求

[官方 Base 模型卡](https://huggingface.co/OpenMOSS-Team/MOSS-Image-Base) 的 CUDA 快速入门要求 Python 3.10+、支持 CUDA 的 NVIDIA GPU 及匹配环境的 PyTorch 2.9+。未核实通用最低显存、权重下载总量或冷启动耗时。请针对精度、分辨率、批量和卸载策略测量峰值显存与延迟。

## 三、模型准备（官方步骤摘录）

[OpenMOSS 项目](https://github.com/OpenMOSS/MOSS-Image) 的 Linux 示例，先确认驱动与 PyTorch 构建兼容。

```bash
git clone https://github.com/OpenMOSS/MOSS-Image.git
cd MOSS-Image
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

`pip install -e '.[ui]'` 用于可选 Gradio 界面。官方文生图示例使用 `OpenMOSS-Team/MOSS-Image-Base` 和自定义 Diffusers 管线，启用 `trust_remote_code=True` 前应审查代码并固定可信修订。上述步骤不会创建本文的 API。

## 四、服务设计建议

- FastAPI 服务和 Guard 均只监听 [Uvicorn 默认回环地址](https://uvicorn.dev/settings/) `127.0.0.1`，默认关闭隧道。仅在有授权的远程需求下启用 HTTPS 入口，核查各段加密、代理日志和数据保留策略。
- 所有路由先鉴权再调度。用密钥管理器或环境变量 `MOSS_API_KEY` 注入密钥，缺失或为空时拒绝服务。禁止提交真实地址、密钥、.env 或记录请求头、正文和图片。
- 限制请求大小、像素总数、步数、速率和队列长度。Guard 可在首次请求后启动模型，待就绪再转发；仅在无排队和运行中任务时闲置卸载。
- 参照 [FastAPI 自定义响应](https://fastapi.tiangolo.com/advanced/custom-response/) 返回 `Response(content=png_bytes, media_type="image/png")`。按[错误处理指南](https://fastapi.tiangolo.com/tutorial/handling-errors/)统一异常与校验失败的响应，避免回显原始输入。

## 五、许可

本仓库见 [LICENSE](LICENSE)。上游代码、权重和第三方适配器分别以各自许可为准。
