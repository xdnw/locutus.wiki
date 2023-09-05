Post a card to a channel, and optionally ping members or gov when a member is blockaded or unblockaded

# Set the blockade alert channels

| :books:  The #channel to receive alerts for blockades |
|-|

<details><summary><bold><kbd>/settings_war_alerts blockaded_alerts</kbd><br></bold></summary><p>The #channel to receive alerts for blockades</p><p><strong>Arguments:</strong></p><p><code>&lt;channel&gt;</code> - <a href="https://t.ly/maKT#messagechannel">MessageChannel</a></p><blockquote>A discord channel name or mention<br></blockquote>

---

</details>

| :books:  The #channel to receive alerts for unblockades |
|-|

<details><summary><bold><kbd>/settings_war_alerts unblockaded_alerts</kbd><br></bold></summary><p>The #channel to receive alerts for unblockades</p><p><strong>Arguments:</strong></p><p><code>&lt;channel&gt;</code> - <a href="https://t.ly/maKT#messagechannel">MessageChannel</a></p><blockquote>A discord channel name or mention<br></blockquote>

---

</details>

# Blockade Roles

Link the blockade alert roles to a discord role (e.g. your member role)

Gets a ping when you are unblockaded: `/role setalias locutusrole: UNBLOCKADED_ALERT discordrole: `

Gets a ping when you are blockaded: `/role setalias locutusrole: BLOCKADED_ALERT discordrole: `

Pings this role when any member is fully unblockaded: `/role setalias locutusrole: UNBLOCKADED_GOV_ROLE_ALERT discordrole: `

Pings this role when any member is fully unblockaded and has an escrow balance: `/role setalias locutusrole: ESCROW_GOV_ALERT discordrole: `

# Member unblockade requests

| :books:  The #channel to receive alerts for unblockade requests |
|-|

<details><summary><bold><kbd>/settings_war_alerts unblockade_requests</kbd><br></bold></summary><p>The #channel to receive alerts for unblockade requests</p><p><strong>Arguments:</strong></p><p><code>&lt;channel&gt;</code> - <a href="https://t.ly/maKT#messagechannel">MessageChannel</a></p><blockquote>A discord channel name or mention<br></blockquote>

---

</details>

| :books:  Request your blockade be broken within a specific timeframe... |
|-|

<details><summary><bold><kbd>/war blockade request</kbd><br></bold></summary><p>Request your blockade be broken within a specific timeframe<br>e.g. <code>/war blockade request diff:4day note:i am low on warchest</code></p><p><strong>Arguments:</strong></p><p><code>&lt;diff&gt;</code> - <a href="https://t.ly/maKT#longtimediff">long[Timediff]</a></p><blockquote>A time difference or unix timestamp which will resolve as a difference relative to the current date<br></blockquote><p><code>&lt;note&gt;</code> - <a href="https://t.ly/maKT#stringtextarea">String[TextArea]</a></p><blockquote>A single line of text<br></blockquote><p><code>[-f force]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p>

---

</details>

| :books:  Cancel your requests to have your blockades broken |
|-|

<details><summary><bold><kbd>/war blockade cancelrequest</kbd><br></bold></summary><p>Cancel your requests to have your blockades broken</p><p><code>This command has no arguments</code></p>

---

</details>

| :books:  Blockader Target & Requests discord embed template |
|-|

<details><summary><bold><kbd>/embed template unblockade_requests</kbd><br></bold></summary><p>Blockader Target &amp; Requests discord embed template</p><p><strong>Arguments:</strong></p><p><code>[outputChannel]</code> - <a href="https://t.ly/maKT#messagechannel">MessageChannel</a></p><blockquote>A discord channel name or mention<br></blockquote>

---

</details>

# Target finder enemies blockading allies

| :books:  Find nations blockading your allies... |
|-|

<details><summary><bold><kbd>/war find unblockade</kbd><br></bold></summary><p>Find nations blockading your allies<br>Allies with requests to have their blockade lifted are prioritized</p><p><strong>Arguments:</strong></p><p><code>[allies]</code> - <a href="https://t.ly/maKT#setdbnation">Set</a></p><blockquote>The nations to check for blockades<br>(A comma separated list of nations, alliances and filters)<br></blockquote><p><code>[targets=*]</code> - <a href="https://t.ly/maKT#setdbnation">Set</a></p><blockquote>The list of enemies to check blockading<br>Defaults to all nations<br>(A comma separated list of nations, alliances and filters)<br></blockquote><p><code>[-s myShips]</code> - <a href="https://t.ly/maKT#integer">Integer</a></p><blockquote>The number of ships used to break the blockade<br>Defaults to your current number of ships<br>(A whole number)<br></blockquote><p><code>[-r numResults=5]</code> - <a href="https://t.ly/maKT#integer">Integer</a></p><blockquote>A whole number<br></blockquote>

---

</details>

# See also

[Locutus/Wiki/Escrow](../wiki/escrow)