<div align="center">

<img src="https://astrodial.app/astrodial-icon-500.png" alt="AstroDial Emblem" width="96" height="96" />

# AstroDial

**Deterministic Ephemeris, Astrocartography & Cross-Cultural Astrology Engine for AI Agents and Developers**

*Western (Placidus · Alcabitus · Whole Sign · Chiron · Lilith) · 100% English BaZi & Zi Wei · 12-Month Transit Timelines · GeoJSON Astrocartography · Zero PII*

[![Interactive Playground](https://img.shields.io/badge/Live_Playground-astrodial.app-c6a86c?style=for-the-badge)](https://astrodial.app)
[![Official MCP Registry](https://img.shields.io/badge/MCP_Registry-v2.0.0_Active-2f855a?style=for-the-badge)](https://registry.modelcontextprotocol.io/v0.1/servers?search=astrodial)
[![Glama MCP](https://img.shields.io/badge/Glama_MCP-Grade_A_·_100%25-3182ce?style=for-the-badge)](https://glama.ai/mcp/connectors/io.github.astrodial/astrodial-mcp)
[![Apify Remote MCP](https://img.shields.io/badge/Apify_MCP-Pay--Per--Event-00a86b?style=for-the-badge)](https://apify.com/astrodial/astrodial-mcp)
[![RapidAPI REST](https://img.shields.io/badge/RapidAPI-Basic_$0_Free_Tier-0055da?style=for-the-badge)](https://rapidapi.com/TeamAstroDial/api/astrodial)

</div>

---

## Why AstroDial?

Large Language Models hallucinate planetary degrees, historical Daylight Saving Time (DST) offsets, Placidus house cusps, retrograde triple-passes, and East Asian Four Pillars / Zi Wei Dou Shu palaces.

**AstroDial** replaces LLM guesswork with a deterministic, stateless, sub-arcminute computation engine built in pure TypeScript — exposed as both a **Remote MCP Server** and a **Global Edge REST API**, with token-optimized JSON designed specifically for AI Agents and consumer apps.

- **1900–2100 Historical Time Calibration**: Accurate IANA DST rules, political timezone overrides, astronomical Equation of Time (True Solar Time), and Late Zi (`23:00–24:00`) day-boundary handling via [`@astrodial/solar-time`](https://github.com/astrodial/solar-time).
- **True Cross-Cultural Hybrid Engine**: Western natal/synastry/transits/ACG alongside **100% English** BaZi Four Pillars & Zi Wei Dou Shu 12 Palaces (**0% CJK character leakage** when `lang: "en"`).
- **Strict Zero PII Architecture**: 100% stateless in-memory computation. Birth dates, times, genders, and locations are **never persisted or logged**. See [PRIVACY.md](https://github.com/astrodial/astrodial-templates/blob/main/PRIVACY.md).

---

## Live Interactive Playground & Free Public Feeds

- **5-Mode Horological Playground (18 Languages)**: [https://astrodial.app](https://astrodial.app) — Interactive Placidus/Whole Sign wheels, Synastry Bi-Wheel & Composite, 12-Month Retrograde Timeline, Live Sky & Daily Moon, and Astrocartography world map with live Token-counted JSON & copyable snippets.
- **Free Public 90-Day Cosmic Calendar (RFC 5545 `.ics`)**:
  ```text
  https://api.astrodial.app/public/cosmic-calendar.ics?tz=UTC&lang=en
  ```
  Subscribe directly in Apple Calendar, Google Calendar, or Outlook for Mercury retrogrades, Void-of-Course (VoC) Moon windows, New/Full Moons, and eclipses.
- **LLM & AI Agent Index**: [`llms.txt`](https://astrodial.app/llms.txt) · [`llms-full.txt`](https://astrodial.app/llms-full.txt)

---

## Production API & MCP Capabilities (`v2.0.0`)

All **7 MCP tools** are read-only, idempotent, and schema-verified across the [Official MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers?search=astrodial) and [Glama](https://glama.ai/mcp/connectors/io.github.astrodial/astrodial-mcp).

| Capability | MCP Tool | REST Endpoint | Apify PPE | RapidAPI Tier |
| :--- | :--- | :--- | :---: | :---: |
| **Daily Moon, VoC & Live Sky** | `get_daily_moon` | `POST /v1/moon/daily` | `$0.003` | Basic (`$0`+) |
| **Hybrid Natal Chart (Western + BaZi + Zi Wei)** | `get_hybrid_natal_chart` | `POST /v1/natal/hybrid` | `$0.005` / `$0.020` | Basic (`$0`+) |
| **Daily Transit Snapshot** | `get_transit_forecast` | `POST /v1/transits` | `$0.015` | Basic (`$0`+) |
| **90-Day Cosmic Calendar & ICS Export** | `get_cosmic_calendar` | `POST /v1/calendar` | `$0.015` | Basic (`$0`+) |
| **Synastry, Composite, 0–100 Score & BaZi Match** | `get_synastry_report` | `POST /v1/synastry` | `$0.025` / `$0.030` | Pro (`$9`+) |
| **Astrocartography GeoJSON, City Rank & Relocation** | `get_astrocartography` | `POST /v1/astrocartography` | `$0.035` | Ultra (`$29`+) |
| **12-Month Transit Timeline (3× Retrograde Passes)** | `get_transit_timeline` | `POST /v1/transits/timeline` | `$0.040` | Ultra (`$29`+) |

---

## Open-Core Repositories

AstroDial follows a transparent Open-Core model: time calibration utilities, automation workflows, and visualization shells are **MIT open-source**, while the core calculation engine is hosted as a managed pay-per-use service.

| Repository | License | Description |
| :--- | :---: | :--- |
| [**`astrodial/solar-time`**](https://github.com/astrodial/solar-time) | MIT | Zero-dependency TypeScript/JS library ([`@astrodial/solar-time`](https://www.npmjs.com/package/@astrodial/solar-time) on npm) for 1900–2100 historical IANA DST, political timezone overrides, Equation of Time True Solar Time, and Late Zi hour rules. |
| [**`astrodial/astrodial-templates`**](https://github.com/astrodial/astrodial-templates) | MIT | Ready-to-import **n8n** AI agent workflows (Weekly Digest, VoC Calendar Sync, Daily Moon Agent, ACG Relocation Agent), **MapLibre** ACG GeoJSON viewer shell, **Dify** OpenAPI 2.0.0 schema, and **Claude Desktop / Cursor** MCP configs. |

---

## Quick Connect (Remote MCP)

Connect AstroDial directly to Claude Desktop, Cursor, Windsurf, or any MCP-compatible client using your [Apify API token](https://apify.com/astrodial/astrodial-mcp):

```json
{
  "mcpServers": {
    "astrodial": {
      "url": "https://astrodial--astrodial-mcp.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_TOKEN"
      }
    }
  }
}
```

Or explore the REST API with 100 free calls/month on [RapidAPI Hub](https://rapidapi.com/TeamAstroDial/api/astrodial).

---

## Ecosystem & Contact

- **Official Website & Playground**: [https://astrodial.app](https://astrodial.app)
- **Apify Store (Remote MCP)**: [https://apify.com/astrodial/astrodial-mcp](https://apify.com/astrodial/astrodial-mcp)
- **RapidAPI Hub (REST API)**: [https://rapidapi.com/TeamAstroDial/api/astrodial](https://rapidapi.com/TeamAstroDial/api/astrodial)
- **Glama MCP Connector**: [https://glama.ai/mcp/connectors/io.github.astrodial/astrodial-mcp](https://glama.ai/mcp/connectors/io.github.astrodial/astrodial-mcp)
- **n8n Creator Profile**: [https://n8n.io/creators/astrodial](https://n8n.io/creators/astrodial)
- **npm Package**: [https://www.npmjs.com/package/@astrodial/solar-time](https://www.npmjs.com/package/@astrodial/solar-time)
- **Enterprise / Self-Hosted Commercial Licensing & Support**: [astrodial.hq@gmail.com](mailto:astrodial.hq@gmail.com)
