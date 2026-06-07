# flux7

Governance infrastructure for AI agents.

```bash
pip install flux7           # mesh + memory
pip install flux7[all]      # + audit + Claude API support
```

## Packages

| Package | Description |
|---|---|
| [flux7-mesh](https://github.com/KTCrisis/flux7-mesh) | Policy engine and governance sidecar for AI agent tool calls |
| [flux7-memory](https://github.com/KTCrisis/flux7-memory) | Governed memory substrate for multi-agent systems |
| [flux7-audit](https://github.com/KTCrisis/audit7) | RAG-powered code audit agent |

## Quick start

```python
from mesh7 import AgentMesh, GovernedToolkit
from mem7 import Mem7

mesh = AgentMesh("http://localhost:9090", agent="my-agent")
mem = Mem7("http://localhost:9070")
```

Apache 2.0 licensed. [docs.flux7.art](https://docs.flux7.art)
