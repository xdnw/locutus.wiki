- Locutus can send recruitment messages.
- This does NOT require login/username/password. 
- Messages will only be sent if you have an active nation in a leadership position.
- Alliances with 9 or less members (non inactive) will also require an online nation on discord with the INTERNAL_AFFAIRS role


# Set an `INTERNAL_AFFAIRS` role

`/role setalias locutusrole: INTERNAL_AFFAIRS discordrole: @discordRole`

# Setup a recruitment message

- Messages will automatically send once configured.
- Disable by using`/settings delete key: RECRUIT_MESSAGE_OUTPUT`

1. First ensure you have your alliance and api key set

| :books:  Your alliance id |
|-|

<details><summary><bold><kbd>/settings_default registeralliance</kbd><br></bold></summary><p>Your alliance id</p><p><strong>Arguments:</strong></p><p><code>&lt;alliances&gt;</code> - <a href="arguments#setdballiance">Set<DBAlliance></a><br />A comma separated list of alliances</p>

---

</details>

| :books:  API key found at the bottom of: <https://politicsandwar.com/account/>... |
|-|

<details><summary><bold><kbd>/settings_default registerapikey</kbd><br></bold></summary><p>API key found at the bottom of: <a href="https://politicsandwar.com/account/"><a href="https://politicsandwar.com/account/">https://politicsandwar.com/account/</a></a><br />Be sure to enable all access you wish the bot to have, and have a sufficient position in-game (e.g. leader)<br />Needed for alliance functions and information access, such as calculating resource dispersal, sending mail<br /><img src="https://cdn.discordapp.com/attachments/672310912090243092/1143703860481904691/AAAetVInX_AQsRH_PbhSwx7dANRzZ31ykmtLfBdS0-paNiZN1xt36VWmClVeuhc4FwlpP7gaeNGk_jrfV24mgYUyz3AxTPY6ljLZZKGn1YkE_6vbRztKs512.png" alt="Api Key Example" /></p><p><strong>Arguments:</strong></p><p><code>&lt;apiKeys&gt;</code> - <a href="arguments#liststringtextarea">List<String>[TextArea]</a><br />Multiple words or text separated by spaces<br />Use quotes for multi-word arguments</p>

---

</details>

2. Then set the message subject, content, and output channel

| :books:  The recruit message subject... |
|-|

<details><summary><bold><kbd>/settings_recruit recruit_message_subject</kbd><br></bold></summary><p>The recruit message subject<br />Must also set &lt;/settings_recruit recruit_message_content:1312526586947436609&gt;</p><p><strong>Arguments:</strong></p><p><code>&lt;value&gt;</code> - <a href="arguments#string">String</a><br />A single line of text</p>

---

</details>

| :books:  The recruit message body... |
|-|

<details><summary><bold><kbd>/settings_recruit recruit_message_content</kbd><br></bold></summary><p>The recruit message body<br />Must also set &lt;/settings_recruit recruit_message_output:1312526586947436609&gt;</p><p><strong>Arguments:</strong></p><p><code>&lt;message&gt;</code> - <a href="arguments#string">String</a><br />A single line of text</p>

---

</details>

| :books:  The #channel to receive recruitment message output |
|-|

<details><summary><bold><kbd>/settings_recruit recruit_message_output</kbd><br></bold></summary><p>The #channel to receive recruitment message output</p><p><strong>Arguments:</strong></p><p><code>&lt;channel&gt;</code> - <a href="arguments#messagechannel">MessageChannel</a><br />A discord channel name or mention</p>

---

</details>

Optional:

| :books:  The amount of time to delay recruitment messages by |
|-|

<details><summary><bold><kbd>/settings_recruit recruit_message_delay</kbd><br></bold></summary><p>The amount of time to delay recruitment messages by</p><p><strong>Arguments:</strong></p><p><code>&lt;timediff&gt;</code> - <a href="arguments#longtimediff">Long[Timediff]</a><br />A time difference or unix timestamp which will resolve as a difference relative to the current date</p>

---

</details>

# Send a test message

| :books:  Test your alliance recruitment message by sending it to the bot creator's nation |
|-|

<details><summary><bold><kbd>/mail recruit</kbd><br></bold></summary><p>Test your alliance recruitment message by sending it to the bot creator's nation</p><p><code>This command has no arguments</code></p>

---

</details>

# Configure a message to send new applicants

| :books:  If new applicants are sent an ingame mail with instructions on how to join the discord |
|-|

<details><summary><bold><kbd>/settings_recruit mail_new_applicants</kbd><br></bold></summary><p>If new applicants are sent an ingame mail with instructions on how to join the discord</p><p><strong>Arguments:</strong></p><p><code>&lt;enabled&gt;</code> - <a href="arguments#boolean">boolean</a></p>

---

</details>

| :books:  The message to send to new applicants via in-game mail.... |
|-|

<details><summary><bold><kbd>/settings_recruit mail_new_applicants_text</kbd><br></bold></summary><p>The message to send to new applicants via in-game mail.<br />Supports nation placeholders, see: <a href="https://github.com/xdnw/locutus/wiki/nation_placeholders"><a href="https://github.com/xdnw/locutus/wiki/nation_placeholders">https://github.com/xdnw/locutus/wiki/nation_placeholders</a></a></p><p><strong>Arguments:</strong></p><p><code>&lt;message&gt;</code> - <a href="arguments#string">String</a><br />A single line of text</p>

---

</details>

# Other recruitment strategies
- Members inviting their friends to the game
- Talking to and meeting people in game Discords
- Advertising on other Discord servers, such as news servers
- Using the in-game advertisements <https://politicsandwar.com/donate/advertisement/>