# Privacy

grimml is built so a recording can't be traced back to a player without the server's secret salt.

## What is stored

- player ids as salted SHA-256 hashes (`anonymize-salt`)
- a random session id per login
- movement, rotation, inputs, attacks and other combat events
- server, map and kit tags you set in the config

## What is never stored

- raw UUIDs
- player names
- IP addresses
- chat

## Your responsibilities

- **Change `anonymize-salt`** before recording, and never share it. Anyone with the salt can match hashes to known UUIDs.
- Use a different salt for every dataset you share publicly.
- Use `position-mode: relative` on survival servers so recordings don't reveal base locations.
- Tell players that combat data is recorded for anticheat research, as your local law requires.

Found a way raw ids leak? See the [security policy](https://github.com/vanillaxtra/grimml/blob/main/SECURITY.md).
