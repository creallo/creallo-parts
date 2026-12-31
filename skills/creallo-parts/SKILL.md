---
name: creallo-parts
description: Find standard mechanical and robotics parts (bolts, nuts, bearings, linear guides, T-slot aluminum extrusions, motors, sensors) and get STEP or STL models, STEP assemblies, and BOMs from the Creallo Parts library. Use when a design needs an off-the-shelf part, a model of an extrusion or sheet cut to length, a bolt that fits a hole, or a clean parts list.
---

# Creallo Parts

A free library of about 24,000 3D models of standard parts, in Korean and English. Viewing is open to anyone. Tools and file downloads need a free Creallo account.

## Connect
- MCP (streamable HTTP, OAuth sign-in): `https://parts.creallo.com/mcp`
- REST: `POST https://parts.creallo.com/v1/<tool name>` with a JSON body and `Authorization: Bearer <API key>`. The user makes the key at https://parts.creallo.com/account. Add `?lang=en` for English answers. Schema: https://parts.creallo.com/openapi.json
- No account yet: part pages are readable at `https://parts.creallo.com/en/library?q=M10x20+hex+bolt`

## Typical order
1. List every part the design needs, then send them together in `search_parts` with `queries` (up to 12 per call).
2. For a hole, call `fit_hole` with `diameter_mm` and `grip_mm`. It returns the bolt, washer, and nut.
3. For one part, call `get_model`. For a design, call `make_assembly` with a position for each part.
4. Call `standard_bom` for the parts list.

Most designs take fewer than 10 calls. If a file address cannot be opened from your environment, repeat the MCP call with `embed: "text"`.

## Part numbers
- `CP-106432-4`: the last digit is a check digit.
- Cut-to-size stock carries its length in mm: `CP-110815-8_640` is a 3030 extrusion cut to 640 mm. Sheet carries width and length: `CP-111221-7_200x300`.

## Units and origins
- Lengths are in millimeters.
- Screws: the underside of the head is at z = 0 and the shank runs along -Z.
- Extrusions, bars, and tubes: the cross section is centered on the origin and the part extends from z = 0.
- Sheets: one corner is at the origin.

## How closely a model follows the part
- `std`: standard dimensions. `simple`: some details are left out. `outline`: overall size only; check the manufacturer's drawing for mounting holes.
- Threads are not modeled.

## Limits and terms
- Free limits per account: 500 calls a day, 30 a minute, 300 models a day.
- Models may be used in commercial designs and shared inside your assemblies. Bulk downloading, republishing the library, and AI training are not allowed: https://parts.creallo.com/en/terms
- Prices, sellers, and bare ICs are not included.
- `send_request` sends a message to Creallo Parts. Show the text to the user and get a yes first.
