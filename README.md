# Hi, I'm Sathwik 👋

**AI Engineer** · LLM agents, RAG and evals · audio & speech AI specialist

I build AI systems and then prove they work. That means agents and retrieval pipelines where grounding is enforced in code, evaluation harnesses that catch failures before users do, and production AI features in the field of audio authenticity.

- 🧑‍💻 **Research Engineer at [FakeXpose](https://github.com/FakeXpose-ai)**: production audio watermarking and provenance (FastAPI, React, faster-whisper, C2PA)
- 🔬 **Research Assistant, ISSF Lab, U-M Dearborn**: robustness of speech deepfake detectors on Great Lakes HPC
- 🎓 MS in Computer & Information Science, University of Michigan–Dearborn (4.0 GPA, May 2027)
- 🔭 **Open to:** AI Engineer · Applied AI / LLM Engineer · ML Engineer · Speech & Audio ML roles (full-time from mid-2027, internships before then)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-sathwikkolli-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/sathwikkolli/)
[![Portfolio](https://img.shields.io/badge/Portfolio-sathwikkolli.github.io-222?logo=githubpages&logoColor=white)](https://sathwikkolli.github.io)
[![Email](https://img.shields.io/badge/Email-sathwik.kolli180703%40gmail.com-D14836?logo=gmail&logoColor=white)](mailto:sathwik.kolli180703@gmail.com)

---

## 🤖 AI engineering

### [Main Street Sparring Partner](https://github.com/Sathwikkolli/main-street-sparring-partner): a live research agent ([try it](https://sathwikkolli-main-street-sparring-partner-app-ekbpqt.streamlit.app/))
Before a Detroit founder signs a lease, a Claude agent researches their block live with Tavily, asks the three questions they're least ready for, and writes a cited readiness report.
- Claude **tool-calling agent loop** (search / extract / record / finish) with hard budgets and prompt caching
- **Grounding enforced in code**: quotes and numbers must appear in the source, and the model never writes links
- **LLM eval harness** with simulated founders and a prompt-injection pitch. First run: 0 invalid citations and 100% of quotes verified. It also found a bias it hasn't fixed yet, and the README reports it.
- 66 tests in GitHub Actions CI, deployed on Streamlit Community Cloud

`Claude API` `Tavily` `Python` `Streamlit` `pytest` `GitHub Actions`

### [Audio Research RAG](https://github.com/Sathwikkolli/audio_rag): RAG from scratch, without LangChain
Question answering over 21 audio-watermarking and deepfake papers with page-level citations, plus an experiment on retrieving scientific figures (CLIP vs SigLIP vs vision-LLM descriptions).

`ChromaDB` `BGE embeddings` `Groq` `PyMuPDF` `SLURM`

**Also:** [biomedical NER & summarization with hallucination checks](https://github.com/Sathwikkolli/-biomed-nlp-project) (SciSpaCy, DistilBART, ROUGE) · [LLM-powered speaker audio collector](https://github.com/Sathwikkolli/audio_scraping) (Groq, async, Silero VAD)

---

## 🎙️ Audio & speech AI (my specialty)

| Project | What it shows |
|---|---|
| [Telephone-channel robustness benchmark](https://github.com/Sathwikkolli/Narrow-Frequency-Range-Clone) | 71k-trial evaluation of six deepfake detectors on phone-band audio: the EER of one detector rose from 4.6% to 35.7%, and a fixed threshold hid up to 40% false rejections |
| [AudioSeal reproduction](https://github.com/Sathwikkolli/audioseal-repro) | Meta's watermarking model reimplemented to exact output parity, with a 4,557-hour data pipeline |
| [Watermark evaluation & calibration](https://github.com/Sathwikkolli/WM_compare) | Neural vs. classical (psychoacoustic spread-spectrum) watermarks at equal quality across 66 attacks; a pre-registered null test with 0/300 false positives; found that a published detector never checks its key |
| [AURA](https://github.com/Sathwikkolli/aura_watermark) | A deep audio watermark implemented from a 2026 paper: Conformer + GAN training, 219 unit tests |
| [One-class deepfake detection](https://github.com/Sathwikkolli/OneClass) | Speaker-specific detectors trained on real speech only, plus where they fail in the wild |

---

## 🧰 Tools I use

- **Languages:** Python · TypeScript · SQL · C++ · Java · Bash
- **LLMs & agents:** Claude API (tool use, structured outputs, prompt caching) · OpenAI API · LangChain · MCP · Tavily · Groq · prompt engineering · LLM evals · prompt-injection testing
- **RAG & retrieval:** vector databases (ChromaDB) · embeddings (BGE, sentence-transformers) · chunking · semantic search · CLIP / SigLIP
- **Backend & web:** FastAPI · REST APIs · SQLAlchemy · PostgreSQL · React · NestJS · Streamlit
- **ML & audio:** PyTorch · TensorFlow · scikit-learn · HuggingFace Transformers · faster-whisper · torchaudio · WavLM / XLS-R · signal processing
- **MLOps & infra:** Docker · AWS / GCP · GitHub Actions CI/CD · pytest · Git · Linux · SLURM on HPC · CUDA GPUs (A40 / V100, mixed precision)
