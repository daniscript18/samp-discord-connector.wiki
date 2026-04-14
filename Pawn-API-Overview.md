# Pawn API Overview

The generated include is `discord-connector.inc`. It defines handles, constants, natives, and callbacks for Discord objects.

## Main handle types

- `DCC_Channel`
- `DCC_User`
- `DCC_Role`
- `DCC_Guild`
- `DCC_Message`
- `DCC_Embed`
- `DCC_Emoji`
- `DCC_Command`
- `DCC_Interaction`

## Common constants

- `DCC_INVALID_CHANNEL`
- `DCC_INVALID_USER`
- `DCC_INVALID_ROLE`
- `DCC_INVALID_GUILD`
- `DCC_ID_SIZE`
- `DCC_USERNAME_SIZE`
- `DCC_NICKNAME_SIZE`
- `DCC_EMOJI_NAME_SIZE`
- `DCC_COMMAND_SIZE`
- `DCC_COMMAND_DESCRIPTION_SIZE`

## Native groups

Channels:

- `DCC_FindChannelByName`
- `DCC_FindChannelById`
- `DCC_SendChannelMessage`
- `DCC_SetChannelName`
- `DCC_SetChannelTopic`
- `DCC_DeleteChannel`

Messages:

- `DCC_GetMessageId`
- `DCC_GetMessageContent`
- `DCC_DeleteMessage`
- `DCC_EditMessage`
- `DCC_CacheChannelMessage`
- `DCC_SetMessagePersistent`

Users:

- `DCC_FindUserByName`
- `DCC_FindUserById`
- `DCC_GetUserName`
- `DCC_GetUserId`

Guilds and roles:

- `DCC_FindGuildByName`
- `DCC_FindGuildById`
- `DCC_GetGuildMemberCount`
- `DCC_AddGuildMemberRole`
- `DCC_RemoveGuildMemberRole`
- `DCC_CreateGuildRole`
- `DCC_DeleteGuildRole`

Bot:

- `DCC_GetBotPresenceStatus`
- `DCC_SetBotPresenceStatus`
- `DCC_SetBotActivity`
- `DCC_SetBotNickname`
- `DCC_SendUserMessage`
- `DCC_SendUserEmbedMessage`

Embeds:

- `DCC_CreateEmbed`
- `DCC_DeleteEmbed`
- `DCC_SendChannelEmbedMessage`
- `DCC_AddEmbedField`
- `DCC_SetEmbedTitle`
- `DCC_SetEmbedDescription`
- `DCC_SetEmbedColor`

Commands and interactions:

- `DCC_CreateCommand`
- `DCC_DeleteCommand`
- `DCC_GetInteractionContent`
- `DCC_SendInteractionMessage`
- `DCC_SendInteractionEmbed`

## Callbacks

The include declares callbacks for:

- channel create/update/delete
- message create/delete/reaction
- user update
- guild create/update/delete
- guild member add/update/voice update/remove
- guild role create/update/delete

Example callback:

```pawn
public DCC_OnMessageCreate(DCC_Message:message)
{
    new content[144];
    DCC_GetMessageContent(message, content);
    return 1;
}
```
