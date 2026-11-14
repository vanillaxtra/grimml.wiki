# Installation

There are no release builds yet. Build from source.

## Requirements

| | |
|---|---|
| Server | Paper or a fork (Leaf, Purpur), 1.21.1 through 26.x. Folia is not supported yet |
| Java | 21 or newer |
| Required | [PacketEvents](https://github.com/retrooper/packetevents) 2.14.0+ |
| Detector also needs | GrimAC |
| Optional for the recorder | GrimAC (weak labels), Geyser-Spigot / floodgate (Bedrock detection), LiteBans (ban labels) |

## Build

Needs JDK 21+ and Maven.

```bash
git clone https://github.com/vanillaxtra/grimml
cd grimml
mvn clean package
```

This builds both plugins and runs the self-checks:

- `recorder/target/grimml-0.1.0-SNAPSHOT.jar`
- `detector/target/grimml-detector-0.1.0-SNAPSHOT.jar`

Use `mvn clean package -DskipTests` to skip the self-checks.

## Recorder

1. Copy the recorder jar and PacketEvents into `plugins/`.
2. Start the server once. It creates `plugins/grimml/config.yml`, `taxonomy.yml` and `grim-weights.yml`.
3. **Change `anonymize-salt`** in `config.yml` to a long random value. Keep it secret.
4. Run `/grimml reload` or restart.

Recordings go to `plugins/grimml/recordings/`.

## Detector

1. Copy the detector jar into `plugins/`. GrimAC and PacketEvents must already be installed.
2. Start the server. `plugins/GrimMLDetector/config.yml` is created; the defaults are fine.

The detector does not need the recorder. Run the recorder only on servers where you collect data.

Next: [[Recorder]] or [[Detector]].
