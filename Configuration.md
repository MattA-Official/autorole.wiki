The following is a configuration file reference for the Autorole bot. You can create your own configuration in `config.yaml`. Everything in the configuration file is imported into an in-memory store when the bot runs, and the `/config` command can be used to alter settings while the bot is running.

## Table Of Contents

- [Global Settings](#global-settings)
  * [username - *optional*](#username----optional-)
  * [avatar - *optional*](#avatar----optional-)
  * [activity - *optional*](#activity----optional-)
  * [guild](#guild)
- [Permissions](#permissions)
  * [Admins](#admins)
  * [Moderators](#moderators)
- [Roles](#roles)

## Global Settings

These settings are applied to all instances

### username - *optional*

This is the bot username, this can only be changed twice per hour so pick something and stick with it.

```yaml
username: autorole bot
```

### avatar - *optional*

This is the bot's profile picture. This can be a URL or a local file path. The default is `./avatar.png` so you don't need to change this unless you have a different filename/extension for the avatar.

```yaml
avatar: ./avatar.png # Can also be a URL
```

### activity - *optional*

This is the status of the bot.

```yaml
activity:
    type: watching # One of: PLAYING, STREAMING, LISTENING, WATCHING, COMPETING
    message: member roles
    url: https://some.link/ # Can be to a Twitch or YouTube stream
```

### guild

Either a singular, or list of server IDs that the bot is running in.

```yaml
guild: 123456789012345678
# or
guild:
    - 123456789012345678
    - 876543210987654321
```

## Permissions

These denote the level of control over the bot.

### Admins

Can change all settings of the bot and manage choosable roles. This is a singular, or list of role/user IDs. All admins have moderator powers.

```yaml
permissions:
    admin: 123456789012345678
    # or
    admin: 
        - 123456789012345678
        - 876543210987654321
```

### Moderators

Can give/take choosable roles from members. This is a singular, or list of role/user IDs. They cannot manage roles or settings.

```yaml
permissions:
    moderator: 123456789012345678
    # or
    moderator: 
        - 123456789012345678
        - 876543210987654321
```

## Roles

> **TBD**