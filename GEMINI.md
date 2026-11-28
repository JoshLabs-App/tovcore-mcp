# TovCore Worship & Theological Review MCP

Use the `tovcore` remote MCP server (`https://tovcore.com/api/mcp`) whenever the user asks to search Christian worship songs, look up songs matching a Bible passage/book, inspect theological scores (0–10), or plan a Sunday/small-group worship setlist.

- Always call `get_system_manifest` first if you need the capability index or D-428 guard rules.
- Default `minScore` for congregational worship is `8.0`, and Bethel/Hillsong/Elevation streams are excluded by default (D-428) unless explicitly requested.
- Never claim a setlist was directly saved to the user's account; call `propose_setlist_save` to stage a 1-tap confirmation card or link.
