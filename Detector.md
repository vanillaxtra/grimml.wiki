# Detector

The detector scores live fights with the trained models and reports flags the way Grim does. It is alert-first: punishments are off by default.

## Current models

| Module | Grim check | Enabled |
|---|---|---|
| Kill Aura | `MLKillAura` | yes |
| Silent Aim | `MLSilentAim` | yes |
| Aim Assist | `MLAimAssist` | no |
| Triggerbot | `MLTriggerbot` | no |

The live list is in [`models/manifest.json`](https://github.com/vanillaxtra/grimml/blob/main/models/manifest.json).

## What alerts look like

Alerts use Grim's own `alerts-format` and prefix and go to everyone with `/grim alerts` on:

```
Grim » Steve failed MLKillAura (x1) 7/24 windows (29%, line 20%) avg 0.71
```

- Grim's `FlagEvent` fires for every flag, so other Grim add-ons can see and cancel it.
- Discord alerts go to Grim's webhook (or `alerts.webhook-url`) in Grim's embed style.
- Grim's API has no way to register third-party checks, so `/grim` commands, Grim's `punishments.yml` and Grim's violation history don't know about these checks.

## How it decides

1. Packet threads copy rotation, position, on-ground and attack times into a small per-player ring, one frame per tick.
2. A background thread wakes every 2 s. For each player who attacked recently it takes the last 160 frames, computes 13 features and scores every enabled model.
3. A window is flagged when its score passes the model's window threshold (set at 5% of legit windows).
4. A **fight** is flagged once at least 10 windows were scored and the flagged share reaches `alert_share`. Then the count restarts.

Nothing runs on the main thread except a tick counter and sending messages.

## Commands and permissions

| Command | |
|---|---|
| `/gmld status` | loaded models, thresholds, windows scored, last scan |
| `/gmld update` | check for new models now |
| `/gmld reload` | reload `config.yml` |

`/gmld` is short for `/grimmldetector`.

| Permission | |
|---|---|
| `grimml.detect.admin` | use the commands (op) |
| `grimml.detect.bypass` | never scanned |

Creative and spectator players and Floodgate (Bedrock) players are skipped.

## Config

`plugins/GrimMLDetector/config.yml`:

| Key | Default | Meaning |
|---|---|---|
| `models.auto-update` | `true` | download newer models from GitHub |
| `models.check-every-minutes` | `15` | how often to check |
| `window.frames` | `160` | must match the recorder's `ring-capacity` |
| `scan.interval-ms` | `2000` | how often windows are scored |
| `scan.min-attacks` / `min-frames` | `2` / `40` | skip windows with less |
| `scan.fight-gap-ms` | `20000` | this long without attacking starts a new fight |
| `scan.skip-bedrock` | `true` | never scan Floodgate players |
| `alerts.format` | `""` | empty = Grim's own format |
| `alerts.webhook-url` | `""` | empty = Grim's webhook |
| `punishments.enabled` | `false` | console commands at violation counts |

## Model updates

Models are bundled in the jar. With `auto-update` on, the plugin checks the manifest every 15 minutes, downloads newer models, verifies every sha256 and swaps them in without a restart. A failed download keeps the old models.
