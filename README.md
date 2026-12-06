# Aerolith Client

Version **1.0.0**  
Minecraft **26.3**  
Fabric Loader **0.20.1**  
Java **25**

Server: `<IP>:25568`  
Voice: `25569/UDP`

## Install

1. Install Java 25.
2. Create a Fabric 26.3 instance with Fabric Loader 0.20.1.
3. Copy `mods`, `config`, `resourcepacks` and `shaderpacks` into the instance.
4. Allocate 6 GB RAM.
5. Launch the game and connect to `<IP>:25568`.

Do not mix these files with an older Aerolith build. Remove old mods first.

## First join

The server has no whitelist. Register on first join:

```text
/register <password> <password>
/login <password>
```

Password length is 6–64 characters.

## Resource packs

Enable in this order:

1. Fresh Animations
2. Fresh Animations: Extensions
3. Jicklus
4. Motschen's Better Leaves
5. Nebulous Nights (optional, for Nuit)

## Shaders

Choose one in Iris:

- Complementary Reimagined
- BSL
- MakeUp Ultra Fast

Start without shaders, check FPS, then enable.

## Folders

```text
mods/          91 mods
shaderpacks/   3 shader packs
resourcepacks/ 5 resource packs
config/        client configuration
```

`MODS.txt` lists every mod with its version and Modrinth download URL.  
`SHA512SUMS` verifies the files:

```bash
sha512sum -c SHA512SUMS
```

## Twilight Forest

Use the portal near spawn or:

```text
/warp tp twilight
```

Return with `/spawn`.

## Troubleshooting

- **Registry mismatch on join** — the client and server mods differ. Use this exact folder, not an older pack.
- **Java version error** — select Java 25 in the launcher.
- **Low FPS** — disable shaders, AmbientSounds or Particle Rain; set render distance 10–12.
- **No voice** — allow `25569/UDP` in the firewall and check the input device.
- **Crash on startup** — remove duplicate mods and confirm Fabric Loader 0.20.1.

## Notes

This is a client-only distribution. Server files and world data are not included. All mods, resource packs and shaders are downloaded from Modrinth; see `NOTICE.md`.
