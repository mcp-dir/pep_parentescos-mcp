# PEP Estendida (Parentescos)

### PEP Estendida (Parentescos) for Claude, ChatGPT and AI agents

Checks whether a person is Politically Exposed (PEP) or is related to a PEP, from the CPF. Platform-hosted, no credentials, pay per query with prepaid credit.

- 📊 **1 tool**
- 🔒 **Read-only**
- 💬 **Works with any MCP client**: Claude Desktop, Cursor, VS Code, Cline, Continue
- 🔑 **Magic-link login (no password)**

[Portuguese version](README.md) · [Full docs (PT-BR)](docs/)

---

## One-click install

### Claude (Web and Desktop)

[➕ Open in Claude and connect](https://claude.ai/new?modal=add-custom-connector#settings/customize-connectors)

Manual: [claude.ai/customize/connectors](https://claude.ai/customize/connectors?surface=cowork) → **+** → **Add custom connector** → name `PEP Estendida (Parentescos)`, URL `https://api.mcp.ai/p_pep_parentescos`.

### Cursor

[➕ Install in Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=pep_parentescos&config=eyJ1cmwiOiJodHRwczovL2FwaS5tY3AuYWkvcF9wZXBfcGFyZW50ZXNjb3MifQ==)

### VS Code (Copilot Chat)

[➕ Install in VS Code](vscode:mcp/install?name=pep_parentescos&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.mcp.ai%2Fp_pep_parentescos%22%7D)

### Any other MCP-over-HTTP client

```
https://api.mcp.ai/p_pep_parentescos
```

---

## 1 tool

| Tool | Description |
|---|---|
| `pep_parentescos_consultar` | Verifica se uma pessoa é Politicamente Exposta (PEP) ou tem parentesco com um PEP, a partir do CPF. |

---

## Pricing

See [docs/precos.md](docs/precos.md) (PT-BR).

---

## License

MIT — see [LICENSE](LICENSE). The MCP server at `api.mcp.ai/p_pep_parentescos` is proprietary (hosted); this repo (manifests, docs, skills) is MIT.
