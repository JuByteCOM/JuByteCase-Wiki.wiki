## Compatibility

JuByteCase is compatible with **Minecraft 1.13+** (Paper / Purpur recommended).

## Requirements

- Minecraft server version **1.13+**
- **Java 17+** (recommended for modern server builds)
- Database (optional)
  - H2Portable (built-in, default)
  - MySQL/MariaDB

> **Vault / Economy:** The plugin can hook into Vault if present, but Vault is optional.

## Installation

1. Download the latest plugin `.jar`
2. Place it into your server `plugins/` folder
3. Start the server once (configs will be generated in `plugins/CaseOpening/`)
4. Configure (optional):
   - `database.yml` (if you want MySQL/MariaDB)
   - `config.yml` (timing, sounds, rarities, particles)
   - `cases.yml` (cases & items) or use the in‑game editor
5. Reload/restart
   - `/case reload`

That’s it — the plugin is ready.
