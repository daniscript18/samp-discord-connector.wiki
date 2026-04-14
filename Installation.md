# Installation

## SA-MP

Copy the plugin and helper library from the package into the server folder.

Windows:

```text
plugins/discord-connector.dll
log-core2.dll
```

Linux:

```text
plugins/discord-connector.so
log-core2.so
```

Copy the Pawn include into the compiler include folder:

```text
pawno/include/discord-connector.inc
```

Add the plugin to `server.cfg`.

Windows:

```text
plugins discord-connector
```

Linux:

```text
plugins discord-connector.so
```

## open.mp

The codebase also exposes an open.mp component through `DiscordComponent` in `src/main.cpp`.

Place the built connector in the open.mp component/plugin location used by your server layout, then configure `discord.bot_token` or `DCC_BOT_TOKEN`.

The component provides default config keys:

```text
discord.bot_token = ""
discord.intents = <all intents>
```

## Pawn include

Include the generated Pawn API file in your script:

```pawn
#include <discord-connector>
```
