<h1 align="center">Alex Chien</h1>
<p align="center">Building on-device consumer AI at Device<br/>NUS Computer Science · Singapore</p>

<p align="center">
  <a href="https://rawthoughts.blog"><img src="https://img.shields.io/badge/Blog-rawthoughts.blog-111?style=flat-square" /></a>
  <a href="https://linkedin.com/in/alex-chien-09"><img src="https://img.shields.io/badge/LinkedIn-alex--chien--09-0A66C2?style=flat-square&logo=linkedin" /></a>
  <a href="https://huggingface.co/alexc09"><img src="https://img.shields.io/badge/Hugging%20Face-alexc09-FFD21E?style=flat-square&logo=huggingface&logoColor=000" /></a>
  <a href="https://x.com/0x_chien"><img src="https://img.shields.io/badge/X-@0x__chien-000?style=flat-square&logo=x" /></a>
</p>

### Now: Device, on-device consumer AI

Small language models that run entirely on the phone: private, offline, no server. Building end-to-end pipelines from synthetic data generation to fine-tuning (full and LoRA), hyperparameter sweeps, LLM-as-judge evaluation, quantization (GGUF, LiteRT-LM int8) and on-device inference on phone CPUs and GPUs. 4 open-source models, 12,000+ Hugging Face downloads in their first 3 weeks.

| Project | What it does |
|---|---|
| **holo: AI note taker** · [site](https://www.useholo.app) · [model (Hugging Face)](https://huggingface.co/alexc09/Qwen3.5-0.8B-Tags-Gist-Summary) | On-device transcription, speaker diarization from saved voice profiles, and summaries and tags in 6 languages. Full fine-tune of Qwen3.5-0.8B on 21K multilingual examples, tuned with learning-rate and epoch sweeps scored by an LLM judge. Runs int8 on the phone's GPU, with chunk-and-merge prompting for recordings up to 5 hours. Summaries beat LFM2.5-1.2B's in 87 of 98 recordings; tag F1 0.13 → 0.49. |
| **Suzu: music player** · [site](https://usesuzu.com) | Android player that works out each song's style, mood, tempo and key on the phone, with 12 Essentia audio models and ONNX chord recognition. Audio embeddings power "more like this" recommendations and mood search. |
| **PhoneAgent** · [models (Hugging Face)](https://huggingface.co/collections/alexc09/phoneagent) | Tool-calling agents (350M to 1.7B params) that search your messages, email and calendar and draft replies, fully on the phone. A synthetic-data engine on vLLM (4×H200) generated 712 fictional phones and 4,000 spec-verified agent trajectories over 18 tools. LoRA chosen over full fine-tuning after ablations and sweeps. Task success on a 138-task held-out benchmark: 16% → 58% (350M), 62% → 84% (1.7B). |

### Some things I've built

| Project | What it does |
|---|---|
| **AEGIS: LLM attack-path agents** · [paper (arXiv)](https://arxiv.org/abs/2601.22720) | Multi-agent system for the Singapore Armed Forces that discovers and validates exploit chains with LLMs. Runs 100+ step attack paths. 
| **AI-safety classifier** · [model (Hugging Face)](https://huggingface.co/alexc09/MiniLM-L12-H384-uncased_Nvidia-Aegis-AI-Safety) | Open-source harmful-content classifier, 220,000+ downloads.
| **Aggregate** | Startup on a US$25K AWS grant: browser agents collecting from 50+ sources daily (~98% success) into personalized digests. |
| **Straits Cipher: historical archives RAG** · [demo video](https://youtu.be/I2_FPGli96Y) · [repo](https://github.com/kiritowu/ai-history-hackathon) | Citation-backed Q&A over ~7,000 colonial archive pages: OCR + hybrid-search RAG, ingested in ~30 min at US$0.82 per 1,000 pages with parallel vLLM on burstable GPUs. Team of 3. |

### Stack

<p>
<img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=fff" /> <img alt="LangGraph" src="https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langchain&logoColor=fff" /> <img alt="PydanticAI" src="https://img.shields.io/badge/PydanticAI-E92063?style=flat-square&logo=pydantic&logoColor=fff" /> <img alt="MCP" src="https://img.shields.io/badge/MCP-000?style=flat-square" /> <img alt="vLLM" src="https://img.shields.io/badge/vLLM-30A2FF?style=flat-square" /> <img alt="llama.cpp" src="https://img.shields.io/badge/llama.cpp-333?style=flat-square" /> <img alt="LiteRT" src="https://img.shields.io/badge/LiteRT-FF6F00?style=flat-square" /> <img alt="ONNX Runtime" src="https://img.shields.io/badge/ONNX%20Runtime-005CED?style=flat-square&logo=onnx&logoColor=fff" /> <img alt="PyTorch" src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=fff" /> <img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=fff" /> <img alt="Docker" src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=fff" /> <img alt="AWS" src="https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=fff" /> <img alt="Terraform" src="https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=fff" />
</p>

### Writing

Notes on agents, building and random things → [rawthoughts.blog](https://rawthoughts.blog)
