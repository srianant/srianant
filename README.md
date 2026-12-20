# Srini Ananthakrishnan

**Creator @OpenObscure** — On-device privacy for AI agents. Focused on distributed systems, representation engineering, and local LLM privacy.

---

## 🔐 Active Project — OpenObscure

> **On-device privacy firewall for AI agents** — intercepts LLM prompts and responses in real time, encrypts PII with FF1 Format-Preserving Encryption, and scans every LLM response for manipulation via a cognitive firewall. Zero cloud dependency. Designed for Enchanted, RikkaHub, and any OpenAI-compatible AI agent.

[![OpenObscure](https://img.shields.io/badge/OpenObscure-Privacy%20Firewall%20for%20AI%20Agents-1a2d5a?style=for-the-badge)](https://github.com/srianant/openobscure)

### Architecture at a glance

| Layer | Component | Purpose |
|---|---|---|
| Detection | TinyBERT-4L-312D INT8 + CRF | Named entity recognition, low-latency on-device |
| Encryption | FF1 Format-Preserving Encryption | Reversible token substitution, structure-safe |
| Cognitive Firewall | TinyBERT cascade · 250-phrase dictionary | Scans every LLM response for manipulation — EU AI Act Article 5 |
| Vision | BlazeFace + SCRFD | Face solid-fill redaction before LLM upload |
| OCR | PaddleOCR via ONNX Runtime | Text extraction from images, PII interception |
| Safety | 5-class ViT NSFW classifier | Content classification pre-transmission |

**Deployment tiers:** Lite · Standard · Full — within a **275 MB RAM / 70 MB storage** budget.

**Integrations:** [Enchanted](https://github.com/nicepkg/enchanted) (iOS) · [RikkaHub](https://github.com/rikkahub/rikkahub) (Android) · [OpenClaw](https://github.com/openclaw/openclaw) (Gateway Agent)

**Compliance:** EAR/TSU notified · EU AI Act Article 5 reviewed · Export Control Notice included

📄 [Read the launch article](https://medium.com/@srini.anant/your-ai-agent-is-leaking-your-data-we-built-a-privacy-firewall-to-stop-it-cc5ea27d2589) 
🌐 [Landing page](https://openobscure.ai)
:octocat: [**OpenObscure**](https://github.com/openobscure/openobscure)

---

## 🔬 Research — Activation Steering for Privacy

> **Four Checks before Deploying a Steering Vector: Pipeline Artifacts in Activation Steering for Privacy**
> Accepted at the Deployable AI (DAI) Workshop, AAAI 2027 · with Mohammed Abraar, Raj Dandekar, Rajat Dandekar and Sreedath Panat (Vizuara AI Labs)

We built an activation-steering pipeline to suppress addresses, names and phone numbers on Llama-3.2-1B, Llama-3.1-8B and Qwen3-8B-Base. It reported a clean result in almost every cell. Audited under protocols written before each run, that result decomposed into four pipeline artifacts, and each one gives a check to run before deploying a steering vector:

| # | Check | Artifact it catches |
|---|---|---|
| 1 | Exclude the first-token (BOS) position when pooling activations, and re-measure | Masked-mean vectors on Llama dominated by the BOS state |
| 2 | Require a coherence condition in the layer-selection gate | Repetition loops scoring as perfect suppression |
| 3 | Recompute every deployed vector from its activation cache | Deployed vectors that were not the vectors the sweep ranked |
| 4 | Report the fraction of degenerate output beside every evaluator score | A toxicity classifier scoring a loop as readily as a sentence |

📄 [Paper (PDF)](https://github.com/srianant/privacy_steering/blob/main/paper/aaai/main.pdf) ·
💻 [Code, committed protocols and results](https://github.com/srianant/privacy_steering)

---

## 🗂️ Legacy Research Projects

These repositories represent earlier applied ML and computer vision research. They are no longer actively maintained but remain publicly available as reference implementations.

| Repository | Domain | Stack | Notes |
|---|---|---|---|
| [**computer_vision**](https://github.com/srianant/computer_vision) | Computer Vision | C/C++, Python, OpenPose, DLIB, Keras, TensorFlow | Object detection, tracking, face recognition, gesture & emotion recognition |
| [**DNN_Hyperparameter_Optimization**](https://github.com/srianant/DNN_Hyperparameter_Optimization) | AutoML / Distributed ML | Python, Distributed TensorFlow | Neural network hyperparameter optimization via random search over distributed PS/Worker architecture |
| [**kalman_filter_multi_object_tracking**](https://github.com/srianant/kalman_filter_multi_object_tracking) | Computer Vision | Python, OpenCV | Multi-object tracking using Kalman filter estimation |
| [**image_compression**](https://github.com/srianant/image_compression) | Numerical Methods | Python, Jupyter | Image compression via SVD, QR, and LU decomposition |

> **Note:** These projects were built against TensorFlow 1.x / Keras 2.x era tooling. APIs and dependencies may be outdated.

---

## Background

- **Current:** Creator, OpenObscure · Director, Data Security & AI Privacy — CNA Insurance
- **Focus areas:** AI privacy engineering · LLM security · On-Device ML · Cognitive Firewall Research · Privacy-Preserving Systems
- **Earlier work:** Embedded systems, Distributed ML infrastructure, Computer Vision

---

<p align="left">
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/Swift-FA7343?style=flat&logo=swift&logoColor=white"/>
  <img src="https://img.shields.io/badge/Rust-000000?style=flat&logo=rust&logoColor=white"/>
  <img src="https://img.shields.io/badge/C%2B%2B-00599C?style=flat&logo=c%2B%2B&logoColor=white"/>
  <img src="https://img.shields.io/badge/ONNX-005CED?style=flat&logo=onnx&logoColor=white"/>
  <img src="https://img.shields.io/badge/TensorFlow-FF6F00?style=flat&logo=tensorflow&logoColor=white"/>
</p>
