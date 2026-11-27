[← All JurisAtlas Jurisdictions](https://github.com/jurisatlas) · [Unified Multi-Country Installer](https://github.com/jurisatlas/cli) · [English README](../README.md)

**Languages:** [English](../README.md) | **Eesti**

# Ametlik õigusotsing teie tehisintellekti assistendile — Estonia (`ee-legal-mcp`)

See tasuta, ainult lugemisrežiimis Model Context Protocol (MCP) server ühendab teie AI-rakenduse (Claude Desktop & Claude Code CLI, Cursor, VS Code (GitHub Copilot / Cline / Roo Code), Windsurf, Google Antigravity & Gemini CLI, LM Studio, OpenAI Codex CLI, and Continue.dev) otse Riigi Teatajaga (`riigiteataja.ee`) ja Eesti kohtute lahenditega (**Estonia**).

**Tasuta & Avatud lähtekood (MIT) · Ainult lugemisrežiim ametlikes portaalides · API-võtmeteta · Ei puuduta isiklikke faile · Eemaldamine 1 klõpsuga**

---

## Lihtne paigaldamine (Ilma kodeerimise ja ZIP-ita)

> [!TIP]
> **Ühe faili paigaldaja (ZIP-i pole vaja):** Laadige alla ainult allolev fail ja topeltklõpsake seda — see laadib taustal automaatselt kõik vajalikud failid GitHubist ja avab graafilise paigaldaja. Täielik ZIP (`<> Code` → `Download ZIP`) on valikuliselt samuti saadaval.
> - **Windows:** [`Click_Here_To_Install_Windows.bat`](https://github.com/jurisatlas/ee-legal-mcp/raw/main/Click_Here_To_Install_Windows.bat)
> - **macOS:** [`Click_Here_To_Install_Mac.command`](https://github.com/jurisatlas/ee-legal-mcp/raw/main/Click_Here_To_Install_Mac.command)
> - Vajate mitut riiki? Kasutage **[Ühtset mitmeriigilist paigaldajat (jurisatlas/cli)](https://github.com/jurisatlas/cli)** või **[jurisatlas-mcp](https://github.com/jurisatlas/jurisatlas-mcp)**.

1. **Laadi alla 1 fail:** Klõpsake ülal Windowsi (`.bat`) või macOS-i (`.command`) lingil (või valikuliselt täielikul ZIP-il).
2. **Käivita topeltklõpsuga:** Käivitaja laadib vajalikud failid taustal automaatselt GitHubist alla ja avab paigaldusakna.
3. **Ühenda AI-rakendused:** Vaadake üle automaatselt tuvastatud AI-programmid (Claude Desktop & Claude Code CLI, Cursor, VS Code (GitHub Copilot / Cline / Roo Code), Windsurf, Google Antigravity & Gemini CLI, LM Studio, OpenAI Codex CLI, and Continue.dev), klõpsake **Install to Selected AI Clients** ja taaskäivitage AI-rakendus.

**Märkus ChatGPT Desktop / Web & Claude Web jaoks:** Need rakendused kasutavad kaug-HTTPS MCP URL-i (`--transport streamable-http`, vt allpool).

### Ühendamine MCP-lingi või JSON-i kaudu

- **1-Click Links & Claude `.mcpb`:** [jurisatlas.github.io](https://jurisatlas.github.io) (Cursor `cursor://`, VS Code `vscode:mcp/`, Claude Desktop `.mcpb`).
- **Local MCP JSON (`uvx`):** `ee-legal-mcp` via `https://github.com/jurisatlas/ee-legal-mcp/archive/refs/heads/main.zip` (see Developer Reference below; no Git required).
- **Remote HTTPS MCP (`https://.../mcp`):** `ee-legal-mcp --transport streamable-http --host 0.0.0.0 --port 8000` or 1-click deploy on FastMCP Cloud / Render via [`jurisatlas-mcp`](https://github.com/jurisatlas/jurisatlas-mcp).

<details>
<summary><b>Näete Windows SmartScreeni või macOS Gatekeeperi hoiatust? (Normaalne & Turvaline)</b></summary>

- **Windows (SmartScreen):** Klõpsake **Rohkem teavet (More info)** → **Käivita ikkagi (Run anyway)**.
- **macOS (Gatekeeper / Sequoia):** Avage **System Settings → Privacy & Security** ja klõpsake **Open Anyway**.

</details>

**Turvalisus & Eemaldamine 1 klõpsuga:** Töötab ainult lugemisrežiimis avalikes ametlikes portaalides ega puuduta isiklikke faile. Eemaldamiseks avage paigaldaja uuesti ja klõpsake **Uninstall / Remove**.

---

## Proovige kohe: 3 näidispäringut

1. > Kontrolli viidet `ECLI:EE:RK:2024:1.23.4567 or RT I, 01.01.2024, 1` Estonia ametlikes registrites ja võta kokku põhireegel.
2. > Otsi kehtivaid õigusakte ja kohtupraktikat riigis Estonia konkreetse õigusküsimuse kohta koos ametlike linkidega.
3. > Kaardista Estonia kolmeastmeline kohtusüsteem ja leia värskeid ringkonnakohtu lahendeid.

---

## Kohtuastmed ja ametlikud allikad

| Kohtuaste | Hõlmatud kohtud |
|:---|:---|
| **I aste (4 Maakohut ja 2 Halduskohut)** | 4 Maakohtud (Harju, Tartu, Viru, Pärnu County Courts) & 2 Halduskohtud (Tallinn & Tartu Administrative Courts) |
| **II aste (Tallinna ja Tartu Ringkonnakohus)** | 2 Ringkonnakohtud (Tallinna Ringkonnakohus & Tartu Ringkonnakohus — Circuit Courts of Appeal) |
| **III aste (Riigikohus)** | Riigikohus (Supreme Court of Estonia — Civil, Criminal, Administrative & Constitutional Review Chambers) |

- **Riigi Teataja Open API (riigiteataja.ee):** [https://www.riigiteataja.ee](https://www.riigiteataja.ee) (`riigiteataja.ee`, `riigikogu.ee`)
- **Riigi Teataja Kohtulahendid (riigiteataja.ee — All County, Administrative, Circuit & Supreme Court Judgments):** [https://www.riigiteataja.ee/kohtulahendid/](https://www.riigiteataja.ee/kohtulahendid/) (`riigikohus.ee`, `riigiteataja.ee`, `kohus.ee`)

---

<details>
<summary><b>Tehniline juhend arendajatele (6 MCP tööriista, 3 viipa, uvx, käsitsi JSON & Streamable HTTP)</b></summary>

### Standardized MCP Tools (6 Tools)

| Tool | Description |
|:---|:---|
| `search_legislation` | Searches enacted statutes, codes, regulations, and official gazettes in Estonia. Returns `source_tier` (`official_registry_api` vs `web_search_fallback`) and structured `warnings`. |
| `search_case_law` | Searches national jurisprudence and judicial archives for Estonia, tagging official API vs web fallback hits. |
| `search_tiered_court_decisions` | Filters case law by judicial instance (`first_instance`, `appellate_regional` — Circuit Courts of Appeal (Ringkonnakohtud), `supreme_constitutional`) or a sub-portal key. |
| `list_court_hierarchy` | Returns the complete 3-tier court structure and official sub-portal keys for Estonia. |
| `get_legal_document_markdown` | Fetches full statutory or judgment text (HTML or `.pdf`) and converts it to clean paginated Markdown. |
| `verify_citation` | Verifies legal citations against live sources, returning `VERIFIED_OFFICIAL_RECORD` only for official registry API hits, `UNCONFIRMED_WEB_MATCH` for web fallback hits, or `NOT_FOUND`. |

### Built-in MCP Prompts (3 Native Prompts)

- `verify_citations_in_draft` — Extract and audit every Estonia citation in a legal brief, memo, or contract.
- `research_statute_and_precedent` — Research controlling statutes and multi-tier case law for a legal issue.
- `map_court_hierarchy` — Map the 3-tier court escalation path and locate appellate decisions.

### Run Directly with `uvx` (No Git Required)

```bash
uvx --from https://github.com/jurisatlas/ee-legal-mcp/archive/refs/heads/main.zip ee-legal-mcp
```

### Remote HTTPS / Streamable HTTP Mode (ChatGPT Desktop / Web & Claude Web)

```bash
uvx --from https://github.com/jurisatlas/ee-legal-mcp/archive/refs/heads/main.zip ee-legal-mcp --transport streamable-http --host 127.0.0.1 --port 8000
```

### Manual JSON Configuration

**Claude Desktop / Cursor / Windsurf / Antigravity / LM Studio (`mcpServers`):**

```json
{
  "mcpServers": {
    "ee-legal-mcp": {
      "command": "uvx",
      "args": [
        "--from",
        "https://github.com/jurisatlas/ee-legal-mcp/archive/refs/heads/main.zip",
        "ee-legal-mcp"
      ],
      "env": {
        "PYTHONIOENCODING": "utf-8"
      }
    }
  }
}
```

**VS Code (`Code/User/mcp.json` — uses `"servers"` + `"type": "stdio"`):**

```json
{
  "servers": {
    "ee-legal-mcp": {
      "type": "stdio",
      "command": "uvx",
      "args": [
        "--from",
        "https://github.com/jurisatlas/ee-legal-mcp/archive/refs/heads/main.zip",
        "ee-legal-mcp"
      ],
      "env": {
        "PYTHONIOENCODING": "utf-8"
      }
    }
  }
}
```

</details>

---

> **Ei ole õigusabi:** JurisAtlas on uurimistöö abivahend. Kontrollige õigusakte alati Riigi Teatajast. Ainult `VERIFIED_OFFICIAL_RECORD` pärineb ametlikust API-st. ([MIT License](../LICENSE))
