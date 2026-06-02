# ReconMesh

> **MCP server that bridges NetHunterAI and ChainFire into a single agentic recon-to-exploit pipeline.**  
> NetHunterAI discovers and prioritizes the attack surface. ChainFire scans and exploits it. ReconMesh orchestrates both.

---

## Why ReconMesh Exists

ChainFire needs a target URL and a wordlist. NetHunterAI produces a ranked, graph-aware map of every path worth probing. Without ReconMesh, connecting them is manual: export paths, paste into ChainFire, configure templates, run scan. With ReconMesh, a Claude agent does all of that in a single conversation turn.

ReconMesh also closes the feedback loop in the other direction: when ChainFire's Semgrep phase identifies a tech stack or vulnerability class in source code, that signal is written back into the NetHunterAI graph as node features — improving the RL agent's prioritization for the remainder of the scan.

---

## Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│  Claude agent (claude-opus-4-6 or claude-sonnet-4-6)           │
│  Orchestrates tools via natural language                        │
└────────────────────────┬────────────────────────────────────────┘
                         │ MCP tool calls
          ┌──────────────▼──────────────┐
          │        ReconMesh MCP        │
          │  (Python, stdio transport)  │
          └───────┬──────────┬──────────┘
                  │          │
    ┌─────────────▼──┐  ┌────▼──────────────┐
    │  NetHunterAI   │  │    ChainFire       │
    │  Python API    │  │  REST API          │
    │  (in-process)  │  │  http://localhost  │
    └────────────────┘  └───────────────────┘
```

ReconMesh exposes **9 MCP tools** across three groups:

| Group | Responsibility |
|---|---|
| Discovery | Drive NetHunterAI scans, retrieve graph data and ranked paths |
| Pipeline | Translate NetHunterAI output into ChainFire scan inputs, trigger scans |
| Feedback | Write ChainFire Semgrep findings back into the NetHunterAI graph |

---

## Project Structure

```
reconmesh/
├── reconmesh/                        # Main package
│   ├── __init__.py
│   ├── server.py                     # MCP server entry point (stdio transport)
│   ├── tools/
│   │   ├── __init__.py
│   │   ├── discovery.py              # NetHunterAI tool handlers
│   │   ├── pipeline.py               # ChainFire tool handlers
│   │   └── feedback.py               # Graph enrichment from ChainFire findings
│   ├── adapters/
│   │   ├── __init__.py
│   │   ├── nethunterai.py            # Python API wrapper around nethunterai package
│   │   └── chainfire.py             # HTTP client for ChainFire REST API
│   ├── translation/
│   │   ├── __init__.py
│   │   ├── wordlist.py              # NetHunterAI graph → ChainFire wordlist format
│   │   └── features.py              # Semgrep findings → NetHunterAI node features
│   └── config.py                    # ChainFire URL, auth, NetHunterAI settings
├── tests/
│   ├── test_discovery_tools.py
│   ├── test_pipeline_tools.py
│   └── test_translation.py
├── configs/
│   └── reconmesh.yaml
├── pyproject.toml
└── README.md
```

---

## MCP Tools

### Discovery group (NetHunterAI)

#### `nethunterai_scan`
Start a new NetHunterAI scan against a target. Returns a `scan_id` immediately; the scan runs asynchronously.

```json
{
  "target_url": "https://target.example.com",
  "budget": 500,
  "online_learning": true,
  "online_interval": 32,
  "concurrency": 10
}
→ { "scan_id": "nh-abc123", "status": "running" }
```

#### `nethunterai_status`
Poll the status and live statistics of a running scan.

```json
{ "scan_id": "nh-abc123" }
→ {
    "status": "running",
    "requests_made": 147,
    "budget": 500,
    "nodes_discovered": 63,
    "online_updates": 4
  }
```

#### `nethunterai_get_paths`
Retrieve the prioritized path list from a completed (or in-progress) scan. Supports filtering by minimum agent confidence, HTTP status, and whether the node was flagged as interesting by the reward function.

```json
{
  "scan_id": "nh-abc123",
  "min_confidence": 0.6,
  "interesting_only": true,
  "status_filter": [200, 401, 403, 500]
}
→ {
    "paths": [
      { "path": "/api/v1/admin", "status": 403, "confidence": 0.91, "depth": 2 },
      { "path": "/api/v1/users", "status": 200, "confidence": 0.84, "depth": 2 },
      ...
    ]
  }
```

#### `nethunterai_get_graph`
Return the full graph as nodes and edges with feature vectors. Used by the feedback tool and for visualization.

```json
{ "scan_id": "nh-abc123" }
→ {
    "nodes": [ { "id": "...", "url": "...", "features": { ... } }, ... ],
    "edges": [ { "src": "...", "dst": "...", "type": "anchor" }, ... ]
  }
