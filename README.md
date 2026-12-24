# Aibuyi (爱不易)

A lightweight Windows desktop addon manager for World of Warcraft players. Early development; independent project.

## Status

Early-stage project. Not yet in production. No API key has been issued yet, and there is no production traffic.

## Scope

In scope:
- Browse the WoW addon catalog and view addon details/files
- Search and filter by category and game version
- Install or update individual addons
- Back up local addon configurations

Out of scope:
- Replicating the CurseForge storefront, community, author services, or monetization
- Permanently mirroring or re-hosting CurseForge files
- Caching file contents
- Bypassing author distribution settings or rate limits

## Architecture

Electron desktop client → Aibuyi backend → CurseForge API/CDN.

The API key is stored only on the backend and is never embedded in or sent to the desktop client.

## Integration principles

- Respect author distribution settings
- Preserve attribution and link back to CurseForge project pages
- Do not permanently mirror or re-host files
- Handle rate limits and 401/429 responses properly
- Use short-lived non-file metadata caching only if permitted; otherwise use real-time requests

## Disclaimer

Aibuyi is an independent project and is not affiliated with or endorsed by CurseForge or Overwolf.
