## Placeholder Syntax

 - `<arg>` - A required parameter

 - `[arg]` - An optional parameter

 - `<arg1|arg2>` - Multiple parameters options

 - `<arg=value>` - Default or suggested value

 - `[-f flag]` - A optional command argument flag


## Example discord usage

For placeholders `{getLand}`

For filters `#getLand>30`

Use round brackets for arguments `#myFunction(123)`

---

# Placeholders

---


## \#getAgeMs
`This command is public`

Get user age in milliseconds

`This command has no arguments`


---

## \#getAvatarUrl
`This command is public`

Get user avatar url

`This command has no arguments`


---

## \#getColor
`This command is public`

Get user color

`This command has no arguments`


---

## \#getColorRaw
`This command is public`

Get user color raw

`This command has no arguments`


---

## \#getCreatedMs
`This command is public`

Get user date ceated in milliseconds

`This command has no arguments`


---

## \#getEffectiveAvatarUrl
`This command is public`

Get user effective avatar url

`This command has no arguments`


---

## \#getEffectiveName
`This command is public`

Get user effective name

`This command has no arguments`


---

## \#getMention
`This command is public`

Get user mention

`This command has no arguments`


---

## \#getNickname
`This command is public`

Get user nickname

`This command has no arguments`


---

## \#getOnlineStatus
`This command is public`

Get user online status

`This command has no arguments`


---

## \#getServerAgeMs
`This command is public`

Get time since user join in milliseconds

`This command has no arguments`


---

## \#getTimeJoinedMs
`This command is public`

Get user time joined in milliseconds

`This command has no arguments`


---

## \#getUrl
`This command is public`

Get user url

`This command has no arguments`


---

## \#getUserId
`This command is public`

Discord user id

`This command has no arguments`


---

## \#getUserName
`This command is public`

Discord user name

`This command has no arguments`


---

## \#hasAccess
`This command is public`

If this member has access to a channel

**Arguments:**

`<channel>` - [TextChannel](https://t.ly/maKT#textchannel)

> A discord guild channel name or mention


---

## \#hasAllRoles
`This command is public`

If this member has all roles

**Arguments:**

`<roles>` - [Set&lt;Role&gt;](https://t.ly/maKT#setrole)

> A comma separated list of discord role names or mentions


---

## \#hasAnyRoles
`This command is public`

If this member has any roles

**Arguments:**

`<roles>` - [Set&lt;Role&gt;](https://t.ly/maKT#setrole)

> A comma separated list of discord role names or mentions


---

## \#hasPermission
`This command is public`

If this member has a permission

**Arguments:**

`<permission>` - [Permission](https://t.ly/maKT#permission)

> A discord role permission


---

## \#hasPermissionChannel
`This command is public`

If this member has a permission in a channel

**Arguments:**

`<channel>` - [TextChannel](https://t.ly/maKT#textchannel)

> A discord guild channel name or mention

`<permission>` - [Permission](https://t.ly/maKT#permission)

> A discord role permission


---

## \#hasRole
`This command is public`

If this member has a role

**Arguments:**

`<role>` - [Role](https://t.ly/maKT#role)

> A discord role name or mention


---

## \#matches
`This command is public`

Matches a nation filter
If no nation is found, returns false

**Arguments:**

`<filter>` - [NationFilter](https://t.ly/maKT#nationfilter)

> A comma separated list of filters (can include nations and alliances)


---