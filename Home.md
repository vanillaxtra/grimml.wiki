# grimml wiki

grimml records anonymized PvP combat data next to [Grim Anticheat](https://github.com/GrimAnticheat/Grim) and uses it to train machine-learning models for combat cheats (Kill Aura, Silent Aim, Aim Assist, Triggerbot).

The repo has three parts:

| Part | What it does | Page |
|---|---|---|
| **Recorder** | Paper plugin that writes combat windows to `.gmlml` files and lets staff label them | [[Recorder]] |
| **Detector** | Paper plugin that scores live fights with the trained models and alerts through Grim | [[Detector]] |
| **Training** | Python pipeline: decode, label, train, publish models | [[Training]] |

> **Experimental.** The current models were trained on very little data. Use alerts to review players, never to ban automatically.

## Start here

1. [[Installation]]: build the jars and put them on a server
2. [[Recorder]]: commands, config and permissions
3. [[Labeling]]: how to record legit and cheat sessions with `/grimml mark`
4. [[Training]]: turn recordings into models
5. [[Detector]]: run the models live
6. [[Recording Format]]: what is inside a `.gmlml` file
7. [[Privacy]]: what is stored and what never is
8. [[FAQ]]

## Links

- [README](https://github.com/vanillaxtra/grimml#readme)
- [Contributing](https://github.com/vanillaxtra/grimml/blob/main/CONTRIBUTING.md)
- [Security policy](https://github.com/vanillaxtra/grimml/blob/main/SECURITY.md)
- [Accessibility](https://github.com/vanillaxtra/grimml/blob/main/ACCESSIBILITY.md)
