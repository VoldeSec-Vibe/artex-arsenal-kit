# JEDI Tooling and MCP Integration

All bundled third-party MCP presets have been intentionally removed from this kit. 

## Rationale

JEDI operates on a pure-native Vertex AI Gemini agent harness (`internal/jediengine/{protocol,tooling,transcript,turn,runtime}`). Bundling unvetted or arbitrary external MCP server presets introduces supply-chain exposure, binary dependency drift, and potential OPSEC leaks.

Instead of bundled presets:
- **JEDI Native Tools**: JEDI agents use native, hardened Go tools and pure-Python deferred scripts from `custom-tools/`.
- **External MCP Integration**: When custom MCP servers are required by an engagement, JEDI connects via its secure HTTP/SSE MCP client runtime (`internal/tooling/mcphttp/`) or through explicitly configured operator sidecars.

## Custom Tools

All 29 curated custom tools in [`custom-tools/`](../custom-tools) are self-contained Python scripts that execute within JEDI's sandboxed runtime under strict Layer-0 immutable safety shields and egress proxy routing (`:9998`).
