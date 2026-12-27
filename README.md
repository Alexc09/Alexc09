<h1 align="center">Alex Chien</h1>
<p align="center">Building on-device consumer AI at Device<br/>NUS Computer Science · Singapore</p>

<p align="center">
  <a href="https://rawthoughts.blog"><img src="https://img.shields.io/badge/Blog-rawthoughts.blog-111?style=flat-square" /></a>
  <a href="https://linkedin.com/in/alex-chien-09"><img src="https://img.shields.io/badge/LinkedIn-alex--chien--09-0A66C2?style=flat-square&logo=linkedin" /></a>
  <a href="https://huggingface.co/alexc09"><img src="https://img.shields.io/badge/Hugging%20Face-alexc09-FFD21E?style=flat-square&logo=huggingface&logoColor=000" /></a>
  <a href="https://x.com/0x_chien"><img src="https://img.shields.io/badge/X-@0x__chien-000?style=flat-square&logo=x" /></a>
</p>

### Now: Device, on-device consumer AI

Small language models that run entirely on the phone: private, offline, no server. Building end-to-end pipelines from synthetic data generation to fine-tuning (full and LoRA), hyperparameter sweeps, LLM-as-judge evaluation, quantization (GGUF, LiteRT-LM int8) and on-device inference on phone CPUs and GPUs. 4 open-source models, 12,000+ Hugging Face downloads.

- **[holo](https://www.useholo.app)**: AI note taker. On-device transcription, speaker diarization, and summaries in 6 languages from a [fine-tuned Qwen3.5-0.8B](https://huggingface.co/alexc09/Qwen3.5-0.8B-Tags-Gist-Summary).
- **[Suzu](https://usesuzu.com)**: music player that tags each song's style, mood, tempo and key with on-device AI, finds songs that sound alike, shows live chords as the song plays, and has 11 real-time audio effects such as reverb and 8D.
- **[Suzu Transcribe](https://transcribe.usesuzu.com)**: web app that turns a song into sheet music, one staff per instrument. Plays the score in the browser, flags the bars it is unsure about, and exports to PDF, MuseScore, MusicXML and MIDI. [How it works](https://x.com/0x_chien/status/2133855782324334814) · [open-source sound engine](https://github.com/Alexc09/suzu-transcribe-engine).
- **[PhoneAgent](https://huggingface.co/collections/alexc09/phoneagent)**: on-device assistant that calls 18 phone tools to search your messages, email and calendar, look up contacts, set reminders and draft replies. Fine-tuned 350M to 1.7B models.

### Some things I've built

| Project | What it does |
|---|---|
| **AEGIS: LLM attack-path agents** · [paper (arXiv)](https://arxiv.org/abs/2601.22720) | Multi-agent system for the Singapore Armed Forces that discovers and validates exploit chains with LLMs. Runs 100+ step attack paths. 
| **AI-safety small language model** · [model (Hugging Face)](https://huggingface.co/alexc09/MiniLM-L12-H384-uncased_Nvidia-Aegis-AI-Safety) | Open-source harmful-content classifier, 220,000+ downloads.
| **Aggregate** | Startup on a US$25K AWS grant: browser agents collecting from 50+ sources daily (~98% success) into personalized digests. |
| **Straits Cipher: historical archives RAG** · [demo video](https://youtu.be/I2_FPGli96Y) · [repo](https://github.com/kiritowu/ai-history-hackathon) | Citation-backed Q&A over ~7,000 colonial archive pages: OCR + hybrid-search RAG, ingested in ~30 min at US$0.82 per 1,000 pages with parallel vLLM on burstable GPUs. Team of 3. |

### Stack

<p>
<img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=fff" /> <img alt="Flutter" src="https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=fff" /> <img alt="Dart" src="https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=fff" /> <img alt="Kotlin" src="https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=fff" /> <img alt="Swift" src="https://img.shields.io/badge/Swift-F05138?style=flat-square&logo=swift&logoColor=fff" /> <img alt="LangGraph" src="https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langchain&logoColor=fff" /> <img alt="PydanticAI" src="https://img.shields.io/badge/PydanticAI-E92063?style=flat-square&logo=pydantic&logoColor=fff" /> <img alt="MCP" src="https://img.shields.io/badge/MCP-000?style=flat-square" /> <img alt="vLLM" src="https://img.shields.io/badge/vLLM-30A2FF?style=flat-square" /> <img alt="llama.cpp" src="https://img.shields.io/badge/llama.cpp-333?style=flat-square" /> <img alt="LiteRT" src="https://img.shields.io/badge/LiteRT-FF6F00?style=flat-square" /> <img alt="ONNX Runtime" src="https://img.shields.io/badge/ONNX%20Runtime-005CED?style=flat-square&logo=onnx&logoColor=fff" /> <img alt="PyTorch" src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=fff" /> <img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=fff" /> <img alt="Docker" src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=fff" /> <img alt="AWS" src="https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=fff" /> <img alt="Terraform" src="https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=fff" />
</p>

### Writing

Notes on agents, building and random things → [rawthoughts.blog](https://rawthoughts.blog)
