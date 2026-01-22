# CAAL Wiki

Welcome to the CAAL documentation wiki. CAAL is a local voice assistant built on [LiveKit Agents](https://docs.livekit.io/agents/) with n8n workflow integrations and Home Assistant control.

## Quick Links

### Getting Started
- [Installation](https://github.com/CoreWorxLab/caal#quick-start) - Get CAAL running in minutes
- [First-Start Wizard](https://github.com/CoreWorxLab/caal#configuration) - Configure LLM, TTS, and integrations

### Architecture & Concepts
- **[How Tool Calling Works](How-Tool-Calling-Works)** - Complete guide to CAAL's tool discovery and execution system
- [Voice Pipeline](https://github.com/CoreWorxLab/caal#architecture) - STT → LLM → TTS flow

### Creating Tools
- **[Building n8n Workflows](https://github.com/CoreWorxLab/caal/blob/main/docs/N8N-WORKFLOWS.md)** - Create voice-callable tools
- [Tool Registry](https://github.com/CoreWorxLab/caal-tools) - Browse and submit community tools
- [Contributing Guide](https://github.com/CoreWorxLab/caal-tools/blob/main/CONTRIBUTING.md) - Submit your tools

### Integrations
- [Home Assistant](https://github.com/CoreWorxLab/caal/blob/main/docs/HOME-ASSISTANT.md) - Smart home voice control
- [n8n Setup](https://github.com/CoreWorxLab/caal/blob/main/docs/N8N-WORKFLOWS.md#n8n-setup) - Enable MCP and configure workflows

### Advanced Topics
- [Apple Silicon](https://github.com/CoreWorxLab/caal/blob/main/docs/APPLE-SILICON.md) - Run on M1/M2/M3/M4 Macs
- [Distributed Deployment](https://github.com/CoreWorxLab/caal/blob/main/docs/DISTRIBUTED-DEPLOYMENT.md) - Split GPU backend and frontend

## Key Concepts

### Infrastructure Layer
CAAL is not just a voice assistant - it's an **infrastructure layer**. The voice assistant is the first application.

```
Infrastructure Layer (CAAL)
├── Voice Pipeline - LiveKit, STT, TTS
├── Routing - Groq/Ollama, tool calling
├── Memory - Memento, temporal awareness
└── Integrations - MCP protocol

Application Layer (n8n workflows)
├── Smart home control
├── Personal productivity
├── Media management
└── Whatever you build
```

### Tool Acquisition Hierarchy
1. **Check existing tools** - "I can already do that"
2. **Check registry** - "Found one, want me to install it?"
3. **Adapt from registry** - "Found something close, let me tweak it"
4. **Build from scratch** - "Nothing exists, I'll create one"

### Community Tool Registry
Browse, install, and share CAAL-optimized workflows at [github.com/CoreWorxLab/caal-tools](https://github.com/CoreWorxLab/caal-tools).

## Support

- **GitHub Issues** - [Report bugs or request features](https://github.com/CoreWorxLab/caal/issues)
- **Discussions** - [Ask questions, share setups](https://github.com/CoreWorxLab/caal/discussions)
- **Discord** - [Join the community](https://discord.gg/caal) *(coming soon)*

## Video Guides

- [P010: CAAL Public Launch](https://youtube.com/watch?v=Fcn-qq8OiTA) - Introduction and demo
- [P012: Android App](https://youtube.com/watch?v=6uEM8yOzZrU) - Mobile client setup
- [P013: The Ultimate Homelab Voice Assistant](https://youtube.com/watch?v=TBD) - No-GPU setup with Groq

## Project Links

- **Main Repository** - [github.com/CoreWorxLab/caal](https://github.com/CoreWorxLab/caal)
- **Tool Registry** - [github.com/CoreWorxLab/caal-tools](https://github.com/CoreWorxLab/caal-tools)
- **Registry Website** - [registry.caal.io](https://registry.caal.io)
