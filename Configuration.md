# Configuration

## Required bot token

The connector will not finish loading unless a Discord bot token is available.

Preferred environment variable:

```text
DCC_BOT_TOKEN
```

Deprecated fallback:

```text
SAMP_DISCORD_BOT_TOKEN
```

## SA-MP config keys

When running as a SA-MP plugin, the connector also reads values from `server.cfg`:

```text
discord_bot_token
discord_bot_intents
```

Example:

```text
discord_bot_token your_bot_token_here
discord_bot_intents 3276799
```

## open.mp config keys

When running as an open.mp component, the connector reads:

```text
discord.bot_token
discord.intents
```

If the keys do not exist, the component adds defaults:

```text
discord.bot_token = ""
discord.intents = <all intents>
```

## Intents

The connector defaults to all intents when `DCC_BOT_INTENTS`, `discord_bot_intents`, or `discord.intents` is missing or invalid.

If Discord rejects the connection because of intent permissions, enable the required privileged intents in the Discord Developer Portal for the bot application.

## Token safety

Never commit a bot token to git. Prefer environment variables for public repositories and CI logs.
