# samp-discord-connector

Discord connector plugin for SA-MP and open.mp servers.

## Credits

Original project by maddinat0r:

- https://github.com/maddinat0r/samp-discord-connector

This continuation is maintained by daniscript18, with ongoing work on Windows/Linux builds, packaging, release automation, and project support.

## What this project provides

- SA-MP plugin: `discord-connector.dll` on Windows and `discord-connector.so` on Linux.
- open.mp component support through the SDK in `libs/omp-sdk`.
- Logging helper library: `log-core2.dll` on Windows and `log-core2.so` on Linux.
- Pawn include: `pawno/include/discord-connector.inc`.
- GitHub Actions packages for Windows x86 and Linux i386.

## Wiki pages

- [[Build and Releases|Build-and-Releases]]
- [[Installation]]
- [[Configuration]]
- [[Pawn API Overview|Pawn-API-Overview]]
- [[Project Structure|Project-Structure]]
- [[Troubleshooting]]

## Quick download path

Every successful build uploads workflow artifacts:

- `discord-connector-<version>-win32.zip`
- `discord-connector-<version>-linux-i386.zip`

Tagged builds such as `v1.0.0` publish the same zips to the GitHub Release for that tag.

## Package contents

Windows package:

- `plugins/discord-connector.dll`
- `log-core2.dll`
- `pawno/include/discord-connector.inc`
- `LICENSE`

Linux package:

- `plugins/discord-connector.so`
- `log-core2.so`
- `pawno/include/discord-connector.inc`
- `LICENSE`

## Runtime configuration

The connector needs a Discord bot token before it can start.

SA-MP can use:

- `DCC_BOT_TOKEN`
- `DCC_BOT_INTENTS`
- `discord_bot_token` in `server.cfg`
- `discord_bot_intents` in `server.cfg`

open.mp can use:

- `DCC_BOT_TOKEN`
- `DCC_BOT_INTENTS`
- `discord.bot_token` in the open.mp config
- `discord.intents` in the open.mp config

`SAMP_DISCORD_BOT_TOKEN` is still read as a deprecated fallback.
