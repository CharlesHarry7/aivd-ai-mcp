# AIVD.ai Remote MCP Server (`aivd-ai-video`)

Stateless, anonymous, read-only **Model Context Protocol (MCP)** server over Streamable HTTP (JSON-RPC 2.0) for **[AIVD.ai](https://aivd.ai/)** — a multi-model AI video studio supporting **Seedance 2.5 / 2.6, Kling, Veo 3.1, and Sora** on one transparent pay-as-you-go credit balance.

- **Live Remote MCP Endpoint**: `https://aivd.ai/api/mcp` (no API key or signup required)
- **MCP Discovery Card**: `https://aivd.ai/.well-known/mcp.json`
- **Live Pricing & Model Table**: https://aivd.ai/pricing & https://aivd.ai/pricing.md
- **Main Product Repository**: https://github.com/uNreal404-Mac/aivd

## Quick Connect (Streamable HTTP)

```json
{
  "mcpServers": {
    "aivd-ai-video": {
      "url": "https://aivd.ai/api/mcp"
    }
  }
}
```

## Available Read-Only MCP Tools

- Live AI video model catalog (`Seedance`, `Kling`, `Veo`, `Sora`) with supported durations, resolutions, aspect ratios, and native audio flags
- Exact credit & USD cost estimation by model, clip duration, and resolution
- Current transparent pay-as-you-go pack pricing (packs starting at $4.90, automatic credit refund on failed runs)
- Video use-case recommendations matched to live models

## Free No-Signup Browser Creator Utilities

- [AI Video Cost Calculator](https://aivd.ai/video-cost-calculator)
- [Video Frame Extractor](https://aivd.ai/video-frame-extractor)
- [Video-to-Prompt](https://aivd.ai/video-to-prompt)
- [Image-to-Prompt](https://aivd.ai/image-to-prompt)
