# WebRepeat

![type](https://img.shields.io/badge/type-rule%20check-00bcd4.svg) ![default](https://img.shields.io/badge/default-on-brightgreen.svg) ![clients](https://img.shields.io/badge/clients-1.21.2%2B-orange.svg)

**Stun webs (axe hit, swap to cobwebs, cobweb placed within 1 s) repeated with the same tick timing.**

<!-- GIF: webrepeat - add a clip of this check flagging -->

---

# At a Glance

| | |
|---|---|
| **Check name** | `WebRepeat` |
| **Type** | Rule check (no model, exact) |
| **Default** | On |
| **Clients** | 1.21.2+ (client ticks) |
| **Bypass** | `grimml.bypass.webrepeat` |
| **Config section** | `combo-repeat` |

---

# What It Detects

* Signature: swap-in (or none), hit → cobweb swap, cobweb swap → place.
* Never repeated by hand: at most 43% of one player's webs had the same timing.
* No cheat recordings yet, so cheat detection is UNVERIFIED.

---

# Tested Against

| Measure | Value |
|---------|-------|
| Legit max identical | 43% |
| Legit alerts | 0 (~15 sessions) |

<sub>Source: recorded fights replayed. Numbers change as models and data are updated.</sub>

---

# Configuration

```yaml
combo-repeat:
  web: true
  count: 8
  of: 10
```

### How the cheat works

A stun web is: hit with the axe to disable the shield, swap to cobwebs, and place a web on the opponent to trap them. Macros do this with fixed delays, so every web is timed the same.

### What GrimML measures

Each stun web is written down as the number of client ticks between its steps (axe swapped in, axe hit, swap to cobwebs, cobweb placed). The check alerts when `count` (8) of the last `of` (10) stun webs have exactly the same timing.

### Why legit players do not flag

Placing a web means aiming at a block, not just clicking, so the timing varies from web to web by hand. In recorded legit fights, at most 43% of one player's webs had the same timing, well under the 80% needed. There were 0 legit alerts.

### Known false flags and limits

- Very few recorded stun webs, legit or cheating. The numbers above come from about 20 legit sessions and 8 cheat sessions across all combo types. UNVERIFIED on a live server.
- **Needs 1.21.2+ clients** (client ticks).
- A macro with random delays avoids it.

### Tuning for your server

```yaml
combo-repeat:
  web: true
  count: 8   # combos with exactly the same timing ...
  of: 10     # ... among this many latest stun webs
```

Raise `count` (for example to 9) if a legit web player ever flags. It shares `lunge-rate.alert-cooldown-ms`. `grimml.bypass.webrepeat` exempts a player.

### Example alerts

The player name and numbers below are illustrative.

```
GrimML » Player flagged Stun Web (90%) x1
Details: 90% of the last 10 stun webs identical to the tick: swap-in 0t, swap away 1t, cobweb place 1t
```

### Notes and history

- 1.1.0: first release, on by default.


[Home](Home) · [All Checks](Checks) · [Configuration](Configuration)
