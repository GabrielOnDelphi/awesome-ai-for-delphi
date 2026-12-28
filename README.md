# Awesome AI for Delphi - MCP servers, AI coding tools and LLM libraries

A curated list of AI tools for Delphi and Object Pascal developers: MCP servers, RAD Studio IDE plugins, Claude Code skills and agents, and libraries that call an LLM (OpenAI, Claude, Gemini, Mistral, DeepSeek or a local model) from your own Delphi program.
Important note: small tools/libraries that have too few stars or no recent activity have not been added to this list.

**What do you want to do?**

- **Let an AI agent (Claude Code, Cursor, Codex) compile, debug, search or test your Delphi project:** see [MCP Servers for Delphi](#mcp-servers-for-delphi) and [Claude Code Skills & Agents for Delphi](#claude-code-skills--agents-for-delphi).
- **Get AI help inside the Delphi IDE:** see [AI Plugins for the Delphi IDE (RAD Studio)](#ai-plugins-for-the-delphi-ide-rad-studio).
- **Add AI to your own Delphi application:** see [LLM API Libraries for Delphi](#llm-api-libraries-for-delphi) and [AI Frameworks for Delphi](#ai-frameworks-for-delphi).
- **Run an LLM offline, with no cloud and no API key:** see [Local / Offline LLMs in Delphi](#local--offline-llms-in-delphi).

**Focus:** 
Actively maintained projects. Most are open source, some have a source-available licence. Commercial tools are listed separately and clearly marked. A few entries also work with Lazarus / Free Pascal: look for the `[Lazarus]` and `[FPC]` tags.

---

## Contents

- [Apps](#apps)
- [MCP Servers for Delphi](#mcp-servers-for-delphi)
- [MCP Libraries for Delphi](#mcp-libraries-for-delphi)
- [AI Plugins for the Delphi IDE (RAD Studio)](#ai-plugins-for-the-delphi-ide-rad-studio)
- [Claude Code Skills & Agents for Delphi](#claude-code-skills--agents-for-delphi)
- [LLM API Libraries for Delphi](#llm-api-libraries-for-delphi)
  - [Anthropic / Claude](#anthropic--claude)
  - [OpenAI](#openai)
  - [Google Gemini](#google-gemini)
  - [Mistral](#mistral)
  - [Groq](#groq)
  - [DeepSeek](#deepseek)
  - [Hugging Face](#hugging-face)
  - [Stability AI / Image Generation](#stability-ai--image-generation)
- [AI Frameworks for Delphi](#ai-frameworks-for-delphi)
- [Local / Offline LLMs in Delphi](#local--offline-llms-in-delphi)
- [Machine Learning & Neural Networks](#machine-learning--neural-networks)
- [ONNX & Model Inference](#onnx--model-inference)
- [Image Generation](#image-generation)
- [Community](#community)
- [Commercial Tools](#commercial-tools)


---

## MCP Servers for Delphi

*MCP (Model Context Protocol) servers let AI agents such as Claude Code, Claude Desktop and Cursor interact with Delphi tooling directly.*

* [Delphi-MCP-Server](https://github.com/GDKsoftware/Delphi-MCP-Server).  
MCP server in pure Delphi that you extend with your own tools, resources and prompts. HTTP (localhost:3000/mcp by default) and stdio. Works with Claude Code and Codex. Windows and Linux, Delphi 11 or later.  
`[Claude Code]`

* [Delphi-LSP-MCP-Server](https://github.com/SkybuckFlying/Delphi-LSP-MCP-Server).  
Routes MCP calls to Embarcadero's `DelphiLSP.exe` for live code intelligence: go-to-definition, find references, symbol search. Requires a valid Delphi license. Can also use the Free Pascal language server (`pasls.exe`).  
`[FPC]`

* [Delphi RAG Lint (drag-lint)](https://github.com/Alexl-git/Delphi-RAG-Lint).  
Indexes a Delphi project (units, symbols, calls, `uses` lines) into a local SQLite database, so the AI asks "who calls X?" or "what breaks if I change X?" instead of grepping. Also a linter (over 800 rules, more than 160 auto-fixable) and a planner that breaks circular unit references. Pure Delphi, no cloud AI. Runs as CLI, LSP server, MCP server and RAD Studio 13 plugin. [Website](https://www.delphi-rag-lint.com).  
`[Claude Code]` `[RAD Studio 13]`

* [DPT — Delphi Processing Tools](https://github.com/WladiD/WDDelphiTools/tree/master/Projects/DPT).  
CLI "Swiss Army Knife" for Delphi with a standalone MCP server that **lets Claude Code run and debug your Delphi program end-to-end**. The `McpDebugger` exposes:
  - Build a project from its `.dproj`, then start / stop / terminate the debug session
  - Set, list, remove hardware breakpoints
  - Continue, step into, step over, async wait-until-paused
  - Inspect stack trace, local variables, fields, registers, stack memory, arbitrary memory
  - Read disassembly

  Paired with the `AiSession` workflow engine, which gives the AI instructions and keeps track of lint results, and with general build / CI-CD / IDE automation.  
`[Claude Code]`

* [Autopilot for Delphi](https://github.com/GabrielOnDelphi/Autopilot-for-Delphi).  
Hands the controls of your **running** VCL/FMX app to the AI. The AI clicks the buttons, types into the edit boxes, reads the labels, reads and changes any published property, and takes screenshots. No human at the keyboard. It all happens in the background: Autopilot never moves your mouse, so you keep working while the AI tests your app.
  - Every control by its Delphi name (`frmMain.btnSave`), also controls with no window handle, like `TLabel` and `TSpeedButton`
  - A real MCP server, built in. No network port: a named pipe that only your own Windows user can open
  - Repeatable GUI tests with no AI: your DUnitX tests start the app, click, type and check the result with `Assert`
  - Not only testing: the AI can operate your program (bulk data entry, batch work, reproducing a bug report, proofreading the GUI)
  - Your app can give the AI its own commands (`RegisterAutopilotCommand`), and an IDE package lets the AI drive the Delphi 13 IDE itself

  Off in your Release build. Delphi 10.3 Rio to 13 Florence. Win32/Win64 (VCL and FMX), Android (FMX). Works with Claude Code, Kai, Claude Desktop, Cursor, Cline. No third-party dependencies. [Website](https://gabrielmoraru.com/autopilot).  
`[Claude Code]` `[VCL]` `[FMX]` `[Android]` `[Free]`

* [pastree-mcp](https://github.com/oskliar83/pastree-mcp).  
MCP server with a semantic index of a Delphi project group: references, callers, impact, rename, unit dependencies, compile. Pre-1.0.  
`[Claude Code]`

* [Delphi Debugger for VS Code and AI Agents](https://github.com/csm101/delphi-visual-studio-code-debugger).  
Debugger for Win32 and Win64 programs that works without the RAD Studio IDE. The MCP server gives the AI 77 tools: breakpoints, stepping, local variables, expressions, code coverage and profiling. The same engine is also a VS Code debugger. Delphi 10.3 or later.  
`[Claude Code]` `[VS Code]`

* [Daofy](https://github.com/chinawsb/daofy).  
MCP server that compiles Delphi and Lazarus projects and searches a knowledge base of the RTL/VCL source, your own project and the help files. Includes GUI test automation. Written in Python. The main page is in Chinese, with an [English version](https://github.com/chinawsb/daofy/blob/HEAD/README_EN.md).  
`[Lazarus]`

* [Delphi IDE Remote MCP](https://github.com/soporte-defontsoft/delphi-ide-remote-mcp).  
Turns a Windows PC with RAD Studio into a remote build machine for AI agents: language server, builds and deployment, from any platform. Needs a licensed RAD Studio / Delphi 11 or later on that PC.  

* [MCP File Tools](https://github.com/dimitar-grigorov/mcp-file-tools).  
Lets the AI read and edit files that are not UTF-8, such as old Delphi units in Windows-1251, and keeps the original encoding, BOM and line endings. 45 encodings.  

* [Lazarus MCP Assistant](https://github.com/tnt4brain/lazarus-mcp-assistant).  
MCP server that runs inside the Lazarus IDE: 159 tools to read, edit, build and debug the open project. Not for Delphi.  
`[Claude Code]` `[Lazarus]`

* [mcp-delphi](https://github.com/flydev-fr/mcp-delphi).  
MCP server that builds and cleans Delphi and Lazarus/FPC projects.  
`[Lazarus]`

* [Context4D](https://context4d.gdksoftware.com/).  
Free online MCP server by GDK Software that gives the AI facts about Delphi: idioms and quirks, a library catalog, examples that compile, and which unit declares a type or routine.  
`[Claude Code]`

---

## MCP Libraries for Delphi

*Build your own MCP server in Delphi. Commercial MCP libraries are listed under [Commercial Tools](#commercial-tools).*

* [mcp-server-delphi](https://github.com/danieleteti/mcp-server-delphi).  
MCP library on DMVCFramework, by Daniele Teti: expose tools, resources and prompts through attributes and RTTI. Also has an MCP client and an LLM agent. stdio and HTTP transports. Delphi 11 or later.  

* [MCPConnect](https://github.com/delphi-blocks/MCPConnect).  
Attribute-driven framework for building MCP servers in Delphi, with its own JSON-RPC library. HTTP and stdio transports, OAuth 2.1.  

* [mORMot2 MCP Server](https://github.com/JavierusTk/mORMot-MCP-Server).  
MCP server implementation on the mORMot2 framework, made to be extended with your own tools, resources and prompts. stdio and HTTP transports. Delphi 10.3 or later.  

---

## AI Plugins for the Delphi IDE (RAD Studio)

*AI assistance built into or plugged into RAD Studio / Delphi IDE.*

* [RAD Studio 13 Smart CodeInsight — Claude Patch](https://blogs.embarcadero.com/rad-studio-13-smart-codeinsight-claude-patch-released/).  
Official Embarcadero patch in GetIt that updates the Claude support of the IDE's Smart CodeInsight to newer Claude models (Opus 4.5, Sonnet 4.5, Haiku 4.5).  
`[RAD Studio 13]`

* [Delphi AI Developer](https://github.com/Code4Delphi/Delphi-AI-Developer).  
Open-source RAD Studio IDE plugin. Chat, code generation, and refactoring directly inside the IDE. Multi-provider: OpenAI, Gemini, Mistral, Groq, and Ollama for offline use.  

* [FusionAI](https://github.com/AliDehbansiahkarbon/FusionAI).  
IDE plugin, successor of ChatGPTWizard: ChatGPT, Gemini, Claude and offline Ollama inside the IDE. RAD Studio 10.1 Berlin to 11 Alexandria.  

* [RadIA](https://github.com/regyssilveira/RadIA-Plugin).  
AI chat and agent inside the IDE. It can edit the project, build it, run tests, control the debugger and work with the Form Designer, and it asks for your consent. Works with OpenAI, Claude, Gemini, Ollama and other providers, or with the command-line tools of Codex, Claude, Gemini or Copilot. Delphi 12 and 13.  

* [DelphiRefactoringLight](https://github.com/jaenicke/DelphiRefactoringLight).  
IDE refactorings built on DelphiLSP (rename, find references, extract method), plus an MCP bridge so AI agents can call them.  
`[Claude Code]`

* [StaticCodeAnalyser](https://github.com/nrodear/StaticCodeAnalyser).  
Static analysis plugin for Delphi 12 and 13: over 200 rules, and a "Copy AI prompt" command that copies a finding as a ready prompt for Claude. Pre-1.0.  

---

## Claude Code Skills & Agents for Delphi

*Claude Code skills, agents, and standalone tools that enhance the Delphi + AI workflow.*

* [ClaudeCode TokenVampire](https://github.com/GabrielOnDelphi/ClaudeCode_TokenVampire).  
Real-time token monitor for Claude Code's 5-hour session. Windows tray app: color-coded bar chart, cache hit rate, a cold-cache warning, cost estimate per model. Reads local files and uses no tokens by default. Free and open source.  
`[Claude Code]`

* [Claude-Tools-for-Delphi](https://github.com/GabrielOnDelphi/Claude-Tools-for-Delphi).  
Claude Code skills and agents for Delphi programmers: code review, compile, doc drift update, and more.  
`[Claude Code]`

* [delphi-dev](https://github.com/adrianosantostreina/delphi-dev).  
Claude Code plugin that applies the Delphi Style Guide, Clean Code and SOLID. Commands for code review, project audit, new projects and DUnitX tests.  
`[Claude Code]`

* [HTML to Delphi FMX](https://github.com/dondonondon/HTML-To-Delphi-FMX).  
Six agent skills that turn HTML/CSS, a screenshot or a written brief into native FireMonkey forms that you can still edit in the Form Designer.  
`[FMX]`

* [delphi-ai-skills](https://github.com/danieleteti/delphi-ai-skills).  
Skills about the Delphi language, code smells, DMVCFramework, WebAPI and JSON-RPC, for Claude, Gemini, Cursor and Codex.  

* [delphiskills](https://github.com/svanas/delphiskills).  
Book-grounded skills for reviewing, writing, refactoring, testing and compiling Delphi 11+ code, for Claude Code or Codex.  
`[Claude Code]`

* [claude-delphi](https://github.com/gsut/claude-delphi).  
Hooks, sub-agents and Python tools for safely refactoring and debugging legacy Delphi VCL and SQL code with Claude Code.  
`[Claude Code]`

* [delphi-spec-kit](https://github.com/delphicleancode/delphi-spec-kit).  
Rules, skills and steering files for Delphi, ready for Claude Code, Cursor, GitHub Copilot, Gemini and Kiro.  

* [claude-skills (vldg)](https://github.com/vldg/claude-skills).  
One skill: publishes a Delphi component on TMS Smart Setup, DPM and GetIt.  
`[Claude Code]`

* [delphi-lookup](https://github.com/JavierusTk/delphi-lookup).  
Fast Delphi symbol search for AI agents, from the command line. Its own LSP server gives Claude Code go-to-definition, hover and find references on `.pas` files. Delphi 12 or later.  
Source-available: MIT with Commons Clause (you may not sell it).  
`[Claude Code]`

* [AgentBuild for Delphi](https://github.com/GabrielOnDelphi/AgentBuild-for-Delphi).  
MSBuild wrapper that gives Claude Code compact JSON compiler results instead of long build logs. Runs PreBuild/PostBuild events, adds source context to each error.  
Source-available: MIT with Commons Clause (you may not sell it).  
`[Claude Code]`

---

## Apps

*Standalone AI applications built in Delphi.*

* [ChatGPT (HemulGM)](https://github.com/HemulGM/ChatGPT).  
Native ChatGPT client built in Delphi. Ready builds for Windows, macOS, Linux and Android. iOS has no ready build.  
`[FMX]`

---

## LLM API Libraries for Delphi

*Libraries for calling cloud AI APIs directly from Delphi. MaxiDonkey maintains a comprehensive family of wrappers covering most major providers.*

### Anthropic / Claude

* [DelphiAnthropic](https://github.com/MaxiDonkey/DelphiAnthropic).  
Claude API wrapper (unofficial). Vision, prompt caching, batch processing, tool use, MCP connector, streaming, Managed Agents.  

### OpenAI

* [DelphiOpenAI](https://github.com/HemulGM/DelphiOpenAI).  
OpenAI wrapper: Responses, chat, images, audio, embeddings, function calling, fine-tuning. Also works with DeepSeek, Azure OpenAI, YandexGPT, Ollama, GigaChat and Qwen. Delphi 11 or later.  

* [DelphiGenAI](https://github.com/MaxiDonkey/DelphiGenAI).  
MaxiDonkey's OpenAI wrapper. Covers the GPT-5 series, vision, audio, image generation, embeddings and agentic workflows. Can also use local models through LM Studio.  

* [openai-delphi](https://github.com/landgraf-dev/openai-delphi).  
OpenAI client for Delphi and Lazarus. Covers most OpenAI API endpoints and needs no third-party library.  
`[Lazarus]`

### Google Gemini

* [DelphiGemini](https://github.com/MaxiDonkey/DelphiGemini).  
Google Gemini wrapper. Chat, agents, embeddings, code execution, image/audio/video/PDF input, image and video generation, caching.  

* [Gemini4Delphi](https://github.com/delmardelima/Gemini4Delphi).  
Small VCL example program that calls the Gemini API. The main page is in Portuguese.  

### Mistral

* [DelphiMistralAI](https://github.com/MaxiDonkey/DelphiMistralAI).  
Mistral text, vision, and audio models. Agentic conversations, embeddings, Codestral code generation, fine-tuning, batching, moderation.  

### Groq

* [DelphiGroqCloud](https://github.com/MaxiDonkey/DelphiGroqCloud).  
Groq LPU cloud API wrapper. Gives access to models from Meta, OpenAI, Mistral and Google. Chat, image analysis, audio transcription, tool use.  

### DeepSeek

* [DelphiDeepseek](https://github.com/MaxiDonkey/DelphiDeepseek).  
DeepSeek API wrapper: chat, the reasoning model, function calling, JSON output. Can also use local models through an LM Studio server.  

### Hugging Face

* [DelphiHuggingFace](https://github.com/MaxiDonkey/DelphiHuggingFace).  
Hugging Face Inference API. Object detection, text classification, sentiment analysis, image segmentation, speech-to-text, music generation.  

### Stability AI / Image Generation

* [DelphiStabilityAI](https://github.com/MaxiDonkey/DelphiStabilityAI).  
Stability.ai wrapper. Image generation, video generation, 3D generation, editing, and upscaling.  

---

## AI Frameworks for Delphi

*Full AI application frameworks written in or targeting Delphi.*

* [MakerAI](https://github.com/gustavoeenriquez/MakerAi).  
Embedded framework for building AI-powered Delphi apps — drop components into your project, compile into the EXE. Provides:
  - **Vector RAG** — semantic + hybrid search over embeddings (HNSW + BM25), SQL-like `VQL` query language
  - **Graph RAG** — knowledge graph with `GQL` (Cypher-like) queries, shortest-path, hub detection
  - **Autonomous agents** — directed graphs of AI nodes run on a thread pool, with checkpoints and human-in-the-loop approval
  - **Universal LLM connector** — swap OpenAI / Claude / Gemini / Grok / Mistral / DeepSeek / Ollama at runtime without code changes
  - **Workflows as components** (demo 051) - put the nodes and links of the agent graph on a form, with parallel branches that join again
  - **MCP protocol** support

  Typical use case: ingest PDFs → vector search → route chunks to Claude → manual approval → final summary, all inside a single Delphi EXE. Delphi 10.4 (limited), full support from Delphi 11.  
`[FPC]`

* [PasClaw](https://github.com/FMXExpress/PasClaw).  
Personal AI agent written in Object Pascal: command line, tool calling, MCP, scheduled tasks, skills, a small web UI and an OpenAI-compatible API. Works with Anthropic, OpenAI, Gemini and other providers.  
`[FPC]`

* [mormot2-ai](https://github.com/landrix/mormot2-ai).  
AI extension for the mORMot2 framework: MCP, LLM clients, agent loop, embeddings, vector search and RAG, plus its own inference engine in Object Pascal. Delphi 7 to 13. Early release (0.1.0).  
`[FPC]`

* [HelpChatAI](https://github.com/EtheaDev/Delphi-HelpChatAI).  
VCL and FMX components that put an AI help chat into your application. It answers the user's questions from your own documentation and opens with F1. Claude, OpenAI, Gemini or a local model. VCL: Delphi 10.4 or later; FMX: Delphi 12 or later.  
`[VCL]` `[FMX]`

* [LlamaKit](https://github.com/gustavoeenriquez/LlamaKit).  
Local LLM inference via llama.cpp GGUF models. Compiled Windows DLLs + Delphi wrappers. Zero network, no API keys. By the MakerAI author.  

* [SmartCore AI Components Pack](https://blogs.embarcadero.com/introducing-the-smartcore-ai-components-pack/).  
Official Embarcadero AI components pack. Engine-agnostic AI connection component (OpenAI, Claude, Gemini, Ollama), request components for text / images / structured JSON, and direct UI control binding. Use cases: chatbots, image generation, translation, data analysis. **Not easily accessible** - you get it through GetIt, and it requires RAD Studio 13.  
`[RAD Studio 13]` `[GetIt]`

---

## Local / Offline LLMs in Delphi

*Run LLMs locally from Delphi — no cloud, no API keys.*

* [llama-cpp-delphi](https://github.com/Embarcadero/llama-cpp-delphi).  
Official Embarcadero llama.cpp binding. Run GGUF models locally.  

* [llama-cpp-delphi (Cypheros)](https://github.com/Cypheros-de/Delphi11LlamaCppBindings).  
Newer fork of the Embarcadero binding, updated to a llama.cpp build from October 2026. GPU acceleration through CUDA, or CPU only. Delphi 11 or later.  

* [PasLLM](https://github.com/BeRo1985/pasllm).  
Inference engine written in Object Pascal, with no llama.cpp behind it. Runs Llama, Qwen, Mistral, Gemma and other models on the CPU, on Vulkan or on an Apple GPU. Delphi 11.2 or later. AGPL license.  
`[FPC]`

* [VindexLLM](https://github.com/tinyBigGAMES/VindexLLM).  
LLM inference engine written in Delphi. Runs a GGUF model on the GPU through Vulkan compute shaders. Supports only Gemma 3 4B for now. No Python and no CUDA: it needs only `vulkan-1.dll`, which normally comes with the graphics driver.  

---

## Machine Learning & Neural Networks

*Classical ML, neural networks, and training frameworks.*

* [TensorFlow.Delphi](https://github.com/Pigrecos/TensorFlow.Delphi).  
TensorFlow and Keras binding, based on TensorFlow 2.11. It aims to cover the complete API, but is still a work in progress. No Python needed.  

* [CAI NEURAL API](https://github.com/joaopauloschuler/neural-api).  
Deep learning library in Pascal: train and run neural networks, from image classification to transformers. The current version is for Lazarus / Free Pascal. For Delphi, use the older [version 2.0.0](https://github.com/joaopauloschuler/neural-api/releases/tag/v2.0.0).  
`[Lazarus]`

* [TONNXRuntime](https://github.com/hshatti/TONNXRuntime).  
Microsoft ONNX Runtime bindings for FreePascal and Delphi. Run pre-trained ONNX models. Has object detection examples (Faster R-CNN, YOLOv7).  
`[Lazarus]`

---

## ONNX & Model Inference

*Run trained models locally via ONNX or other runtimes.*

* [Delphi-YOLO-ONNX-RuntimeWrapper](https://github.com/SoftacomCompany/Delphi-YOLO-ONNX-RuntimeWrapper).  
YOLO object detection via ONNX Runtime, for VCL and FMX applications. Has a video detection demo.  

---

## Image Generation

*Stable Diffusion and generative image tools.*

* [DelphiStabilityAI](https://github.com/MaxiDonkey/DelphiStabilityAI).  
Stability.ai wrapper. Image generation, video generation, 3D generation, editing, and upscaling. (See [Stability AI / Image Generation](#stability-ai--image-generation) above for details.)  

* [Envision](https://github.com/hshatti/Envision).  
Runs the FLUX2 and ZImage image models on your own PC, in pure Pascal with no external dependencies. Can also edit an existing image (FLUX2). Delphi 12 or later.  
`[Lazarus]`

* [DALL-E (HemulGM)](https://github.com/HemulGM/DALL-E).  
DALL-E image generation client for Delphi.  

* [Stable-Diffusion-Desktop-Client](https://github.com/FMXExpress/Stable-Diffusion-Desktop-Client).  
FMX desktop client for Stable Diffusion, set up for Windows (macOS and Linux possible). Generates the images online through Replicate.com, so it needs an API key.  
`[FMX]`

---

## Community

* [Delphi-PRAXiS — AI & LLM discussions](https://en.delphipraxis.net/forum/43-ai-assisted-coding/).  
Community forum. Search "Claude", "AI", or "LLM" for ongoing threads on integrating AI into Delphi development.  

* [awesome-chatgpt (HemulGM)](https://github.com/HemulGM/awesome-chatgpt).  
General (non-Delphi) curated list of ChatGPT resources, tools, and projects. Useful background reading.  


---

## Commercial Tools

*Paid or source-available products. Clearly marked.*



* [Claude Code Training for Delphi Developers](https://training.gdksoftware.com/).  
Dedicated training by GDK Software. CLAUDE.md setup, MCP integration, Delphi-specific Claude Code workflows.  
`[Commercial]` `[Claude Code]`

* [nsoftware MCP SDK](https://www.nsoftware.com/mcpsdk).  
Components for building MCP servers and clients, event-driven, over stdio or HTTP. Also for C++Builder.  
`[Commercial]`

---

## Contributing

PRs welcome. Criteria:
- Must be AI-related AND Delphi/Pascal relevant
- Open-source highly preferred; commercial tools listed if uniquely valuable. Needs to clearly state so!!
- Dead projects (2+ years no updates) excluded unless irreplaceable
