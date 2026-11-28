# TovCore MCP

Official Remote MCP integration for [TovCore](https://tovcore.com) — a Christian worship song review catalog (42,986 songs) with transparent 0–10 theological scoring, Scripture matching, and deterministic Sunday setlist planning.

## Remote Endpoint (Streamable HTTP · JSON-RPC 2.0)

```
https://tovcore.com/api/mcp
```

Read-only tools require **zero API keys**.

```json
{
  "mcpServers": {
    "tovcore": {
      "url": "https://tovcore.com/api/mcp"
    }
  }
}
```

## Available Tools (8)

- `get_system_manifest` (Tier 0): Capability overview, theological scale (0–10), and D-428 guard rules.
- `search_songs` (Tier 0): Search songs by title, artist, language (`zh`/`en`/`ko`/`ja`), minimum theological score, tempo, or negative exclusions.
- `search_by_scripture` (Tier 0): Find worship songs anchored to a Bible book or scripture theme.
- `get_song_detail` (Tier 0): Retrieve metadata, theological score, Scripture/theme tags, and canonical TovCore URL.
- `list_popular_songs` (Tier 0): List most-played worship songs and community tempo votes.
- `plan_worship_setlist` (Tier 0): Plan a balanced worship flow (opening fast -> proclamation -> response slow) honoring theological score, Scripture, D-428 guard, and negative constraints.
- `propose_setlist_save` (Tier 1): Stage a 1-tap confirmation card or inbox proposal; external MCP callers never mutate user playlists directly.
- `list_my_proposals` (Tier 0, Bearer JWT): List pending/confirmed proposals in the authenticated owner's inbox.

## Documentation & Policies

- MCP Docs & Live Probe: https://tovcore.com/mcp/
- Theology Standard: https://tovcore.com/standard
- Privacy Policy: https://tovcore.com/privacy
- Terms of Service: https://tovcore.com/terms
- Contact: hello@tovcore.com
