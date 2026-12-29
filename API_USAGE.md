# MOSS-Image API — 单图调用示意

[本项目拟议接口](API_CALL.md) 需要自行实现。默认仅本机访问。远程调用会传输输入和输出，须遵循 [README 的授权与安全要求](README.md)。

## 一、配置

通过环境变量注入 `MOSS_API_KEY`（占位符 `<your-api-key>`），勿将真实值写入代码或仓库。可选的 `MOSS_BASE_URL` 只能由可信配置提供，远程使用前独立核实 HTTPS 域名及接收方授权。

## 二、文生图

客户端示例依赖 requests。禁用重定向，避免向其他站点转发密钥。仅在收到预期状态、媒体类型和 PNG 文件签名后保存，签名检查无法替代完整解码校验。

```python
import os
from pathlib import Path
from urllib.parse import urlsplit

import requests

local = "http://127.0.0.1:8081"
base = os.getenv("MOSS_BASE_URL", local).rstrip("/")
url = urlsplit(base)
if base != local and (url.scheme != "https" or not url.hostname
                      or url.username is not None or url.query or url.fragment):
    raise SystemExit("请核实 HTTPS 入口")
key = os.getenv("MOSS_API_KEY", "").strip()
if not key or key == "<your-api-key>":
    raise SystemExit("缺少有效凭据")

try:
    response = requests.post(
        base + "/generate",
        headers={"X-API-Key": key},
        json={"prompt": "一只柴犬在草地上奔跑，阳光明媚"},
        timeout=(5, 300),
        allow_redirects=False,
    )
except requests.RequestException:
    raise SystemExit("请求失败，请先确认任务状态") from None

if response.status_code != 200:
    raise SystemExit(f"生成失败 HTTP {response.status_code}")
mime = response.headers.get("Content-Type", "").split(";")[0].strip().lower()
if mime != "image/png" or not response.content.startswith(b"\x89PNG\r\n\x1a\n"):
    raise SystemExit("响应不是预期的 PNG")
with Path("output.png").open("xb") as output:
    output.write(response.content)
```

超时值仅为连接和读取等待示例。输出文件已存在时会拒绝覆盖。请在私有目录中保存，未经授权不要公开图片。
