# Self-hosted AI tools, and which are still maintained

162 AI tools you can run yourself, with the date of the last commit to each one. Checked 1 Jan 2027: 125 active, 15 slowing, 13 with no commit in six months and 9 closed by their owners.

The figures come from each project's public Git history. Install steps and guides are at [hostyourownai.com](https://hostyourownai.com/). The list and the site are built with AI.

- [Closed or gone quiet](#closed-or-gone-quiet)
- [Chat interfaces](#chat-interfaces)
- [Model runners](#model-runners)
- [Agents and workflows](#agents-and-workflows)
- [Coding assistants](#coding-assistants)
- [Chat with your documents](#chat-with-your-documents)
- [Research and AI search](#research-and-ai-search)
- [Computer and browser agents](#computer-and-browser-agents)
- [Image generation](#image-generation)
- [Speech and voice](#speech-and-voice)
- [Home and phone apps](#home-and-phone-apps)
- [Developer libraries](#developer-libraries)
- [How we check](#how-we-check)
- [Licence and credits](#licence-and-credits)

## Closed or gone quiet

| Tool | Status | Last commit | What happened | Use instead |
| --- | --- | --- | --- | --- |
| [NeMo-Agent-Toolkit](https://github.com/NVIDIA/NeMo-Agent-Toolkit) | Closed | 2026-12-08 | NVIDIA announced its end of life in December 2026, [in the README](https://github.com/NVIDIA/NeMo-Agent-Toolkit#readme). | NVIDIA splits the job between three newer projects: NeMo Relay, NeMo Fabric and NeMo Helix. Its [migration guide](https://github.com/NVIDIA/NeMo-Agent-Toolkit/blob/HEAD/docs/source/resources/migration-guide.md) says which does what. |
| [autogen](https://github.com/microsoft/autogen) | Closed | 2026-11-12 | Microsoft has archived it and sends people to its newer Agent Framework. | [Microsoft Agent Framework](https://hostyourownai.com/p/agent-framework/). |
| [local-deep-researcher](https://github.com/langchain-ai/local-deep-researcher) | Closed | 2026-10-15 | LangChain has archived the repository. It had one commit in the past year. | [Local Deep Research](https://hostyourownai.com/p/local-deep-research/) or [GPT Researcher](https://hostyourownai.com/p/gpt-researcher/). |
| [Flowise](https://github.com/FlowiseAI/Flowise) | Closed | 2026-08-13 | The company [announced the end of Flowise](https://flowiseai.com/sunset) in July 2026. It archived the code on 10 August and ended support on 31 August. | [Langflow](https://hostyourownai.com/p/langflow/), which also lets you build workflows by joining blocks on a canvas. |
| [continue](https://github.com/continuedev/continue) | Closed | 2026-07-20 | [Cursor announced it was buying Continue](https://webdeveloper.com/news/cursor-acquires-continue-open-source-agent/) in June 2026. The README now says the repository is read-only, and 2.0.0 was the final release. | [Cline](https://hostyourownai.com/p/cline/) or [Kilo Code](https://hostyourownai.com/p/kilocode/). |
| [tabby](https://github.com/TabbyML/tabby) | Closed | 2026-06-30 | The repository has been archived. The README doesn't say why. | No close match on this list. |
| [99](https://github.com/ThePrimeagen/99) | Quiet | 2026-06-11 | It started as an experiment for the Neovim editor. | No close match on this list. |
| [ProxyAI](https://github.com/carlrobertoh/ProxyAI) | Quiet | 2026-05-28 | Updates stopped without a notice in the README. | [Kilo Code](https://hostyourownai.com/p/kilocode/) or [Cline](https://hostyourownai.com/p/cline/). Both have plugins for JetBrains editors. |
| [aider](https://github.com/Aider-AI/aider) | Quiet | 2026-05-22 | The last release was 0.86.2, in February 2026. | [cecli](https://github.com/cecli-dev/cecli), a fork of Aider with commits up to 16 December 2026, or [OpenCode](https://hostyourownai.com/p/opencode/). |
| [mini-sglang](https://github.com/sgl-project/mini-sglang) | Quiet | 2026-05-17 | It's a small version of SGLang, so it may just be finished. | [SGLang](https://hostyourownai.com/p/sglang/) for everyday use. |
| [Roo-Code](https://github.com/RooCodeInc/Roo-Code) | Closed | 2026-05-15 | The extension was shut down on 15 May 2026, [according to its README](https://github.com/RooCodeInc/Roo-Code#readme). | [Zoo Code](https://github.com/Zoo-Code-Org/Zoo-Code), a community fork that was still being updated on 31 December 2026, or [Cline](https://hostyourownai.com/p/cline/). The Roo Code team suggests both. |
| [Nano-vLLM](https://github.com/GeeeekExplorer/nano-vllm) | Quiet | 2026-04-26 | It's a small version of vLLM written to be read and learnt from, so it may just be finished. | [vLLM](https://hostyourownai.com/p/vllm/) for everyday use. |
| [Speaches](https://github.com/speaches-ai/speaches) | Quiet | 2026-04-17 | Automated dependency updates are still being proposed, but none have been added to the main branch. | [Kokoro-FastAPI](https://hostyourownai.com/p/kokoro-fastapi/) for turning text into speech, or [LocalAI](https://hostyourownai.com/p/localai/) if you also want transcription. |
| [maestro](https://github.com/murtaza-nasir/maestro) | Quiet | 2026-04-16 | Updates stopped without a notice in the README. | [GPT Researcher](https://hostyourownai.com/p/gpt-researcher/) or [Local Deep Research](https://hostyourownai.com/p/local-deep-research/). |
| [OpenRoom](https://github.com/MiniMax-AI/OpenRoom) | Quiet | 2026-03-29 | Only automated dependency updates have been proposed since the last commit. | No close match on this list. |
| [vllm-gfx906](https://github.com/nlzy/vllm-gfx906) | Closed | 2026-02-20 | The repository has been archived, and the final commit is titled "end". | No close match on this list. |
| [vanna](https://github.com/vanna-ai/vanna) | Closed | 2026-02-02 | The repository has been archived. The README doesn't say why. | No close match on this list. |
| [Fooocus](https://github.com/lllyasviel/Fooocus) | Quiet | 2025-09-02 | The README says it only gets bug fixes now. | [InvokeAI](https://hostyourownai.com/p/invokeai/). |
| [Forge](https://github.com/lllyasviel/stable-diffusion-webui-forge) | Quiet | 2025-06-26 | Updates to the main branch stopped, and others have carried it on. | [Forge Neo](https://github.com/Haoming02/sd-webui-forge-classic), which describes itself as a continuation of Forge. It had a commit on 1 January 2027. |
| [SuperAGI](https://github.com/TransformerOptimus/SuperAGI) | Quiet | 2025-01-22 | Updates stopped without a notice in the README. | [AutoGPT](https://hostyourownai.com/p/autogpt/). |
| [Stable Diffusion web UI](https://github.com/AUTOMATIC1111/stable-diffusion-webui) | Quiet | 2024-07-27 | The main version hasn't changed since July 2024. The development branch had one more commit in March 2026. | [InvokeAI](https://hostyourownai.com/p/invokeai/) if you want an installer, [ComfyUI](https://hostyourownai.com/p/comfyui/) if you want the most control, or [Forge Neo](https://github.com/Haoming02/sd-webui-forge-classic) for something close to the old screen. |
| [Coqui TTS](https://github.com/coqui-ai/TTS) | Quiet | 2024-02-10 | Updates to the original repository have stopped, and others have carried it on. | [coqui-ai-TTS](https://github.com/idiap/coqui-ai-TTS), a fork run by the Idiap Research Institute. Its last commit was on 19 December 2026. |

## Chat interfaces

| Tool | What it does | Status | Last commit | Licence |
| --- | --- | --- | --- | --- |
| [LobeHub](https://github.com/lobehub/lobehub) | Chat app where you build agents, group them into teams and connect them to tools | Active | 2027-01-01 | Apache-2.0 |
| [Open WebUI](https://github.com/open-webui/open-webui) | Browser chat interface for Ollama and OpenAI-compatible servers | Active | 2026-12-18 | BSD |
| [LibreChat](https://github.com/LibreChat-AI/LibreChat) | ChatGPT-style chat app with many model providers, user accounts and message search | Active | 2026-12-29 | MIT |
| [big-AGI](https://github.com/enricoros/big-AGI) | Chat workspace with personas and side-by-side model comparison | Active | 2026-12-26 | MIT |
| [ChatBox](https://github.com/ChatBoxAI/ChatBox) | Desktop chat client for local and hosted models | Active | 2026-12-30 | GPL |
| [SillyTavern](https://github.com/SillyTavern/SillyTavern) | Chat front end with a lot of settings, popular for role-play and character chats | Active | 2026-12-28 | AGPL-3.0 |
| [Hugging Face Chat UI](https://github.com/huggingface/chat-ui) | The code behind HuggingChat, for any OpenAI-compatible server | Active | 2026-12-26 | Apache-2.0 |
| [Page Assist](https://github.com/n4ze3m/page-assist) | Browser extension that puts your local model in a sidebar | Active | 2026-12-30 | MIT |
| [jan](https://github.com/menloresearch/jan) | Desktop chat app that works offline | Slowing | 2026-11-18 | Apache-2.0 |
| [TextGen](https://github.com/oobabooga/textgen) | Desktop app for local models with vision, tool calling and an OpenAI-compatible API | Slowing | 2026-08-17 | AGPL-3.0 |

## Model runners

| Tool | What it does | Status | Last commit | Licence |
| --- | --- | --- | --- | --- |
| [unsloth](https://github.com/unslothai/unsloth) | Fine-tune and run language and diffusion models on your own machine | Active | 2026-12-31 | AGPL-3.0 and Apache-2.0 |
| [sglang](https://github.com/sgl-project/sglang) | Server for language and vision models | Active | 2027-01-01 | Apache-2.0 |
| [vllm](https://github.com/vllm-project/vllm) | Model server built for high throughput and careful memory use | Active | 2027-01-01 | Apache-2.0 |
| [Strata](https://github.com/Niko1221/Strata) | Runs the large Qwen3.8-Flash-Next model on a home PC with one NVIDIA GPU | Active | 2026-12-31 | MIT |
| [TensorRT-LLM](https://github.com/NVIDIA/TensorRT-LLM) | NVIDIA's Python library for running language models faster on its GPUs | Active | 2027-01-01 | Apache-2.0 |
| [LocalAI](https://github.com/mudler/LocalAI) | Local server that stands in for the OpenAI API | Active | 2027-01-01 | MIT |
| [koboldcpp](https://github.com/LostRuins/koboldcpp) | Runs GGUF models with the KoboldAI interface | Active | 2026-12-23 | AGPL-3.0 |
| [dynamo](https://github.com/ai-dynamo/dynamo) | Spreads model serving across many machines in a data centre | Active | 2027-01-01 | Apache-2.0 |
| [llama.cpp](https://github.com/ggml-org/llama.cpp) | Language model inference in C/C++ | Active | 2027-01-01 | MIT |
| [magnitude](https://github.com/magnitudedev/magnitude) | Inference engine that splits a model across GPU, RAM and SSD | Active | 2026-12-30 | Apache-2.0 |
| [omlx](https://github.com/jundot/omlx) | Model server for Apple silicon with continuous batching and SSD caching, run from the macOS menu bar | Active | 2026-12-31 | Apache-2.0 |
| [sonar](https://github.com/dphnAI/sonar) | Inference engine for large deployments, based on vLLM | Active | 2026-12-26 | AGPL-3.0 |
| [tokenspeed](https://github.com/lightseekorg/tokenspeed) | Inference engine aimed at agent workloads | Active | 2027-01-01 | MIT |
| [FastFlowLM](https://github.com/FastFlowLM/FastFlowLM) | Runs language models on AMD Ryzen AI NPUs | Active | 2027-01-01 | None found |
| [gpustack](https://github.com/gpustack/gpustack) | Deploys and manages models across a cluster of GPUs | Active | 2027-01-01 | Apache-2.0 |
| [mlx-vlm](https://github.com/Blaizzy/mlx-vlm) | Run and fine-tune vision language models on a Mac with MLX | Active | 2026-12-28 | MIT |
| [GoModel](https://github.com/ENTERPILOT/GoModel) | Gateway in Go that puts many model providers behind one API, with cost tracking, budgets and caching | Active | 2026-12-31 | MIT |
| [lemonade](https://github.com/lemonade-sdk/lemonade) | Local model server that can use your GPU or NPU | Active | 2026-12-31 | Apache-2.0 |
| [ik_llama.cpp](https://github.com/ikawrakow/ik_llama.cpp) | Fork of llama.cpp with extra quantisation types and speed work | Active | 2026-12-31 | MIT |
| [LLMKube](https://github.com/defilantech/LLMKube) | Kubernetes operator for running llama.cpp, vLLM and other inference engines | Active | 2026-12-31 | Apache-2.0 |
| [ollama](https://github.com/ollama/ollama) | Download and run language models from the command line | Active | 2026-12-31 | MIT |
| [LLM Harbor](https://github.com/av/harbor) | Command line tool that runs model servers, chat interfaces and related services in containers | Active | 2026-12-21 | Apache-2.0 |
| [mistral.rs](https://github.com/EricLBuehler/mistral.rs) | Language model inference engine written in Rust | Active | 2026-12-03 | MIT |
| [mlx-lm](https://github.com/ml-explore/mlx-lm) | Generate text and fine-tune language models on Apple silicon with MLX | Active | 2026-12-16 | MIT |
| [llm-scaler](https://github.com/intel/llm-scaler) | Runs language, image and video models on Intel Arc Pro GPUs | Active | 2026-12-22 | Apache-2.0 |
| [llamafile](https://github.com/mozilla-ai/llamafile) | Packs a model and everything it needs into a single executable file | Active | 2026-12-30 | Apache-2.0 |
| [distributed-llama](https://github.com/b4rtaz/distributed-llama) | Splits one language model across several home devices | Active | 2026-12-26 | MIT |
| [krasis](https://github.com/brontoguana/krasis) | Runs models that are too big for your VRAM by splitting the work between GPU and CPU | Slowing | 2026-11-08 | Other |
| [exo](https://github.com/exo-explore/exo) | Pools the computers you already own into one cluster for running models | Slowing | 2026-11-06 | Apache-2.0 |
| [BitNet](https://github.com/microsoft/BitNet) | Microsoft's inference code for 1-bit language models | Slowing | 2026-07-27 | MIT |
| [mini-sglang](https://github.com/sgl-project/mini-sglang) | Cut-down version of SGLang for serving language models | Dormant | 2026-05-17 | MIT |
| [Nano-vLLM](https://github.com/GeeeekExplorer/nano-vllm) | Small version of vLLM written from scratch | Dormant | 2026-04-26 | MIT |
| [vllm-gfx906](https://github.com/nlzy/vllm-gfx906) | vLLM build for older AMD cards such as the Radeon VII, MI50 and MI60 | Archived | 2026-02-20 | Apache-2.0 |

## Agents and workflows

| Tool | What it does | Status | Last commit | Licence |
| --- | --- | --- | --- | --- |
| [hermes-agent](https://github.com/nousresearch/hermes-agent) | Agent that saves skills from past tasks, with a terminal interface and links to Telegram, Discord, Slack and email | Active | 2027-01-01 | MIT |
| [t3code](https://github.com/pingdotgg/t3code) | Control coding agents such as Claude Code and Codex from a computer or phone | Active | 2027-01-01 | MIT |
| [pi](https://github.com/earendil-works/pi) | Agent toolkit with a coding command line, one API for many models, and terminal and web interface libraries | Active | 2027-01-01 | MIT |
| [emdash](https://github.com/generalaction/emdash) | Desktop app for running several coding agents at once | Active | 2026-12-31 | Apache-2.0 |
| [paperclip](https://github.com/paperclipai/paperclip) | Dashboard for running a team of agents, with org charts, tickets, budgets and audit logs | Active | 2026-12-31 | MIT |
| [sim](https://github.com/simstudioai/sim) | Visual builder for agent workflows | Active | 2027-01-01 | Apache-2.0 |
| [Paradev](https://github.com/ParadevAI/Paradev) | Mac app that runs several coding agents side by side, each in its own Git worktree. Linux support is experimental | Active | 2026-12-31 | MIT |
| [AutoGPT](https://github.com/Significant-Gravitas/AutoGPT) | Build and run agents from a visual interface. The platform code isn't under an open-source licence | Active | 2026-12-31 | MIT |
| [langflow](https://github.com/langflow-ai/langflow) | Visual builder for agents and workflows | Active | 2026-12-28 | MIT |
| [NemoClaw](https://github.com/NVIDIA/NemoClaw) | Sets up agents such as OpenClaw inside NVIDIA's OpenShell sandbox | Active | 2026-12-31 | Apache-2.0 |
| [plano](https://github.com/katanemo/plano) | Proxy server for agent apps that handles model routing, logging and guardrails | Active | 2026-12-12 | Apache-2.0 |
| [mindshub](https://github.com/mindsdb/mindshub) | Workspace where agents on open models do research, analysis and software development | Slowing | 2026-10-23 | MIT |
| [ClaraVerse](https://github.com/badboysm890/ClaraVerse) | Local workspace with Ollama chat, tool calling, an agent builder, Stable Diffusion and n8n-style automation | Slowing | 2026-08-03 | AGPL-3.0 |
| [Flowise](https://github.com/FlowiseAI/Flowise) | Drag-and-drop builder for agents | Archived | 2026-08-13 | Apache-2.0 |
| [SuperAGI](https://github.com/TransformerOptimus/SuperAGI) | Framework for building and running autonomous agents | Dormant | 2025-01-22 | MIT |

## Coding assistants

| Tool | What it does | Status | Last commit | Licence |
| --- | --- | --- | --- | --- |
| [orca](https://github.com/stablyai/orca) | Desktop app that runs several coding agents at once, each in its own Git worktree | Active | 2027-01-01 | MIT |
| [kilocode](https://github.com/Kilo-Org/kilocode) | Coding agent for your editor or terminal | Active | 2026-12-31 | MIT |
| [opencode](https://github.com/sst/opencode) | Coding agent for the terminal, desktop and code editors | Active | 2027-01-01 | MIT |
| [qwen-code](https://github.com/QwenLM/qwen-code) | Coding agent for the terminal from the Qwen team | Active | 2027-01-01 | Apache-2.0 |
| [openinterpreter](https://github.com/openinterpreter/openinterpreter) | Coding agent tuned for cheaper open models such as Kimi K3.1 and GLM 5.3 | Active | 2026-12-14 | Apache-2.0 |
| [openchamber](https://github.com/openchamber/openchamber) | Desktop, web and phone interface for the OpenCode agent | Active | 2026-12-31 | MIT |
| [zed](https://github.com/zed-industries/zed) | Code editor with shared editing and built-in AI | Active | 2026-12-29 | Apache-2.0 and GPL |
| [OpenHands](https://github.com/All-Hands-AI/OpenHands) | Self-hosted control centre for OpenHands, Claude Code, Codex and other coding agents | Active | 2026-12-31 | MIT |
| [kimi-code](https://github.com/moonshotai/kimi-code) | Moonshot AI's coding agent for the terminal | Active | 2027-01-01 | MIT |
| [cline](https://github.com/cline/cline) | Coding agent for your editor or terminal that can edit files, run commands and use a browser | Active | 2026-12-16 | Apache-2.0 |
| [goose](https://github.com/block/goose) | Extensible agent that can run tasks as well as suggest code | Active | 2026-12-31 | Apache-2.0 |
| [crush](https://github.com/charmbracelet/crush) | Coding agent for the terminal from Charm | Active | 2027-01-01 | MIT |
| [herdr](https://github.com/herdrdev/herdr) | Terminal multiplexer that shows which of your coding agents are working, idle or blocked | Active | 2026-12-05 | Apache-2.0 |
| [void](https://github.com/voideditor/void) | Code editor with agents and checkpoints, built as an alternative to Cursor | Active | 2027-01-01 | MIT |
| [mini-swe-agent](https://github.com/SWE-agent/mini-swe-agent) | Coding agent in about 100 lines that works on GitHub issues or helps at the command line | Active | 2026-12-18 | MIT |
| [humanlayer](https://github.com/humanlayer/humanlayer) | Shared workspace for running and steering coding agents. The hosted version has closed, so you have to run it yourself | Active | 2026-12-29 | Apache-2.0 |
| [continue](https://github.com/continuedev/continue) | Editor extensions for building your own coding assistant. Discontinued after Cursor bought Continue in June 2026 | Archived | 2026-07-20 | Apache-2.0 |
| [Roo-Code](https://github.com/RooCodeInc/Roo-Code) | Editor extension with separate agent modes for different coding jobs. The team stopped work on it in May 2026 | Archived | 2026-05-15 | Apache-2.0 |
| [99](https://github.com/ThePrimeagen/99) | ThePrimeagen's experimental AI agent plugin for Neovim | Dormant | 2026-06-11 | None found |
| [ProxyAI](https://github.com/carlrobertoh/ProxyAI) | Coding assistant for JetBrains editors | Dormant | 2026-05-28 | Apache-2.0 |
| [aider](https://github.com/Aider-AI/aider) | Pair programming with a model in your terminal | Dormant | 2026-05-22 | Apache-2.0 |
| [tabby](https://github.com/TabbyML/tabby) | Code completion server you can use in place of GitHub Copilot | Archived | 2026-06-30 | Apache-2.0 |

## Chat with your documents

| Tool | What it does | Status | Last commit | Licence |
| --- | --- | --- | --- | --- |
| [pipeshub-ai](https://github.com/pipeshub-ai/pipeshub-ai) | Search across 30+ work sources with cited answers that respect file permissions | Active | 2026-12-31 | Apache-2.0 |
| [LightRAG](https://github.com/HKUDS/LightRAG) | Answers questions from your documents using a knowledge graph | Active | 2026-12-25 | MIT |
| [Onyx](https://github.com/onyx-dot-app/onyx) | Chat and search across your company's documents and apps | Active | 2027-01-01 | MIT |
| [RAGFlow](https://github.com/infiniflow/ragflow) | Chat with large document collections, including complex layouts | Active | 2027-01-01 | Apache-2.0 |
| [anything-llm](https://github.com/Mintplex-Labs/anything-llm) | Desktop and Docker app for chatting with your documents, with agents and MCP support | Active | 2026-12-31 | MIT |
| [Paperless-AI](https://github.com/clusterzx/paperless-ai) | Adds automatic tagging and document chat to a Paperless-ngx archive | Active | 2026-12-31 | MIT |
| [PrivateGPT](https://github.com/zylon-ai/private-gpt) | Ask questions about your documents without them leaving your machine | Active | 2026-12-14 | Apache-2.0 |
| [Khoj](https://github.com/khoj-ai/khoj) | Assistant that answers from your documents or the web and can run scheduled tasks. Now in maintenance mode | Active | 2026-12-19 | AGPL-3.0 |
| [claude-context](https://github.com/zilliztech/claude-context) | Code search that gives coding agents context from your whole codebase | Slowing | 2026-11-24 | MIT |
| [serviette](https://github.com/pathwaycom/serviette) | Document question server that stays in sync with your files and works with 8 vector databases. Needs a free Pathway licence key | Slowing | 2026-11-10 | MIT |
| [vanna](https://github.com/vanna-ai/vanna) | Python library that turns questions into SQL | Archived | 2026-02-02 | MIT |

## Research and AI search

| Tool | What it does | Status | Last commit | Licence |
| --- | --- | --- | --- | --- |
| [local-deep-research](https://github.com/LearningCircuit/local-deep-research) | Research assistant that searches in several rounds before it answers | Active | 2027-01-01 | MIT |
| [gpt-researcher](https://github.com/assafelovic/gpt-researcher) | Agent that researches a topic on the web or in your files and writes a cited report | Active | 2026-12-27 | Apache-2.0 |
| [open-notebook](https://github.com/lfnovo/open-notebook) | Open-source take on NotebookLM | Active | 2026-12-29 | MIT |
| [Morphic](https://github.com/miurla/morphic) | AI search that writes an answer and links its sources | Active | 2026-12-31 | Apache-2.0 |
| [Vane (formerly Perplexica)](https://github.com/ItzCrazyKns/Vane) | Searches the web and answers with sources, as an alternative to Perplexity | Active | 2026-12-02 | MIT |
| [SurfSense](https://github.com/MODSetter/SurfSense) | Ask questions across your files, web pages and notes. An alternative to NotebookLM | Slowing | 2026-11-23 | Apache-2.0 |
| [RD-Agent](https://github.com/microsoft/RD-Agent) | Microsoft agent that automates parts of research and development work | Slowing | 2026-09-23 | MIT |
| [local-deep-researcher](https://github.com/langchain-ai/local-deep-researcher) | Web research and report writing with a local model | Archived | 2026-10-15 | MIT |
| [maestro](https://github.com/murtaza-nasir/maestro) | Plans research and writes reports with citations, drawing on your own document library | Dormant | 2026-04-16 | AGPL-3.0 |

## Computer and browser agents

| Tool | What it does | Status | Last commit | Licence |
| --- | --- | --- | --- | --- |
| [openwork](https://github.com/different-ai/openwork) | Alternative to Claude Cowork, built on OpenCode | Active | 2026-12-31 | MIT |
| [cua](https://github.com/trycua/cua) | Sandboxes and desktop control for agents that operate a computer | Active | 2027-01-01 | MIT |
| [browser-use](https://github.com/browser-use/browser-use) | Lets agents operate websites | Active | 2026-12-26 | MIT |
| [firecrawl](https://github.com/firecrawl/firecrawl) | Turns websites into markdown or structured data for language models | Active | 2026-12-31 | AGPL-3.0 |
| [BrowserSkill](https://github.com/Tencent/BrowserSkill) | Command line tool and extension that let an agent work in your own logged-in browser | Active | 2026-12-29 | MIT |
| [Agent-S](https://github.com/simular-ai/Agent-S) | Framework for agents that use a computer through its screen | Active | 2026-12-31 | Apache-2.0 |
| [nanobrowser](https://github.com/nanobrowser/nanobrowser) | Chrome extension that lets an agent do tasks in your browser | Active | 2026-12-29 | Apache-2.0 |
| [OmniParser](https://github.com/microsoft/OmniParser) | Microsoft tool that turns screenshots into a list of on-screen elements for agents to use | Slowing | 2026-11-24 | Other |
| [self-operating-computer](https://github.com/OthersideAI/self-operating-computer) | Lets vision models operate a computer | Slowing | 2026-12-21 | MIT |
| [OpenRoom](https://github.com/MiniMax-AI/OpenRoom) | Desktop in the browser where an agent operates the apps, from MiniMax | Dormant | 2026-03-29 | MIT |

## Image generation

| Tool | What it does | Status | Last commit | Licence |
| --- | --- | --- | --- | --- |
| [InvokeAI](https://github.com/invoke-ai/InvokeAI) | Image and video generation studio with a layered canvas and node workflows | Active | 2027-01-01 | Apache-2.0 |
| [ComfyUI](https://github.com/comfyanonymous/ComfyUI) | Node-based interface for image, video and audio generation models, run on your own GPU | Active | 2026-12-31 | GPL |
| [stable-diffusion.cpp](https://github.com/leejet/stable-diffusion.cpp) | Stable Diffusion and Flux inference in plain C/C++, no Python needed | Active | 2026-12-27 | MIT |
| [SwarmUI](https://github.com/mcmonkeyprojects/SwarmUI) | Simpler interface for image and video generation that runs ComfyUI underneath | Active | 2026-12-29 | MIT |
| [Fooocus](https://github.com/lllyasviel/Fooocus) | Image generator that hides most of the settings so you can work from a prompt | Dormant | 2025-09-02 | GPL |
| [Forge](https://github.com/lllyasviel/stable-diffusion-webui-forge) | Fork of the AUTOMATIC1111 interface that uses less memory | Dormant | 2025-06-26 | AGPL-3.0 |
| [Stable Diffusion web UI](https://github.com/AUTOMATIC1111/stable-diffusion-webui) | Long-running browser interface for Stable Diffusion, with a large range of extensions | Dormant | 2024-07-27 | AGPL-3.0 |

## Speech and voice

| Tool | What it does | Status | Last commit | Licence |
| --- | --- | --- | --- | --- |
| [whisper.cpp](https://github.com/ggml-org/whisper.cpp) | Speech-to-text with OpenAI's Whisper models in C/C++ | Active | 2026-12-11 | MIT |
| [Vibe](https://github.com/thewh1teagle/vibe) | Desktop app that transcribes audio and video files | Active | 2026-12-02 | MIT |
| [Handy](https://github.com/cjpais/Handy) | Press a shortcut, speak, and your words appear in whatever app you are using | Active | 2026-12-21 | MIT |
| [Piper](https://github.com/OHF-Voice/piper1-gpl) | Small text-to-speech engine, also used for voices in Home Assistant | Active | 2026-12-28 | GPL |
| [Kokoro FastAPI](https://github.com/remsky/Kokoro-FastAPI) | API server for the Kokoro text-to-speech model, packaged for Docker | Active | 2026-12-31 | Apache-2.0 |
| [Meetily](https://github.com/Zackriya-Solutions/meetily) | Desktop app that records meetings, transcribes them and writes a summary | Active | 2026-12-25 | MIT |
| [WhisperX](https://github.com/m-bain/whisperX) | Whisper transcription with word-level timestamps and speaker labels | Active | 2026-12-24 | BSD-2-Clause |
| [Fish Speech](https://github.com/fishaudio/fish-speech) | Text-to-speech and voice cloning models with a local web interface | Slowing | 2026-10-30 | Other |
| [faster-whisper](https://github.com/SYSTRAN/faster-whisper) | Whisper transcription rebuilt on CTranslate2 for speed | Slowing | 2026-12-21 | MIT |
| [Speaches](https://github.com/speaches-ai/speaches) | OpenAI-compatible server for speech-to-text and text-to-speech models | Dormant | 2026-04-17 | MIT |
| [Coqui TTS](https://github.com/coqui-ai/TTS) | Text-to-speech toolkit that covers many languages. Development has moved to a fork, idiap/coqui-ai-TTS | Dormant | 2024-02-10 | GPL |

## Home and phone apps

| Tool | What it does | Status | Last commit | Licence |
| --- | --- | --- | --- | --- |
| [Home Assistant](https://github.com/home-assistant/core) | Runs your smart home from a box in your house, with voice control you can keep local | Active | 2027-01-01 | Apache-2.0 |
| [Off Grid](https://github.com/alichherawalla/off-grid-mobile-ai) | iPhone and Android app for offline chat, or for connecting to a model server at home | Active | 2026-12-31 | MIT |
| [PhotoPrism](https://github.com/photoprism/photoprism) | Photo library that tags and sorts your pictures so you can search them | Active | 2026-12-31 | AGPL-3.0 |
| [Immich](https://github.com/immich-app/immich) | Photo and video backup from your phone, with search by person, place or what is in the picture | Active | 2026-12-26 | AGPL-3.0 |
| [Paperless-ngx](https://github.com/paperless-ngx/paperless-ngx) | Turns scanned letters and bills into a searchable archive | Active | 2027-01-01 | GPL |
| [Frigate](https://github.com/blakeblackshear/frigate) | Records your security cameras and spots people, cars and animals on your own hardware | Active | 2026-12-30 | MIT |
| [Karakeep](https://github.com/karakeep-app/karakeep) | Saves links, notes and images, and can tag them with a local model | Active | 2026-12-30 | AGPL-3.0 |
| [PocketPal AI](https://github.com/a-ghorbani/pocketpal-ai) | iPhone and Android app that runs small models on the phone itself | Active | 2026-12-30 | MIT |
| [AI Edge Gallery](https://github.com/google-ai-edge/gallery) | Google's phone app for trying models that run on the phone | Active | 2026-12-17 | Apache-2.0 |
| [ChatterUI](https://github.com/Vali-98/ChatterUI) | Android chat app that runs models on the phone or connects to your own server | Active | 2026-12-29 | AGPL-3.0 |

## Developer libraries

| Tool | What it does | Status | Last commit | Licence |
| --- | --- | --- | --- | --- |
| [pydantic-ai](https://github.com/pydantic/pydantic-ai) | Python agent framework from the makers of Pydantic | Active | 2026-12-31 | MIT |
| [executorch](https://github.com/pytorch/executorch) | Runs PyTorch models on phones and embedded devices | Active | 2027-01-01 | BSD |
| [LiteRT](https://github.com/google-ai-edge/litert) | Google's runtime for machine learning models on phones and edge devices | Active | 2026-12-31 | Apache-2.0 |
| [flashinfer](https://github.com/flashinfer-ai/flashinfer) | GPU kernels for language model servers | Active | 2026-12-31 | Apache-2.0 |
| [agent-framework](https://github.com/microsoft/agent-framework) | Microsoft's framework for agents and multi-agent workflows in Python and .NET | Active | 2026-12-31 | MIT |
| [playwright](https://github.com/microsoft/playwright) | Browser testing and automation framework from Microsoft | Active | 2026-12-31 | Apache-2.0 |
| [LiteRT-LM](https://github.com/google-ai-edge/LiteRT-LM) | Google's framework for running language models on phones and other edge devices | Active | 2026-12-31 | Apache-2.0 |
| [haystack](https://github.com/deepset-ai/haystack) | Python framework for document search, question answering and chatbots | Active | 2026-12-30 | Apache-2.0 |
| [langchain](https://github.com/langchain-ai/langchain) | Framework for building apps and agents on top of language models | Active | 2026-12-31 | MIT |
| [openai-agents-python](https://github.com/openai/openai-agents-python) | OpenAI's Python library for multi-agent workflows | Active | 2027-01-01 | MIT |
| [agno](https://github.com/agno-agi/agno) | Platform for building agents, teams of agents and workflows, with memory and knowledge stores | Active | 2026-12-31 | Apache-2.0 |
| [crewAI](https://github.com/crewAIInc/crewAI) | Python framework that gives each agent a role and has them work together | Active | 2026-12-31 | MIT |
| [genkit](https://github.com/genkit-ai/genkit) | Google's framework for adding AI features to JavaScript, Go and Python apps | Active | 2026-12-28 | Apache-2.0 |
| [puppeteer](https://github.com/puppeteer/puppeteer) | A JavaScript API for Chrome and Firefox | Active | 2026-12-31 | Apache-2.0 |
| [txtai](https://github.com/neuml/txtai) | Python framework for semantic search and language model workflows | Active | 2026-12-31 | Apache-2.0 |
| [stagehand](https://github.com/browserbase/stagehand) | Browser automation framework you can direct in plain English | Active | 2026-12-24 | MIT |
| [pathway](https://github.com/pathwaycom/pathway) | Python framework for live data pipelines, including ones that feed language models | Active | 2026-12-31 | Other |
| [llama_index](https://github.com/run-llama/llama_index) | Framework for feeding your documents to language models and agents | Active | 2026-12-21 | MIT |
| [graphiti](https://github.com/getzep/graphiti) | Builds knowledge graphs that agents can update and query as facts change | Active | 2027-01-01 | Apache-2.0 |
| [camel](https://github.com/camel-ai/camel) | Framework for building systems of cooperating agents | Active | 2026-12-30 | Apache-2.0 |
| [ragbits](https://github.com/deepsense-ai/ragbits) | Python building blocks for generative AI apps | Active | 2026-12-28 | MIT |
| [graphrag](https://github.com/microsoft/graphrag) | Microsoft research project that answers questions from documents using a knowledge graph. Mostly in maintenance mode | Active | 2026-12-14 | MIT |
| [NeMo-Agent-Toolkit](https://github.com/NVIDIA/NeMo-Agent-Toolkit) | NVIDIA library for connecting and tuning groups of agents. NVIDIA has ended support for it | Archived | 2026-12-08 | Apache-2.0 |
| [autogen](https://github.com/microsoft/autogen) | Microsoft's earlier framework for cooperating agents, since replaced by its Agent Framework | Archived | 2026-11-12 | Other |

## How we check

Active means a commit in the past 30 days and at least 20 in the past year. Slowing means one in the past 180 days. Dormant means none for longer than that. Archived means the owners have closed the project.

Only the main branch is counted, and a finished tool may not need many commits. To suggest a tool or a correction, open an issue.

## Licence and credits

Shared under [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/). The list started from [awesome-selfhosted-data](https://github.com/awesome-selfhosted/awesome-selfhosted-data) (CC BY-SA 3.0) and [awesome-local-llm](https://github.com/rafska/awesome-local-llm) (MIT), with more projects added.
