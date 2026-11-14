# Recording Format

Each combat window is one file. Current files start with the magic `GML3` (schema 3). Older `GML1` and `GML2` files are still readable by the training pipeline and are never rewritten.

## File names

| Kind | Name |
|---|---|
| automatic window | `<date>_<anonId>_<session>_<rand>.gmlml` |
| marked session | `<date>_<markId>_<rand>.gmlml` |

Every file of one mark shares the same `m########` id.

## Contents

- **Header:** fight and window ids, role (attacker, target, bystander), trigger, label source, validity bits, session and anonymized player ids, time, MSPT, ping, kit, server, map, Minecraft, Grim and PacketEvents versions, taxonomy version and hash.
- **Body:** Deflate-compressed, delta-encoded per-tick frames (position, rotation, input flags, ping, ack tick) plus typed events: attacks, damage, swings, item use, inventory, shield, totem, knockback, block place, setbacks and markers.

## Sidecar files

| File | What |
|---|---|
| `sessions.idx` | join, quit, mark and Grim lines |
| `marks.csv` | staff mark ledger with ids |
| `grim-labels.csv` | weak labels from Grim |
| `grim-review.csv` | staff review results |
| `grim-checks.json` | Grim check catalog |
| `test-accounts.txt` | test account list |

## Code

- Encoder: `recorder/src/main/java/dev/grimml/format/BinaryFormat.java`
- Round-trip check: `BinaryFormatSelfCheck`, which also writes fixtures for the Python parity test
- Decoder: `training/grimml_train/decode/`

Any change to the format must update both sides and pass `mvn clean package` and `pytest`.