```

---

### Pipeline group (ChainFire)

#### `chainfire_create_wordlist`
Translate a NetHunterAI path list into a ChainFire wordlist and save it. Paths are sorted by agent confidence descending so ChainFire's Nuclei phase hits the highest-value endpoints first.

```json
{
  "scan_id": "nh-abc123",
  "label": "nethunterai-2024-11-15",
  "min_confidence": 0.5
}
→ { "wordlist_id": 7, "path_count": 38 }
```

#### `chainfire_start_scan`
Start a ChainFire scan using a NetHunterAI-derived wordlist. Accepts all standard ChainFire scan parameters.

```json
{
  "target_url": "https://target.example.com",
  "wordlist_id": 7,
  "source_code_path": "/workspace/source/myapp",
  "scan_mode": "chained",
  "min_severity": "medium"
}
→ { "chainfire_scan_id": 42, "status": "running" }
```

#### `chainfire_get_results`
Retrieve Semgrep and Nuclei findings from a completed ChainFire scan.

```json
{ "chainfire_scan_id": 42 }
→ {
    "status": "complete",
    "semgrep_findings": [ { "rule_id": "...", "path": "...", "severity": "ERROR", ... }, ... ],
    "nuclei_findings":  [ { "template": "...", "url": "...", "severity": "critical", ... }, ... ]
  }
```

#### `chainfire_generate_exploit`
Trigger ChainFire's agentic exploit generation for a specific Nuclei finding.

```json
{
  "chainfire_scan_id": 42,
  "nuclei_finding_id": "cf-finding-17"
}
→ { "exploit_id": "cf-exploit-9", "status": "generating" }
```

---

### Feedback group

#### `enrich_graph_from_semgrep`
Write ChainFire Semgrep findings back into the NetHunterAI graph as additional node features. This improves the RL agent's prioritization for the remainder of an in-progress scan, and is stored for future online learning updates.

Concretely: if Semgrep finds `pickle.loads` in the source mapped to the `/api/deserialize` path, the corresponding graph node gets `vuln_class: deserialization, severity: critical` appended to its feature vector. The online adapter picks this up on its next update cycle.

```json
{
  "nethunterai_scan_id": "nh-abc123",
  "chainfire_scan_id": 42
}
→ {
    "nodes_enriched": 5,
    "features_added": ["vuln_class", "cwe", "severity"],
    "online_update_triggered": true
  }
```

---

## End-to-End Example

The following is a complete agentic workflow a Claude agent can execute using ReconMesh tools:

```
1. nethunterai_scan(target_url, budget=300, online_learning=true)
   → scan_id: "nh-abc123"

2. [poll] nethunterai_status(scan_id) until status == "complete"

3. chainfire_create_wordlist(scan_id, min_confidence=0.5)
   → wordlist_id: 7  (38 high-confidence paths, sorted by agent priority)

4. chainfire_start_scan(target_url, wordlist_id=7, source_code_path=..., scan_mode="chained")
   → chainfire_scan_id: 42

5. enrich_graph_from_semgrep(nethunterai_scan_id, chainfire_scan_id)
   → 5 nodes enriched; online adapter updates policy head in background

6. [poll] chainfire_get_results(42) until status == "complete"

7. for each critical nuclei_finding:
       chainfire_generate_exploit(42, finding_id)
```

In practice, a user triggers this with a single message:

> *"Run a full recon and exploit chain against https://target.example.com with source at /workspace/source/myapp"*

---

## Configuration (`configs/reconmesh.yaml`)

```yaml
chainfire:
  base_url: http://localhost:1337
  session_cookie: ""            # set after login, or use username/password below
  username: admin
  password: ""                  # set via CHAINFIRE_PASSWORD env var

nethunterai:
  default_budget: 500
  default_concurrency: 10
  default_online: true

pipeline:
  min_confidence: 0.5           # paths below this threshold excluded from wordlist
  interesting_only: false       # if true, only reward-flagged nodes are passed over
  max_wordlist_size: 200        # cap to avoid overwhelming ChainFire's Nuclei phase
```

---

## Quickstart

```bash
# Install
pip install reconmesh

# Configure
cp configs/reconmesh.yaml ~/.reconmesh.yaml
# edit: set chainfire.base_url and credentials

# Run the MCP server (stdio transport for Claude Desktop / claude CLI)
reconmesh serve

# Or run directly against Claude Code
claude mcp add reconmesh -- reconmesh serve
```

### Claude Desktop (`claude_desktop_config.json`)

```json
{
  "mcpServers": {
    "reconmesh": {
      "command": "reconmesh",
      "args": ["serve"],
      "env": {
        "CHAINFIRE_PASSWORD": "your-password"
      }
    }
  }
}
```

---

## Dependencies

```toml
[project]
dependencies = [
    "nethunterai>=0.1",          # NetHunterAI core package
    "mcp>=1.0",                  # MCP Python SDK
    "httpx>=0.27",               # ChainFire REST client
    "pyyaml>=6.0",
    "anyio>=4.0",                # async runtime
]
```

---

## Ethical Use

ReconMesh inherits the ethical constraints of both tools it orchestrates. Use only against systems you own or have explicit written authorization to test. The exploit generation phase sends live attack payloads to the target — never run against production systems.

---

## Roadmap

- [ ] Streaming scan status via MCP notifications (avoid polling)
- [ ] Multi-target orchestration (parallel NetHunterAI scans, merged wordlist)
- [ ] Automatic ChainFire Semgrep rule suggestion based on NetHunterAI tech fingerprints
- [ ] Persist enriched graphs across scans for cross-target online learning
- [ ] ReconMesh Dashboard — unified view of in-flight NetHunterAI + ChainFire scans
