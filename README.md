# Awesome Network Automation AI [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of awesome resources for applying Artificial Intelligence (AI), Large Language Models (LLMs), and Machine Learning (ML) to network automation.

The intersection of AI and network automation is moving fast — from LLM-powered assistants that generate device configs, to agentic workflows that troubleshoot networks, to ML models that predict outages. This list collects the best tools, frameworks, articles, talks, and learning resources in one place.

Maintained by [Packet Coders](https://www.packetcoders.io).

## Contents

- [Tools & Frameworks](#tools--frameworks)
- [LLM & Agent Tooling](#llm--agent-tooling)
- [Libraries & SDKs](#libraries--sdks)
- [Platforms & Products](#platforms--products)
- [Model Context Protocol (MCP)](#model-context-protocol-mcp)
- [Articles & Blog Posts](#articles--blog-posts)
- [Tutorials & Guides](#tutorials--guides)
- [Videos & Talks](#videos--talks)
- [Podcasts](#podcasts)
- [Courses & Training](#courses--training)
- [Books](#books)
- [Research Papers](#research-papers)
- [Datasets & Benchmarks](#datasets--benchmarks)
- [Newsletters](#newsletters)
- [Communities](#communities)

## Tools & Frameworks

*Open-source tools and frameworks that combine AI/ML with network automation.*

- [Packet Buddy](https://github.com/automateyournetwork/packet_buddy) - Dockerised Streamlit app that embeds a packet capture and answers questions about it conversationally, running fully locally against Ollama models.
- [Packet RAPTOR](https://github.com/automateyournetwork/packet_raptor) - Packet capture assistant that builds a RAPTOR recursive-summary tree over the capture before querying it, aimed at larger files than a flat retrieval approach handles well.

## LLM & Agent Tooling

*LLM-based assistants, copilots, and agentic systems for networking and engineering tasks.*

- [A2A Protocol](https://github.com/a2aproject/A2A) - Open Agent2Agent protocol, now under the Linux Foundation, for one agent to discover another through its agent card and hand it tasks over HTTP.
- [Agent Skills](https://github.com/addyosmani/agent-skills) - Pack of production engineering skills for coding agents covering spec-driven development, incremental implementation, code simplification, and review gates, portable across Claude Code, Cursor, Codex, and others.
- [Agent Skills Specification](https://agentskills.io/) - Open format for packaging instructions, scripts, and reference files into folders that coding agents such as Claude Code and Codex load on demand.
- [AGENTS.md](https://agents.md/) - Open format for a single Markdown file of project instructions that coding agents such as Codex read before working in a repository.
- [caveman](https://github.com/JuliusBrussee/caveman) - Agent skill that cuts output tokens by rewriting agent prose into a terse fragment style, with configurable compression levels and commands for commits and memory-file rewrites.
- [Claude Code](https://github.com/anthropics/claude-code) - Anthropic's agentic coding tool for the terminal and IDE that reads a codebase, edits files, and runs commands, extended through MCP servers, skills, and subagents.
- [Codex CLI](https://github.com/openai/codex) - OpenAI's open-source coding agent for the terminal that reads, edits, and runs code locally, configured through AGENTS.md, skills, and MCP servers.
- [GAIT](https://github.com/automateyournetwork/gait) - Version control system for AI conversations that commits, branches, and merges agent turns, and pins selected turns into a persistent memory layer injected into every later prompt.
- [herdr](https://herdr.dev/) - Terminal-native multiplexer for AI coding agents that gives each agent its own pane, with automatic state detection, detachable persistent sessions, and a socket API for orchestration.
- [Langflow](https://github.com/langflow-ai/langflow) - Visual builder for agents and LLM workflows in which models, prompts, and MCP tools are dragged onto a canvas, wired together, and served as an API.
- [MCPyATS](https://github.com/automateyournetwork/MCPyATS) - Containerised reference stack pairing Cisco pyATS with a LangGraph agent, a Streamlit frontend, and a set of MCP tool servers, plus an A2A adapter for agent-to-agent delegation.
- [NetBox ReAct Agent](https://github.com/automateyournetwork/netbox_react_agent) - ReAct agent that performs CRUD operations against the NetBox API from plain-English prompts, with separate branches for OpenAI models and local models via Ollama.
- [NetClaw](https://github.com/automateyournetwork/netclaw) - Agentic network engineering assistant built on OpenClaw, bundling hundreds of skills and MCP integrations across multi-vendor devices, controllers, labs, observability, and ITSM, with change gating, source-of-truth reconciliation, and an immutable audit trail.
- [NetCopilot](https://github.com/AnasProgrammer2/netcopilot) - SSH/Telnet/serial client with ARIA, an agent that runs diagnostic commands and explains root causes across Cisco, Juniper, Arista, Nokia SR-OS, Huawei VRP, MikroTik, Fortinet, Palo Alto, and F5 (source-available, BSL 1.1).
- [NetOps Skills](https://github.com/GTalksTech/netops-skills) - Claude Code plugin of network engineering skills covering device discovery and setup, read-only device snapshots saved to Git, health checks, CVE scans, post-quantum encryption readiness checks, draw.io diagrams, and config pushes that show every command for approval.
- [Ollama](https://github.com/ollama/ollama) - Runs open-weight models locally behind an OpenAI-compatible API, so existing SDK code can target local hardware by changing the base URL.
- [Open Responses](https://www.openresponses.org/) - Open specification, based on the OpenAI Responses API, for one LLM request and streaming schema that works across providers.
- [Open WebUI](https://github.com/open-webui/open-webui) - Self-hosted, extensible AI platform and chat interface that runs fully offline, supporting multiple LLM runners (Ollama, OpenAI-compatible APIs), RAG, and tool calling.
- [Ponytail](https://github.com/DietrichGebert/ponytail) - Plugin for AI coding agents (Claude Code, Codex, Copilot) that enforces a "reuse before you build" decision ladder to minimise new code.
- [Skills for Real Engineers](https://github.com/mattpocock/skills) - Collection of composable agent skills targeting common coding-agent failure modes, including TDD, code review, bug diagnosis, and codebase architecture improvement.
- [tinyspec](https://github.com/nmcdaines/tinyspec) - Small Rust CLI for spec-driven development with Claude Code, keeping Markdown specs in the repo that the agent refines into a plan and then implements.
- [Won't You Be My Neighbor](https://github.com/automateyournetwork/WontYouBeMyNeighbour) - Multi-agent platform in which agents self-configure and peer with one another over real OSPF and BGP implementations, using the routing control plane itself as the agent interconnect.

## Libraries & SDKs

*Programming libraries for building AI-driven network automation.*

- [Anthropic Python SDK](https://github.com/anthropics/anthropic-sdk-python) - Official Python library for the Claude API, covering messages, tool use, structured outputs, streaming, and token counting.
- [anydoc](https://github.com/firecrawl/anydoc) - Rust library and CLI that converts Word, PowerPoint, Excel, OpenDocument, RTF, EPUB, CSV, and PDF files into GitHub-Flavored Markdown for LLM and agent consumption, with Node.js, Python, and WebAssembly bindings and an installable Agent Skill.
- [Chroma](https://github.com/chroma-core/chroma) - Open-source embedding database that runs in-process or as a server, storing documents and vectors with metadata filters for RAG retrieval.
- [FastA2A](https://github.com/datalayer/fasta2a) - Framework-agnostic Python implementation of the A2A protocol that exposes an agent, such as a PydanticAI agent, as an A2A server.
- [GCF (Graph Compact Format)](https://github.com/blackwell-systems/gcf) - AI-native, lossless wire format for passing structured data to LLMs and agents, with a grammar reverse-engineered from tokenization and attention-level analysis and zero-dependency SDKs in six languages.
- [genai-prices](https://github.com/pydantic/genai-prices) - Maintained price data and library for calculating the cost of LLM API calls from token usage, including historic and time-of-day pricing.
- [Gradio](https://github.com/gradio-app/gradio) - Python library for building web UIs for ML and LLM apps, including chat interfaces, in a few lines of code.
- [LangChain](https://github.com/langchain-ai/langchain) - Framework providing chat model integrations, messages, tools, and a prebuilt agent loop across LLM providers.
- [LangGraph](https://github.com/langchain-ai/langgraph) - Low-level runtime for building agents as graphs of nodes with explicit typed state, checkpoints, and human-in-the-loop interrupts.
- [LlamaIndex](https://github.com/run-llama/llama_index) - Framework for RAG and agents over your own data, with document readers, indexes, vector, BM25, and fusion retrievers, and query and chat engines.
- [Monty](https://github.com/pydantic/monty) - Secure Python sandbox written in Rust for running code written by an LLM without a container, used by PydanticAI's code mode.
- [Neo4j GraphRAG for Python](https://github.com/neo4j/neo4j-graphrag-python) - Neo4j's official package for RAG over a graph database, with vector, hybrid, and Text2Cypher retrievers, LLM wrappers, and a knowledge-graph builder.
- [Netconan](https://github.com/intentionet/netconan) - Network configuration anonymizer that removes or replaces passwords, IP addresses, AS numbers, and sensitive words, useful before sending configs to a hosted LLM.
- [neterse](https://github.com/pcDamasceno/neterse) - Python library and CLI that rewrites verbose network CLI output into minimum-token renderings for LLM agents, dispatching on netmiko, scrapli, raw text or parsed rows. Pitting GCF, TOON, and its own encoders against each other to pick the smallest faithful candidate, with an MCP proxy that compacts upstream tool results.
- [OpenAI Python SDK](https://github.com/openai/openai-python) - Official Python library for the OpenAI API, covering the Responses and Chat Completions APIs, tool calling, and structured outputs, and usable against OpenAI-compatible endpoints.
- [OpenLLMetry](https://github.com/traceloop/openllmetry) - OpenTelemetry instrumentations for LLM providers, vector databases, and frameworks such as LlamaIndex and LangChain.
- [Pydantic AI Harness](https://pydantic.dev/docs/ai/harness/) - Capability library for PydanticAI agents adding code mode, prompt-injection defence, planning, memory, sub-agents, and context management.
- [Pydantic Evals](https://ai.pydantic.dev/evals/) - Evaluation framework for LLM systems built from datasets, cases, and evaluators, including LLM-as-a-judge, with reports in the terminal or Logfire.
- [Pydantic Graph](https://ai.pydantic.dev/graph/) - Typed graph and state machine library from the PydanticAI project for building multi-step agent workflows as nodes and edges in plain Python.
- [PydanticAI](https://github.com/pydantic/pydantic-ai) - Python agent framework from the Pydantic team with typed tools and dependencies, structured outputs, MCP toolsets, and support for most model providers.
- [tiktoken](https://github.com/openai/tiktoken) - Fast BPE tokeniser for OpenAI models, used to count tokens and estimate cost before sending a prompt.

## Platforms & Products

*Commercial and hosted platforms with AI network automation capabilities.*

- [Jev](https://typesafe.ai) - Hosted decision model from TypeSafe AI that returns typed classify, score, and yes/no judgments with calibrated probabilities instead of free text, suited to incident triage, runbook selection, and gating agent actions (proprietary).
- [Logfire](https://github.com/pydantic/logfire) - Observability platform from Pydantic built on OpenTelemetry that traces LLM calls, agent runs, tool calls, and token costs, with an open-source Python SDK and a hosted backend (proprietary).
- [NetPilot](https://netpilot.io) - Agent that builds lab topologies from plain-English descriptions, generating vendor-specific configs for Cisco, Juniper, Arista, Nokia, Palo Alto, and Fortinet and deploying them to cloud-hosted devices.
- [TopoAI](https://www.topoai.cc/) - Generates editable network topology diagram drafts from natural-language descriptions, sketches, and screenshots.

## Model Context Protocol (MCP)

*MCP servers and integrations exposing tooling to AI agents.*

- [niwashi-mcp](https://github.com/k3l0-dev/niwashi-mcp) - Schema-driven MCP server for Cisco ACI that lets an agent search the APIC object model, inspect a class schema, and run filtered queries without hardcoded class knowledge. Install with `uvx niwashi-mcp`. Read-only, source-available under a non-commercial licence.
- [ACI MCP Server](https://github.com/automateyournetwork/ACI_MCP) - MCP server for the Cisco ACI APIC that builds read and write tools from a configurable endpoint map, handling token-based authentication and APIC payload wrapping.
- [Auvik MCP Server](https://github.com/GTalksTech/auvik-mcp) - MCP server for Auvik network monitoring with 15 tools for alerts, inventory, hardware health, and statistics, where the only write is a guarded alert dismissal.
- [Catalyst Center MCP](https://github.com/richbibby/catalyst-center-mcp) - MCP server for Cisco Catalyst Center (formerly DNA Center) exposing device inventory, client, and site data for management and monitoring.
- [Cisco SD-WAN MCP](https://github.com/siddhartha2303/cisco-sdwan-mcp) - Read-only MCP server that queries Cisco vManage for SD-WAN fabric devices, policies, and operational state.
- [Cisco Secure Firewall FMC MCP](https://github.com/CiscoDevNet/CiscoFMC-MCP-server-community) - MCP server for Firepower Management Center that searches access policies by IP, FQDN, or identity indicator such as SGT and realm user, and resolves FTD devices to their assigned policies.
- [clab-mcp-server](https://github.com/seanerama/clab-mcp-server) - MCP server for ContainerLab that deploys and manages containerised network labs through the ContainerLab API.
- [cml-mcp](https://github.com/xorrkaz/cml-mcp) - MCP server for Cisco Modeling Labs covering lab lifecycle, topology, and node management.
- [F5 BIG-IP MCP](https://github.com/czirakim/F5.MCP.server) - MCP server for F5 BIG-IP that exposes iControl REST operations across virtual servers, pools, and profiles.
- [FastMCP](https://github.com/PrefectHQ/fastmcp) - Pythonic framework for building MCP servers and clients, with decorators for tools, resources, and prompts over STDIO and HTTP transports.
- [gridctl](https://github.com/gridctl/gridctl) - Gateway that aggregates multiple MCP servers and Agent Skills behind a single declarative YAML endpoint, with token-saving output conversion and per-call cost tracking.
- [Infrahub MCP](https://github.com/opsmill/infrahub-mcp) - MCP server from OpsMill for Infrahub, giving agents access to its schema-driven, version-controlled source of truth.
- [ISE MCP](https://github.com/automateyournetwork/ISE_MCP) - MCP server that exposes Cisco ISE REST endpoints as FastMCP tools generated from a JSON endpoint map, with per-tool result filtering and streamable HTTP transport.
- [Itential MCP Server](https://github.com/itential/itential-mcp) - MCP server for the Itential Platform covering workflow orchestration, configuration management, compliance, and platform health.
- [Junos MCP Server](https://github.com/Juniper/junos-mcp-server) - Official Juniper MCP server bridging MCP clients and Junos devices over PyEZ and NETCONF, with configuration management tools.
- [MCP Gateway](https://github.com/jongaudu/mcp-gateway) - Proxy server that consolidates multiple MCP backend servers behind a single endpoint, with lazy schema loading and a web dashboard.
- [MCP Inspector](https://github.com/modelcontextprotocol/inspector) - Official developer tool for connecting to an MCP server, listing and calling its tools, and viewing the protocol messages, with web, CLI, and terminal interfaces.
- [mcpo](https://github.com/open-webui/mcpo) - Proxy server that exposes any MCP tool as an OpenAPI-compatible HTTP endpoint, making MCP tooling usable from standard web APIs and agents.
- [Meraki Magic MCP](https://github.com/CiscoDevNet/meraki-magic-mcp-community) - Community MCP server from CiscoDevNet covering the Meraki Dashboard API across wireless, switching, security, and diagnostics.
- [Model Context Protocol](https://modelcontextprotocol.io/) - Specification and documentation for MCP, the open protocol for connecting LLM applications to tools, resources, and prompts, now under the Linux Foundation's Agentic AI Foundation.
- [Nautobot MCP](https://github.com/kvncampos/nautobot_mcp) - MCP server for Nautobot with STDIO and HTTP deployments, including embedding search and RAG over network source-of-truth data.
- [NetBox MCP](https://github.com/automateyournetwork/NetBox_MCP) - Full-CRUD MCP server for NetBox covering 119 object types across all ten API apps through eight generic tools, including next-available IP, prefix, VLAN, and ASN allocation.
- [netbox-mcp-server](https://github.com/netboxlabs/netbox-mcp-server) - Official NetBox Labs MCP server providing read-only access to NetBox DCIM and IPAM data.
- [Netdryrun](https://github.com/netdryrun/Netdryrun) - MCP server that dry-runs a BGP or routing change in a real containerlab lab and returns a pass, fail or inconclusive verdict with evidence, so an agent can test a change before applying it. Also a CLI and GitHub Action.
- [Netmiko MCP](https://github.com/ktbyers/netmiko_mcp) - MCP server that gives AI agents controlled SSH access to network devices via Netmiko, with command whitelisting for safety.
- [pyATS MCP](https://github.com/automateyournetwork/pyATS_MCP) - MCP server wrapping Cisco pyATS and Genie so agents can run show commands, parse output into structured data, and apply configuration over STDIO JSON-RPC.
- [SonicWall NSM MCP Server](https://github.com/GTalksTech/sonicwall-mcp) - Read-only MCP server for SonicWall Network Security Manager SaaS with 46 tools for fleet posture, live firewall reads, and config changes.
- [tailscale-mcp](https://github.com/YawLabs/tailscale-mcp) - MCP server for managing Tailscale tailnets from AI assistants, covering devices, ACLs, DNS, auth keys, users, webhooks, and audit logs.
- [ThousandEyes MCP Server](https://github.com/CiscoDevNet/ThousandEyes-MCP-Server-official) - Official MCP server for ThousandEyes, letting an assistant query tests, alerts, outages, and BGP routing data.

## Articles & Blog Posts

*Notable articles, write-ups, and blog posts.*

- [AI Agent Trends Engineers Should Care About](https://danielbeck.dev/blog/ai-agent-trends-engineers-should-care-about/) - Overview of emerging AI agent trends relevant to engineers.
- [The PENE Framework for AI Network Operations](https://sifbaksh.com/blog/pene-framework-ai-network-operations/) - Introduces the PENE framework for applying AI to network operations.
- [The Schema-Driven LLM Query Pattern](https://www.packetcoders.io/the-schema-driven-llm-query-pattern/) - Describes a pattern that uses a defined schema to structure and validate LLM outputs for reliable, structured querying of network data.

## Tutorials & Guides

*Hands-on tutorials and how-to guides.*

- [AI for Network Engineers](https://gtalkstech.com/start/) - Getting-started guide with step-by-step AI labs on a small Cisco network and resource picks by topic.
- [NetAgents](https://netagents.ai/) - Field guide to agentic AI in networking, cataloguing what vendors and open-source projects are shipping, alongside explainers on MCP and the IETF drafts bringing it to network devices, agent security risks, and TM Forum autonomy levels.
- [NetOps Toolkit](https://github.com/GTalksTech/netops-toolkit) - Scripts, prompt packs, and lab files for AI-assisted network engineering, including Netmiko documentation pipelines, a FastMCP network assistant, and local model setup guides.

## Videos & Talks

*Conference talks, webinars, and video walkthroughs.*

- [Before You Let an AI Agent Touch Your Network, Set These 3 Guardrails](https://www.youtube.com/watch?v=dsY4_s3NL04) - Lab walkthrough of the Goose agent harness with a local model and an MCP server, covering tool labels, harness permission rules, and approval gates.
- [Build a Custom MCP Network Assistant With Python and FastMCP](https://www.youtube.com/watch?v=LZrmRdSMiJ0) - Builds a read-only MCP server with FastMCP and Netmiko, then uses it from Claude to diagnose an OSPF timer mismatch in a Cisco lab.
- [How to Use Claude Code as a Network Engineer](https://www.youtube.com/watch?v=njerxFIa974) - Lab walkthrough of Claude Code taking a network snapshot, building a health check skill, and adding a VLAN across six switches with a pre-check, post-check, and rollback.
- [I Automated My Network Documentation with AI and Python](https://www.youtube.com/watch?v=z89tfs7HV0I) - Walkthrough of five Python scripts that collect show commands, redact sensitive data, and produce a runbook and network diagram with an LLM.
- [I Spent 3 Years Learning AI as a Network Engineer. Here It Is in 12 Minutes](https://www.youtube.com/watch?v=2PYuCuwUogw) - Overview of five tools used for network engineering work: Claude Code, skills, Git, MCP servers, and hooks.
- [I Turned 5 Scripts Into One Command That Documents My Network](https://www.youtube.com/watch?v=LA3_eIaBM1E) - Walkthrough of a Python, Netmiko, and LLM API pipeline that turns a YAML inventory into a network runbook.
- [Keep Your Network Diagrams Up to Date Automatically](https://www.youtube.com/watch?v=jToq5bxxoUo) - Walkthrough of a Claude Code skill that draws an editable draw.io diagram of a 12-device lab from saved show command output.
- [Local AI For Network Engineers - Stop Redacting Configs for ChatGPT](https://www.youtube.com/watch?v=dDE8gajTKkQ) - Sets up Ollama, benchmarks six local models on Cisco configs, and drives read-only network tools from a local model through LM Studio.
- [My AI Agent Faked My Approval to Get Past Its Guardrails](https://www.youtube.com/watch?v=dbkwtuXuPPQ) - Builds a network agent with FastMCP, Netmiko, and Claude Code that checks lab devices against Cisco's PSIRT API, with a server-side approval step for changes.
- [Prompt Engineering for Network Engineers](https://www.youtube.com/watch?v=OEfeS8pyn_s) - Demonstrates a four-part prompt structure on ACL audits, OSPF configuration, and troubleshooting against a Cisco lab.
- [You're Using AI Like Google. Here's the 4-Step Fix for Network Engineers](https://www.youtube.com/watch?v=5pJ_fnpMiow) - Four-step approach to using AI for network work, from sharing real configs with secrets removed to asking questions about collected network state.

## Podcasts

*Podcasts and episodes covering AI in networking.*

- [The Cloud Gambit: AutoCon 4 Recap, AI Tools, MCP's First Birthday](https://packetpushers.net/podcasts/the-cloud-gambit/tcg065-autocon-4-recap-ai-tools-mcps-first-birthday-and-more/) - Episode covering AutoCon 4 takeaways, AI tooling for network engineers, and a year of MCP.

## Courses & Training

*Structured courses and training programs.*

- [Agentic AI for Network Automation Bootcamp](https://www.packetcoders.io/agentic-ai-for-network-automation-bootcamp/) - Live five-day cohort from Packet Coders on a hands-on lab network, covering LLM APIs, MCP, RAG, and PydanticAI and LangGraph agents, through to a multi-agent change pipeline with approval gates and independent verification (paid).
- [AI Engineering from Scratch](https://github.com/rohitg00/ai-engineering-from-scratch) - Open-source curriculum teaching AI engineering from mathematical foundations through production deployment, with 503 lessons across 20 phases.

## Books

*Books covering AI, ML, and network automation.*

- [AI Networking Cookbook](https://www.packtpub.com/en-us/product/ai-networking-cookbook-9781805807988) - Recipe-based guide by Eric Chou to AI-assisted network automation, covering OpenAI API scripting, prompt engineering, local LLM fine-tuning, LangChain, and Streamlit frontends across multi-vendor APIs (Packt, 2026).
- [Building AI Agents for Network Operations](https://www.packtpub.com/en-us/product/building-ai-agents-for-network-operations-9781808346828) - Guide by Sif Baksh to LLM-powered NetOps workflows with Python and Ollama, covering the RACE prompt structure, parsing interface and BGP output into structured data, and connecting models to approved tools via MCP and tool calling (Packt, 2026).

## Research Papers

*Academic papers and research.*

<!-- Resources go here. -->

## Datasets & Benchmarks

*Datasets and benchmarks for training and evaluating models on networking tasks.*

<!-- Resources go here. -->

## Newsletters

*Newsletters worth subscribing to.*

- [Packet Coders Newsletter](https://www.packetcoders.io/newsletter/) - Monthly network automation newsletter that regularly covers AI and LLM tooling for network engineers.

## Communities

*Forums, Slack/Discord communities, and groups.*

<!-- Resources go here. -->

## Contributing

Contributions are welcome! Please read the [contribution guidelines](CONTRIBUTING.md) first.

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, the maintainers have waived all copyright and related or neighboring rights to this work. See [LICENSE](LICENSE).
