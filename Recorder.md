# Recorder

The recorder captures combat on the server and writes one file per combat window. It never punishes anyone.

## How it works

1. **Packet thread:** PacketEvents hands rotation, position, input and attack packets to per-player ring buffers. No allocations, no locks, no Bukkit calls.
2. **Main thread:** a sampler reads ping, sprint, sneak, vehicle, elytra and Bedrock state, and runs the safety checks (MSPT and disk cap).
3. **Grim flags:** if GrimAC is installed, its flags are added as weak evidence.
4. **Writer thread:** when a player attacks, the last `pre-combat-seconds` and next `post-combat-seconds` are copied out and written to disk. If the writer queue is full the newest window is dropped, so the server is never slowed down.

## Commands

All commands need `grimml.admin` (op by default) and work from console and RCON.

| Command | What it does |
|---|---|
| `/grimml status` | enabled or paused, windows written and dropped, bytes on disk |
| `/grimml pause` / `resume` | stop or resume writing windows |
| `/grimml reload` | reload `config.yml`, `taxonomy.yml` and `grim-weights.yml` |
| `/grimml mark start <account> <label> [client] [module] [key=value...]` | start a labeled segment, see [[Labeling]] |
| `/grimml mark end <account>` | end the open segment |
| `/grimml mark list` / `get <id>` | show open and recent marks |
| `/grimml testaccount [account] [on\|off]` | flag an account as a test account |
| `/grimml suspects [limit]` | top Grim evidence scores (anonymized ids) |
| `/grimml review next` | next window flagged for staff review |
| `/grimml review mark <id> confirmed\|legit\|unsure` | record a review result |

## Config

`plugins/grimml/config.yml`:

| Key | Default | Meaning |
|---|---|---|
| `enabled` | `true` | master switch |
| `anonymize-salt` | `change-me` | salt for player id hashing, **change it** |
| `recording-mode` | `auto` | `auto` records attacker, target and nearby players; `mark-only` records only the marked player while a mark is open |
| `pre-combat-seconds` / `post-combat-seconds` | `5` / `2` | how much is kept before and after the attack |
| `writer-interval-ms` | `2000` | how often the writer drains |
| `writer-queue-capacity` | `256` | windows waiting to be written before new ones are dropped |
| `ring-capacity` | `160` | frames per player (160 ≈ 8 s at 20 TPS) |
| `event-ring-capacity` | `512` | events per player per window |
| `mspt-pause-threshold` | `50.0` | pause recording above this MSPT, `0` = off |
| `max-disk-mb` | `20480` | pause when recordings exceed this size, `0` = unlimited |
| `recordings-dir` | `recordings` | output folder inside the plugin folder |
| `server-id` / `mode-kit` / `map-id` | `default` / `unknown` / `unknown` | tags written into every window |
| `position-mode` | `absolute` | `absolute` for FFA arenas, `relative` for survival privacy |
| `bystander-range` / `bystander-max` | `16` / `4` | nearby players included in a fight |
| `ban-labels.enabled` | `true` | label players banned for combat reasons as SUSPECT |
| `grim-evidence.enabled` | `true` | weak labels from Grim flags |

## Safety

- **MSPT pause:** recording pauses when MSPT goes above `mspt-pause-threshold` and resumes below 80% of it.
- **Disk cap:** recording pauses when the folder passes `max-disk-mb`.
- **Drop newest:** a full writer queue drops new windows instead of blocking.

`/grimml status` shows when any of these are active.
