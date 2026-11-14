# Labeling

Models only learn from labeled data. Labels come from three places, from strongest to weakest:

| Source | Label | How |
|---|---|---|
| Staff mark | `CHEAT` or `LEGIT_CONFIRMED` | `/grimml mark` while recording a known session |
| Ban backfill | `SUSPECT` | a combat ban (LiteBans or vanilla) labels that player's recent windows |
| Grim evidence | weak score | Grim flags add a decaying score, never `CHEAT` on their own |

Training only uses `CHEAT` against `LEGIT_CONFIRMED`. Unlabeled windows are never treated as legit.

## Recording a session

1. Make sure `taxonomy.yml` lists the client and module you are testing.
2. Start the mark:
   ```
   /grimml mark start Alt1 CHEAT meteor "Kill Aura" range=3.5 client-name=meteor
   ```
   or for a legit session:
   ```
   /grimml mark start Alt1 LEGIT_CONFIRMED
   ```
3. The command prints a mark id like `m83e5404d`. Every file from this mark has that id in its name.
4. Fight. The marked player sees an action bar with the label, timer, ping, jitter, MSPT and frame count. Green means the data is clean; see the [accessibility page](https://github.com/vanillaxtra/grimml/blob/main/ACCESSIBILITY.md) for the exact thresholds.
5. End it:
   ```
   /grimml mark end Alt1
   ```

Use `/grimml mark list` and `/grimml mark get <id>` to check marks later. All marks are also in `marks.csv`.

## Tips for good data

- **Fight a moving opponent.** A target that stands still (an afk alt) makes legit hits look like Kill Aura. Use a real player or a PvP bot.
- **Keep ping and MSPT low.** Red values on the action bar mean the session is noisy.
- **Record legit sessions too,** in the same arena and kit as the cheat sessions. Otherwise the model learns the arena instead of the cheat.
- **Use `recording-mode: mark-only`** on busy servers so only the marked player is written.
- Mark test accounts with `/grimml testaccount` so they stay separate from normal players.
