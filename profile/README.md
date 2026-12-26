<div align="center">

<img src="https://astrodial.app/astrodial-icon-500.png" alt="AstroDial Emblem" width="96" height="96" />

# AstroDial

**Deterministic Ephemeris, Astrocartography & Cross-Cultural Astrology Engine for AI Agents and Developers**

*Western (9 house systems · Chiron · Lilith) · 100% English BaZi & Zi Wei · Annual Report · Returns & Progressions · GeoJSON Astrocartography · Zero PII · 18 languages*

[![Interactive Playground](https://img.shields.io/badge/Live_Playground-astrodial.app-c6a86c?style=for-the-badge)](https://astrodial.app?utm_source=github&utm_medium=org_profile&utm_campaign=v21_launch)
[![Free API Key](https://img.shields.io/badge/Free_API_Key-1%2C000_calls%2Fmonth-2f855a?style=for-the-badge)](https://astrodial.app/free-key?utm_source=github&utm_medium=org_profile&utm_campaign=v21_launch)
[![Official MCP Registry](https://img.shields.io/badge/MCP_Registry-v2.1.0_Active-2f855a?style=for-the-badge)](https://registry.modelcontextprotocol.io/v0.1/servers?search=astrodial)
[![Glama MCP](https://img.shields.io/badge/Glama_MCP-9_Tools-3182ce?style=for-the-badge)](https://glama.ai/mcp/connectors/io.github.astrodial/astrodial-mcp)
[![Apify Remote MCP](https://img.shields.io/badge/Apify_MCP-Pay--Per--Event-00a86b?style=for-the-badge)](https://apify.com/astrodial/astrodial-mcp)
[![RapidAPI REST](https://img.shields.io/badge/RapidAPI-Basic_$0_Free_Tier-0055da?style=for-the-badge)](https://rapidapi.com/TeamAstroDial/api/astrodial)

</div>

---

## Why AstroDial?

Large Language Models hallucinate planetary degrees, historical Daylight Saving Time (DST) offsets, house cusps, retrograde triple-passes, and East Asian Four Pillars / Zi Wei Dou Shu palaces.

**AstroDial** replaces LLM guesswork with a deterministic, stateless, sub-arcminute computation engine — exposed as both a **Remote MCP Server (9 tools)** and a **Global Edge REST API**, with token-optimized JSON and `interpretation_keys` designed specifically for AI Agents and consumer apps.

- **1900–2100 Historical Time Calibration**: Accurate IANA DST rules, political timezone overrides, astronomical Equation of Time (True Solar Time), and Late Zi (`23:00–24:00`) day-boundary handling via [`@astrodial/solar-time`](https://github.com/astrodial/solar-time).
- **True Cross-Cultural Hybrid Engine**: Western natal/synastry/transits/ACG alongside **100% English** BaZi Four Pillars & Zi Wei Dou Shu 12 Palaces (**0% CJK character leakage** when `lang: "en"`).
- **Strict Zero PII Architecture**: 100% stateless in-memory computation. Birth dates, times, genders, and locations are **never persisted or logged**. See [PRIVACY.md](https://github.com/astrodial/astrodial-templates/blob/main/PRIVACY.md).
- **18-language website & Playground**: [astrodial.app](https://astrodial.app?utm_source=github&utm_medium=org_profile&utm_campaign=v21_launch)

---

## Start free

- **Free API key — 1,000 calls/month, no credit card** (flagship endpoints trial-capped at 10 calls/month each): [astrodial.app/free-key](https://astrodial.app/free-key?utm_source=github&utm_medium=org_profile&utm_campaign=v21_launch)
- **MIT Starter** — forkable SVG natal chart wheel + MapLibre astrocartography viewer, bring your own free key: [`astrodial/astrodial-starter`](https://github.com/astrodial/astrodial-starter)
- **Live Playground (18 languages)**: [astrodial.app](https://astrodial.app?utm_source=github&utm_medium=org_profile&utm_campaign=v21_launch)
- **Free Public 90-Day Cosmic Calendar (RFC 5545 `.ics`)**:
  ```text
  https://api.astrodial.app/public/cosmic-calendar.ics?tz=UTC&lang=en
  ```
- **LLM & AI Agent Index**: [`llms.txt`](https://astrodial.app/llms.txt) · [`llms-full.txt`](https://astrodial.app/llms-full.txt)

---

## Production API & MCP Capabilities (`v2.1.0`)

All **9 MCP tools** are read-only and idempotent, listed in the [Official MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers?search=astrodial) and on [Glama](https://glama.ai/mcp/connectors/io.github.astrodial/astrodial-mcp).

| Capability | REST Endpoint |
| :--- | :--- |
| **Daily Moon, VoC & Live Sky** | `POST /v1/moon/daily` |
| **Hybrid Natal Chart (Western + BaZi + Zi Wei, 9 house systems)** | `POST /v1/natal/hybrid` |
| **Daily Transit Forecast** | `POST /v1/transits` |
| **90-Day Cosmic Calendar & ICS Export** | `POST /v1/calendar` |
| **Synastry, Composite, 0–100 Score & BaZi Match** | `POST /v1/synastry` |
| **Astrocartography GeoJSON, City Rank & Relocation** | `POST /v1/astrocartography` |
| **12-Month Transit Timeline (3× Retrograde Passes)** | `POST /v1/transits/timeline` |
| **Annual Report** | see OpenAPI |
| **Chart Timing — Solar/Lunar Returns & Progressions** | see OpenAPI |

Full spec: [api.astrodial.app/openapi.json](https://api.astrodial.app/openapi.json)

**Pricing**: Free key 1,000 calls/month · RapidAPI Basic $0/100 · Pro $6/10,000 · Ultra $19/100,000 · Mega $49/500,000 · Apify pay-per-event. Details on [astrodial.app](https://astrodial.app?utm_source=github&utm_medium=org_profile&utm_campaign=v21_launch).

---

## Open-Core Repositories

AstroDial follows a transparent Open-Core model: time calibration utilities, automation workflows, and visualization shells are **MIT open-source**, while the core calculation engine is hosted as a managed pay-per-use service.

| Repository | License | Description |
| :--- | :---: | :--- |
| [**`astrodial/astrodial-starter`**](https://github.com/astrodial/astrodial-starter) | MIT | Forkable front-end starter: SVG natal chart wheel + MapLibre astrocartography viewer powered by the AstroDial API. Bring your own free API key. |
| [**`astrodial/solar-time`**](https://github.com/astrodial/solar-time) | MIT | Zero-dependency TypeScript/JS library ([`@astrodial/solar-time`](https://www.npmjs.com/package/@astrodial/solar-time) on npm) for 1900–2100 historical IANA DST, political timezone overrides, Equation of Time True Solar Time, and Late Zi hour rules. |
| [**`astrodial/astrodial-templates`**](https://github.com/astrodial/astrodial-templates) | MIT | Ready-to-import **n8n** AI agent workflows (Weekly Digest, VoC Calendar Sync, Daily Moon Agent), **MapLibre** ACG GeoJSON viewer shell, **Dify** OpenAPI schema, and **Claude Desktop / Cursor** MCP configs. |

---

## Quick Connect (Remote MCP)

Connect AstroDial directly to Claude Desktop, Cursor, Windsurf, or any MCP-compatible client using your [Apify API token](https://apify.com/astrodial/astrodial-mcp):

```json
{
  "mcpServers": {
    "astrodial": {
      "url": "https://astrodial--astrodial-mcp.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_API_TOKEN"
      }
    }
  }
}
```

Or explore the REST API with a [free key](https://astrodial.app/free-key?utm_source=github&utm_medium=org_profile&utm_campaign=v21_launch), or on [RapidAPI Hub](https://rapidapi.com/TeamAstroDial/api/astrodial).

---

## Ecosystem & Contact

- **Official Website & Playground**: [https://astrodial.app](https://astrodial.app)
- **Free API Key**: [https://astrodial.app/free-key](https://astrodial.app/free-key)
- **Apify Store (Remote MCP)**: [https://apify.com/astrodial/astrodial-mcp](https://apify.com/astrodial/astrodial-mcp)
- **RapidAPI Hub (REST API)**: [https://rapidapi.com/TeamAstroDial/api/astrodial](https://rapidapi.com/TeamAstroDial/api/astrodial)
- **Glama MCP Connector**: [https://glama.ai/mcp/connectors/io.github.astrodial/astrodial-mcp](https://glama.ai/mcp/connectors/io.github.astrodial/astrodial-mcp)
- **n8n Creator Profile**: [https://n8n.io/creators/astrodial](https://n8n.io/creators/astrodial)
- **npm Package**: [https://www.npmjs.com/package/@astrodial/solar-time](https://www.npmjs.com/package/@astrodial/solar-time)
- **Enterprise / Self-Hosted Commercial Licensing & Support**: [astrodial.hq@gmail.com](mailto:astrodial.hq@gmail.com)
