# FAQ

**Does grimml ban people?**
The recorder never does. The detector only alerts by default; `punishments.enabled` is `false`. Don't turn it on with the current models.

**Does it lag the server?**
The packet path doesn't allocate or lock, scoring runs off the main thread, and the recorder pauses itself on high MSPT or a full disk.

**Do I need the recorder to use the detector?**
No. The detector only needs GrimAC and PacketEvents.

**Does it work on Folia?**
Not yet. Both plugins still use the Bukkit scheduler.

**Bedrock players?**
They're detected through Geyser or Floodgate. The detector skips them because the models are trained on Java clients.

**Why don't the checks show up in `/grim`?**
Grim's API has no way to add third-party checks to its list. Alerts, `FlagEvent` and Discord still work.

**How good are the models?**
Not good yet. They were trained on one tester using one client. See `held_out_core_auc` in `models/manifest.json` for each module's score.

**How can I help?**
Record labeled sessions (see [[Labeling]]) and read [CONTRIBUTING.md](https://github.com/vanillaxtra/grimml/blob/main/CONTRIBUTING.md).
