# Creallo Parts: CAD MCP Server for Standard Parts in STEP and STL

[English](README.md) | [한국어](README.ko.md)

[![Creallo Parts, free 3D models of standard mechanical parts in STEP and STL](assets/creallo-parts.jpg)](https://parts.creallo.com/en)

**Creallo Parts is a CAD MCP server for finding standard mechanical parts by name, part number, or size.** Ask Claude, Codex, Cursor, VS Code, or Gemini CLI to look up dimensions, download STEP or STL files, build a STEP assembly, and generate a bill of materials (BOM).

The [Creallo Parts library](https://parts.creallo.com/en) has about 24,000 3D CAD models of standard mechanical and robotics parts. The MCP server and file downloads are free. You need a Creallo account to sign in.

## What you can ask

- Find an M5x16 stainless socket head cap screw and give me the STEP file.
- Which bolt, washer, and nut fit a 5.5 mm hole with an 11 mm grip?
- Give me a STEP file of a 3030 extrusion cut to 640 mm.
- Model a 500 x 400 x 300 mm frame in 3030 extrusion. Give me one STEP file and the BOM.
- Clean up this parts list and match it to parts in the library.

## Install

The server address is `https://parts.creallo.com/mcp` (streamable HTTP). The first time you connect, your browser opens so you can sign in with your Creallo account.

### Claude

Open [Creallo Parts in the Claude directory](https://claude.ai/directory/connectors/creallo-parts) and click **Connect**.

### Claude Code

Install the plugin, which includes the MCP server and the agent skill:

```
/plugin marketplace add creallo/creallo-parts
/plugin install creallo-parts@creallo
```

Or add only the MCP server:

```
claude mcp add --transport http creallo-parts https://parts.creallo.com/mcp
```

### Codex

```
codex mcp add creallo-parts --url https://parts.creallo.com/mcp
codex mcp login creallo-parts
```

### Cursor

Add this to `~/.cursor/mcp.json`, or to `.cursor/mcp.json` in your project:

```json
{
  "mcpServers": {
    "creallo-parts": { "url": "https://parts.creallo.com/mcp" }
  }
}
```

### VS Code

[Install Creallo Parts in VS Code](https://vscode.dev/redirect?url=vscode%3Amcp%2Finstall%3F%257B%2522name%2522%253A%2522creallo-parts%2522%252C%2522type%2522%253A%2522http%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fparts.creallo.com%252Fmcp%2522%257D), or add this to `.vscode/mcp.json`:

```json
{
  "servers": {
    "creallo-parts": { "type": "http", "url": "https://parts.creallo.com/mcp" }
  }
}
```

### Gemini CLI

```
gemini extensions install https://github.com/creallo/creallo-parts
```

### Other MCP clients

Add `https://parts.creallo.com/mcp` as a streamable HTTP server. For ChatGPT and the Gemini app, follow the [setup guide](https://parts.creallo.com/en/developers).

## Parts library

| Category | Examples |
|---|---|
| [T-slot aluminum extrusions](https://parts.creallo.com/en/library?c=mat.profile) | [2020](https://parts.creallo.com/en/p/CP-110813-0), [3030](https://parts.creallo.com/en/p/CP-110815-8), [4040](https://parts.creallo.com/en/p/CP-110795-3), modeled at the length you need |
| [Tubes](https://parts.creallo.com/en/library?c=mat.tube), [bars](https://parts.creallo.com/en/library?c=mat.bar), and [sheets](https://parts.creallo.com/en/library?c=mat.metal_sheet) | Metal and plastic stock, cut to size |
| [Fasteners: bolts, nuts, and washers](https://parts.creallo.com/en/library?c=fasten) | [M5x16 socket head cap screw](https://parts.creallo.com/en/p/CP-106440-3), [M10x20 hex bolt](https://parts.creallo.com/en/p/CP-104885-8), [M5 hex nut](https://parts.creallo.com/en/p/CP-103513-1), [M5 flat washer](https://parts.creallo.com/en/p/CP-107054-9) |
| [Bearings](https://parts.creallo.com/en/library?c=mot.bearing) | [608 ZZ](https://parts.creallo.com/en/p/CP-101037-0), [6201 ZZ](https://parts.creallo.com/en/p/CP-100843-2), [LM8UU linear bearing](https://parts.creallo.com/en/p/CP-107236-8) |
| [Motion and transmission](https://parts.creallo.com/en/library?c=motion) | [MGN12C linear guide](https://parts.creallo.com/en/p/CP-107321-7), [GT2 20-tooth pulley](https://parts.creallo.com/en/p/CP-109166-1), [5–8 mm shaft coupling](https://parts.creallo.com/en/p/CP-109044-1) |
| [Motors and drives](https://parts.creallo.com/en/library?c=actuation) | [NEMA 17](https://parts.creallo.com/en/p/CP-108159-3) and [NEMA 23](https://parts.creallo.com/en/p/CP-108163-5) stepper motors, servos, BLDC motors, gearboxes |
| [Sensors and cameras](https://parts.creallo.com/en/library?c=sense) | LiDAR, IMUs, encoders, proximity sensors |
| [Computers and control](https://parts.creallo.com/en/library?c=brain) | [Raspberry Pi 5](https://parts.creallo.com/en/p/CP-101694-2), [Arduino UNO R4 WiFi](https://parts.creallo.com/en/p/CP-101454-5) |

You can [search the library](https://parts.creallo.com/en/library), check dimensions, and view models in 3D without an account.

## MCP tools

| Tool | What it does |
|---|---|
| `search_parts` | Finds parts by name, part number, or size |
| `fit_hole` | Finds the bolt, nut, and washer that fit a hole |
| `get_product` | Lists every size and option of one product, such as all lengths of a screw |
| `get_part` | Returns full specs, dimensions, and how closely the 3D model matches the real part |
| `get_model` | Returns a STEP or STL file, cut to length when the part is stock material |
| `make_assembly` | Combines parts into one STEP assembly |
| `standard_bom` | Turns a parts list in any format into a BOM in Excel, CSV, or JSON |
| `draft_build_inquiry` | Drafts an email asking Creallo for a manufacturing quote. It never sends the email |
| `send_request` | Reports a missing part or a wrong value to Creallo Parts |

The plugin also includes an [agent skill](skills/creallo-parts/SKILL.md) that tells the agent which tool to use and explains part numbers, units, and the coordinate origin of each model.

## REST API

The same tools work over HTTP. See the [OpenAPI file](https://parts.creallo.com/openapi.json) and the [developer guide](https://parts.creallo.com/en/developers).

## Limits, data, and licensing

- **Limits:** each account gets 500 calls per day, 30 calls per minute, and 300 3D models per day.
- **Accuracy:** threads are not modeled. Check critical dimensions against the manufacturer's drawing before production.
- **Data:** your AI app sends part searches, parts lists, and any request you choose to submit to the Creallo Parts server. We cannot see the rest of your conversation. See the [privacy policy](https://parts.creallo.com/en/privacy).
- **Manufacturing note:** assembly and BOM results include a short note promoting Creallo's own manufacturing services and what a quote needs.
- **Licensing:** you may use the models in commercial designs. Bulk downloading, republishing the library, and AI training are not allowed. See the [terms](https://parts.creallo.com/en/terms).

## About this repository

This repository holds the plugin files only. The 3D models and the server code are not here. The plugin files are under the [MIT License](LICENSE), which does not cover the Creallo name and logo or the models in the library.

Creallo Parts is run by [Creallo](https://creallo.com/en?utm_source=CrealloParts&utm_medium=webpage&utm_id=CrealloParts&utm_content=github), an on-demand manufacturing company in Korea.

## Support

Questions and part requests: support@creallo.com
