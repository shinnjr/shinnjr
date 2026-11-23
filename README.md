# James Shinn — Real-Time Public Data Infrastructure & Agent Verification

Building machine-readable public record indexes, MCP lockfile security gates, and pay-per-call telemetry feeds across Cloudflare Workers and D1:

- **[LiveAgentData](https://liveagentdata.com)** & **[LiveEndpoints](https://liveendpoints.com)** — Unified Model Context Protocol (MCP) gateway and pay-per-call telemetry across 10 vertical public-record domains.
- **[MCPWhitelist](https://mcpwhitelist.com)** & **[AgentWhitelist](https://agentwhitelist.com)** — SHA-512 lockfile verification, `postinstall` script scanning, SLSA provenance checks, and SOC 2 evidence exports for MCP tool servers.
- **[WashFilter](https://washfilter.com)** — Forensic wash-ring and independent cryptographic validation checks across public agent registries.
- **[OffMarketSaaS](https://offmarketsaas.com)** — Verified dormant software registry (101,000+ indexed plugins, packages, and browser extensions) and `/v1/feed/abandonware` dependency telemetry.
- **[TinkerMCP Studio](https://tinkermcp.com)** — Multi-feed event telemetry mixer and 140+ OpenAPI 3.1 / RapidAPI / Apify syndication bundles.

## Open-Source Repositories

| Repository | Purpose | Install / Verify |
| --- | --- | --- |
| [`shinnjr/mcpwhitelist`](https://github.com/shinnjr/mcpwhitelist) | MCP server & CLI to pin `mcp-lock.json` SHA-512 hashes and verify install hooks | `npx --yes github:shinnjr/mcpwhitelist --help` |
| [`shinnjr/liveagentdata-mcp`](https://github.com/shinnjr/liveagentdata-mcp) | Open-source MCP server connector for LiveAgentData & LiveEndpoints | `npx --yes github:shinnjr/liveagentdata-mcp --discover --query edgar` |
| [`shinnjr/public-record-benchmarks`](https://github.com/shinnjr/public-record-benchmarks) | Reproducible DuckDB & HTTP benchmarks across US public-record feeds | `python3 scripts/bench.py` |

## Connect & Verify

- Hub: https://liveagentdata.com
- Security & Lockfiles: https://mcpwhitelist.com
- YouTube: https://www.youtube.com/@jamesshinn
