Locutus can send recruitment messages. This does NOT require login/username/password. 
Messages will only be sent if you have an active nation in a leadership position.
Alliances with 9 or less members (non inactive) will also require an online nation on discord with the INTERNAL_AFFAIRS role


# Set an `INTERNAL_AFFAIRS` role

`/role setalias locutusrole: INTERNAL_AFFAIRS discordrole: @discordRole`

# Setup a recruitment message

First ensure you have your alliance and api key set

| :books:  Your alliance id |
|-|

<details><summary><bold><kbd>/settings_default registeralliance</kbd><br></bold></summary>Your alliance id

**Arguments:**

`<alliances>` - [Set<DBAlliance>](https://t.ly/maKT#setdballiance)

> A comma separated list of alliances

</details>

| :books:  API key found at the bottom of: <https://politicsandwar.com/account/>... |
|-|

<details><summary><bold><kbd>/settings_default registerapikey</kbd><br></bold></summary>API key found at the bottom of: <https://politicsandwar.com/account/>
Be sure to enable all access you wish the bot to have, and have a sufficient position in-game (e.g. leader)
Needed for alliance functions and information access, such as calculating resource dispersal, sending mail
![Api Key Example](https://cdn.discordapp.com/attachments/672310912090243092/1143703860481904691/AAAetVInX_AQsRH_PbhSwx7dANRzZ31ykmtLfBdS0-paNiZN1xt36VWmClVeuhc4FwlpP7gaeNGk_jrfV24mgYUyz3AxTPY6ljLZZKGn1YkE_6vbRztKs512.png)

**Arguments:**

`<apiKeys>` - [List<String>[TextArea]](https://t.ly/maKT#liststringtextarea)

> Multiple words or text separated by spaces
> Use quotes for multi-word arguments

</details>

Then set the message subject, content, and output channel

| :books:  The recruit message subject... |
|-|

<details><summary><bold><kbd>/settings_recruit recruit_message_subject</kbd><br></bold></summary>The recruit message subject
Must also set </settings_recruit recruit_message_content:1104571317719670892>

**Arguments:**

`<value>` - [String](https://t.ly/maKT#string)

> A single line of text

</details>

| :books:  The recruit message body... |
|-|

<details><summary><bold><kbd>/settings_recruit recruit_message_content</kbd><br></bold></summary>The recruit message body
Must also set </settings_recruit recruit_message_output:1104571317719670892>

**Arguments:**

`<message>` - [String](https://t.ly/maKT#string)

> A single line of text

</details>

| :books:  The #channel to receive recruitment message output |
|-|

<details><summary><bold><kbd>/settings_recruit recruit_message_output</kbd><br></bold></summary>The #channel to receive recruitment message output

**Arguments:**

`<channel>` - [MessageChannel](https://t.ly/maKT#messagechannel)

> A discord channel name or mention

</details>

Optional:

| :books:  The amount of time to delay recruitment messages by |
|-|

<details><summary><bold><kbd>/settings_recruit recruit_message_delay</kbd><br></bold></summary>The amount of time to delay recruitment messages by

**Arguments:**

`<timediff>` - [Long[Timediff]](https://t.ly/maKT#longtimediff)

> A time difference or unix timestamp which will resolve as a difference relative to the current date

</details>

# Send a test message

| :books:  Test your alliance recruitment message by sending it to the bot creator's nation |
|-|

<details><summary><bold><kbd>/mail recruit</kbd><br></bold></summary>Test your alliance recruitment message by sending it to the bot creator's nation

`This command has no arguments`

</details>

# Other recruitment strategies
- Members inviting their friends to the game
- Talking to and meeting people in game Discords
- Advertising on other Discord servers, such as news servers
- Using the in-game advertisements <https://politicsandwar.com/donate/advertisement/>