# GPT-SoVITS Community Edition on Compute Nest

## Overview

GPT-SoVITS is an open-source zero-shot text-to-speech and voice-cloning project. Upload a 3–10 second reference clip and it reads any text in that voice; with about one minute of speech you can fine-tune a dedicated voice model. It supports Chinese, English, Japanese, Korean and Cantonese, and ships with a Gradio WebUI plus an inference API.

## Deployment

1. Click [Deployment Link](https://computenest.console.aliyun.com/service/instance/create/cn-hangzhou?type=user&ServiceId=service-00b24b90ee354ce8b8e1) to enter the service instance deployment page, and fill in the parameters according to the interface prompts to complete the deployment.

   ![Create instance](create-instance.png)

2. Review the price and click **Create**.

3. The instance finishes deploying in about 2 minutes. On the instance details page, the **Outputs** section lists `gpt-sovits_9874_url` and `gpt-sovits_9872_url`; click **Secure Proxy** next to an address to open it.

   ![Instance details](service-detail.png)

4. `gpt-sovits_9874_url` opens the main WebUI. Go to **1-GPT-SoVITS-TTS** → **1C-推理 (Inference)** to start synthesizing.

   ![GPT-SoVITS WebUI](app.png)

## First use

### 1. Run your first zero-shot synthesis

The main WebUI only handles data processing, training and process switching — the synthesis form lives on a separate TTS inference page that you have to start first:

1. Open `gpt-sovits_9874_url` and switch to **1-GPT-SoVITS-TTS** → **1C-推理 (Inference)**.
2. Click **开启TTS推理WebUI (Start TTS Inference WebUI)** and wait until the log says it is up.
3. Open `gpt-sovits_9872_url`, upload a reference clip of **3–10 seconds** and fill in what is said in it.
4. Type the text to synthesize, pick a splitting mode and click **Synthesize**; the audio appears below.

The first request loads the base model, which takes about a minute on CPU. After that, a 16-vCPU instance synthesizes a sentence of a dozen characters in roughly 8 seconds.

### 2. What each output address is for

| Output | Page | How to start it |
| --- | --- | --- |
| `gpt-sovits_9874_url` | Main WebUI (data processing, training, inference switches) | Available right after deployment |
| `gpt-sovits_9872_url` | TTS inference page | Start it from **1C-推理 (Inference)** on 9874 first |

The other pages you can start from the main WebUI — vocal separation (9873) and audio labeling (9871) — and the inference API (9880) have no proxy button in the console. Reach them through the instance's private IP from another machine in the same VPC, or connect to the instance with **Session Manager** in the ECS console and use the loopback address.

### 3. Synthesis through the API (optional)

Programmatic calls use port 9880. The instance has no public IP, so connect from the ECS console via **Session Manager** (no public IP needed) and call the loopback address, or call the instance's private IP on port 9880 from another machine in the same VPC:

```bash
curl -X POST http://127.0.0.1:9880/tts \
  -H 'Content-Type: application/json' \
  -d '{
    "text": "Hello, this is a test sentence.",
    "text_lang": "en",
    "ref_audio_path": "/workspace/GPT-SoVITS/output/my.wav",
    "prompt_text": "what the reference clip says",
    "prompt_lang": "en",
    "media_type": "wav"
  }'
```

`ref_audio_path` is a path inside the container — audio uploaded through the WebUI lives under the mounted directory `/workspace/GPT-SoVITS`. Call `/set_refer_audio` once to pin a reference clip and then synthesize repeatedly. The full parameter list is documented at `http://127.0.0.1:9880/docs`.

### 4. Fine-tuning a voice model (optional)

For a closer match to a target speaker, go through **0-前置数据集获取工具 (Data Pre-processing)** (separation, slicing, labeling, ASR) → **1A-训练集格式化工具 (Dataset Formatting)** → **1B-微调训练 (Fine-tuning)** → switch the weights in **1C-推理 (Inference)**; reach the separation and labeling sub-pages as described above. One minute of clean speech is enough to start. This service runs on CPU instances, so training takes considerably longer than on a GPU — try a small dataset first. Training outputs are written to the `SoVITS_weights*` and `GPT_weights*` directories on the instance.

## Security notes

- The instance has no public IP. The two WebUI pages are reached through the ComputeNest Secure Proxy, and the security group only opens the ports listed above.
- Neither the WebUI nor the API on 9880 has its own accounts — access is controlled by the Secure Proxy and your Alibaba Cloud account. Do not forward proxy pages to people outside your team, and stop the instance when you no longer need it.
- Uploaded audio, training artifacts and synthesized files are stored on the instance and are deleted when the instance is released, so download and back them up in time.
- Clone a voice only with the speaker's consent; do not use the service to impersonate or deceive others.
