# MOSS-Image 图像生成 API — 调用方案

> 以下 HTTP 约定由本项目提出，尚未实现。官方能力依据见 [README](README.md) 和 [Base 管线源码](https://huggingface.co/OpenMOSS-Team/MOSS-Image-Base/raw/main/pipeline_moss_image.py)。

## 一、单图请求

`POST /generate`，请求头为 `Content-Type: application/json` 和 `X-API-Key: <占位密钥>`。见[调用示例](API_USAGE.md)。

```json
{
  "prompt": "一只柴犬在草地上奔跑，阳光明媚",
  "negative_prompt": "",
  "width": 768,
  "height": 768,
  "steps": 15,
  "guidance_scale": 3.0,
  "seed": -1
}
```

仅接受下表字段，未知字段建议返回 422。默认值为封装层示例，`steps` 映射至 `num_inference_steps`，`seed` 用于创建生成器。官方示例使用 50 步。

| 参数 | 类型 | 说明 | 默认 |
|---|---|---|---|
| `prompt` | string | 画面内容 | 必填 |
| `negative_prompt` | string | 排除内容 | "" |
| `width`/`height` | int | 尺寸（正的 16 倍数） | 768 |
| `steps` | int | 步数 1~100 | 15 |
| `guidance_scale` | float | 遵循度 | 3.0 |
| `seed` | int | -1=随机 | -1 |

## 二、响应约定

| HTTP | 含义与处理 |
|---|---|
| 200 | 仅单张 PNG 二进制，检查 Content-Type 和图片内容 |
| 401 / 403 | 凭据无效或权限不足，检查授权 |
| 404 | 核对入口和路径，不能据此判定域名变更 |
| 422 | 检查请求字段及取值 |
| 429 / 503 | 限流或服务不可用，稍后确认任务状态 |
| 500 / 502 / 504 | 服务或网关异常、超时，任务可能已执行 |

建议服务错误返回脱敏 JSON，例如 `{"detail":"invalid request"}`。代理也可能返回 HTML。超时或失败后勿盲目重试 POST，以免重复生成。

## 三、候选扩展（未纳入单图请求）

官方管线提供 `num_images_per_prompt`。下列批量参数矩阵、多图 JSON 返回和任务 ID 需另外设计。[官方指南](https://github.com/OpenMOSS/MOSS-Image/blob/main/USERGUIDE_ZH.md) 介绍 LoRA 训练，多适配器动态加载仍需验证。未从上述 Base 调用签名确认图生图、深度图或色彩图输入。以下仅为规划中的字段片段。

### 1. 多 LoRA 叠加
```json
{"loras": [{"name":"<lora_a>","weight":0.8},{"name":"<lora_b>","weight":0.4}]}
```

### 2. hires fix 两段式放大
```json
{"hires_fix": true, "hires_scale": 1.5}
```

### 3. 批量参数矩阵
```json
{"prompt":"未来城市","batch":[
  {"guidance_scale":3.0,"steps":10,"sampler_name":"euler"},
  {"guidance_scale":7.0,"steps":10,"sampler_name":"dpmpp_2m"}
]}
```

### 4. 深度 / 色彩控制
```json
{
  "prompt":"a mountain landscape",
  "depth_map":"data:image/png;base64,....",
  "color_map":"data:image/png;base64,....",
  "control_strength":1.0
}
```

### 5. 图生图
```json
{"init_image":"data:image/png;base64,....","denoise":0.6}
```

---

采样器切换、调度器枚举、翻译、`GET /health`、`/queue`、`/info` 等也需自行实现。入口变更时通过可信渠道重新确认，禁止向未知地址发送密钥。
