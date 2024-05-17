- War channels are for coordinating wars against a target or attacking enemy.
- One room is generated automatically by the bot per enemy (not per war).
- Sort into categories based on enemy city count (`warcat-c1-10`)
- Create rooms manually for a counter, or from a blitz sheet
- Messages mentioning the bot are shared with war rooms in allies' servers.
- War rooms close automatically when the war ends

# Known limitations

War rooms are only for registered alliances

Users must be registered with the bot: `/register nation: `

Guilds are limited to 500 channels

War rooms are only created if both attacker and defender are active members

# Enabling war rooms

Please ensure the can manage channels and create categories. 

If you would like to restrict bot permissions, you may manually create the warroom categories, and give the bot permission to manage only those categories.

`/settings_war_room enable_war_rooms enabled: true`

# Using a war server

Have war rooms in another server you are admin in (e.g. a milcom or coalition server)

Multiple servers can share the same war server

1. Disable war rooms in your main server: `/settings_war_room enable_war_rooms enabled: false`

2. Copy the guild id of the war server ([How To Obtain Guild Id](https://support.discord.com/hc/en-us/articles/206346498-Where-can-I-find-my-User-Server-Message-ID-))

3. In your main server, set the war server:

| :books:  The guild to defer war rooms to |
|-|

<details><summary><bold><kbd>/settings_war_room war_server</kbd><br></bold></summary><p>The guild to defer war rooms to</p><p><strong>Arguments:</strong></p><p><code>&lt;guild&gt;</code> - [Guild](arguments#guild)<br>A discord guild id. See: </p>

---

</details>

4. Enable war rooms in the war server: `/settings_war_room enable_war_rooms enabled: true`

Set the `ALLIES` coalition in your war server: [Locutus/Wiki/coalitions](../wiki/coalitions)

# Creating a war room

It is recommended to create a test war room to ensure it is setup properly

| :books:  Create a war room... |
|-|

<details><summary><bold><kbd>/war room create</kbd><br></bold></summary><p>Create a war room<br>Add <code>-p</code> to ping users that are added<br>Add <code>-a</code> to skip adding users<br>Add <code>-f</code> to force create channels (if checks fail)<br>Add <code>-m</code> to send standard counter messages</p><p><strong>Arguments:</strong></p><p><code>&lt;enemy&gt;</code> - [DBNation](arguments#dbnation)<br>nation id, name or url<br><code>&lt;attackers&gt;</code> - [Set](arguments#setdbnation)<br>Nations to counter with<br>Default: This guild&apos;s alliance nations<br>(A comma separated list of nations, alliances and filters)<br><code>[max=3]</code> - [int](arguments#int)<br>Max number of nations to counter with<br>(A whole number)<br><code>[-f force]</code> - [boolean](arguments#boolean)<br><code>[-w excludeWeakAttackers]</code> - [boolean](arguments#boolean)<br>Remove countering nations weaker than the enemy<br><code>[-d requireDiscord]</code> - [boolean](arguments#boolean)<br>Remove countering nations NOT registered with Locutus<br><code>[-o allowAttackersWithMaxOffensives]</code> - [boolean](arguments#boolean)<br>Show counters from nations at max offensive wars<br>i.e. They can counter when they finish a war<br><code>[-p pingMembers]</code> - [boolean](arguments#boolean)<br>Ping the countering nations on discord<br><code>[-a skipAddMembers]</code> - [boolean](arguments#boolean)<br>Do not add countering nations to a war room for the enemy<br><code>[-m sendMail]</code> - [boolean](arguments#boolean)<br>Send counter message ingame to the nations countering</p>

---

</details>

e.g.

`/war room create enemy: Borg attackers: @User pingmembers: True sendmail: True`

See: [Locutus/Wiki/counters](../wiki/counters) for finding, or auto assigning counters

# Category sorting

All categories must start with `warcat` and then optionally have a city range (e.g. `warcat-c1-10`)

Overlapping ranges are not supported

Categories are assigned based on *enemy* city count

`/war room sort`

To manually set the category:

| :books:  Run this command in a war room to assign it to a category... |
|-|

<details><summary><bold><kbd>/war room setcategory</kbd><br></bold></summary><p>Run this command in a war room to assign it to a category<br><code>/war room setcategory category:raid</code></p><p><strong>Arguments:</strong></p><p><code>&lt;category&gt;</code> - [Category](arguments#category)<br>The category to move this channel to<br>(A discord category name or mention)</p>

---

</details>

# Generating from blitz sheet

You must have a blitz sheet with columns `nation` (the target) and the attackers `att1`, `att2`, `att3`

See: [Locutus/Wiki/blitzes](../wiki/blitzes)

| :books:  Create war rooms from a blitz sheet |
|-|

<details><summary><bold><kbd>/war room from_sheet</kbd><br></bold></summary><p>Create war rooms from a blitz sheet</p><p><strong>Arguments:</strong></p><p><code>&lt;blitzSheet&gt;</code> - [SpreadSheet](arguments#spreadsheet)<br>A google spreadsheet id or url<br>For shorthand, use a comma when specifying the sheet tab e.g. <code>sheet:ID,TAB_NAME</code>For a url, append <code>#gid=1234</code> or <code>#tab=tabName</code> to specify the id of the tab to use<br><code>[customMessage]</code> - [String](arguments#string)<br>Custom message to send in each created war room<br>(A single line of text)<br><code>[-c addCounterMessage]</code> - [boolean](arguments#boolean)<br>If the default counter message should be sent<br><code>[-p ping]</code> - [boolean](arguments#boolean)<br>If the added member should be pinged in the channel<br><code>[-m addMember]</code> - [boolean](arguments#boolean)<br>If the member should be added to the war room<br><code>[-a allowedNations]</code> - [Set](arguments#setdbnation)<br>The nations from the blitz sheet to create war rooms for<br>Defaults to everyone<br>(A comma separated list of nations, alliances and filters)<br><code>[-h headerRow]</code> - [Integer](arguments#integer)<br>The row the blitz sheet header is one<br>Defaults to first row<br>(A whole number)<br><code>[-l useLeader]</code> - [boolean](arguments#boolean)<br>Parse nation leader instead of nation name<br><code>[-f force]</code> - [boolean](arguments#boolean)</p>

---

</details>

# War room pins

War rooms have an updating pin of the current war info

Use the war pin command to update the current one

| :books:  Update the pin in the current war room channel |
|-|

<details><summary><bold><kbd>/war room pin</kbd><br></bold></summary><p>Update the pin in the current war room channel</p><p><code>This command has no arguments</code></p>

---

</details>

Or use the war info command

| :books:  Show war info for a nation |
|-|

<details><summary><bold><kbd>/war info</kbd><br></bold></summary><p>Show war info for a nation</p><p><strong>Arguments:</strong></p><p><code>&lt;nation&gt;</code> - [DBNation](arguments#dbnation)<br>nation id, name or url</p>

---

</details>

# Manually closing war rooms

War rooms are automatically closed if all attackers, or the enemy is inactive, or if those wars are concluded

Manually close a rooom by deleting it, or using the command

| :books:  Close a war room, interview or embassy discord channel |
|-|

<details><summary><bold><kbd>/channel close current</kbd><br></bold></summary><p>Close a war room, interview or embassy discord channel</p><p><strong>Arguments:</strong></p><p><code>[-f forceDelete]</code> - [boolean](arguments#boolean)</p>

---

</details>

Note: The channel close command can only close war rooms and interviews

# Creating a sheet of war rooms

`/war counter sheet includeallenemies: True`

| :books:  Generate a sheet with a list of nations attacking `allies`... |
|-|

<details><summary><bold><kbd>/war counter sheet</kbd><br></bold></summary><p>Generate a sheet with a list of nations attacking <code>allies</code><br>(Defaults to those attacking allies)<br>Please still check the war history in case it is not valid to counter (and add a note to the note column indicating such)<br>Add <code>-a</code> to filter out applicants<br>Add <code>-i</code> to filter out inactive members<br>Add <code>-e</code> to include enemies not attacking</p><p><strong>Arguments:</strong></p><p><code>[enemyFilter]</code> - [Set](arguments#setdbnation)<br>Only include these attackers<br>(A comma separated list of nations, alliances and filters)<br><code>[allies]</code> - [Set](arguments#setdballiance)<br>Show attackers against these alliances<br>(A comma separated list of alliances)<br><code>[-a excludeApplicants]</code> - [boolean](arguments#boolean)<br>Exclude applicants<br><code>[-i excludeInactives]</code> - [boolean](arguments#boolean)<br>Exclude inactive nations (3.4 days)<br><code>[-e includeAllEnemies]</code> - [boolean](arguments#boolean)<br>Include enemies not attacking<br><code>[-s sheetUrl]</code> - [String](arguments#string)<br>A single line of text</p>

---

</details>

# Force update/delete war rooms

| :books:  Sync and debug war rooms |
|-|

<details><summary><bold><kbd>/admin sync warrooms</kbd><br></bold></summary><p>Sync and debug war rooms</p><p><strong>Arguments:</strong></p><p><code>[-f force]</code> - [boolean](arguments#boolean)</p>

---

</details>

| :books:  Delete planning war rooms with no participants |
|-|

<details><summary><bold><kbd>/war room delete_planning</kbd><br></bold></summary><p>Delete planning war rooms with no participants</p><p><code>This command has no arguments</code></p>

---

</details>

| :books:  Delete war rooms against the enemies specified |
|-|

<details><summary><bold><kbd>/war room delete_for_enemies</kbd><br></bold></summary><p>Delete war rooms against the enemies specified</p><p><strong>Arguments:</strong></p><p><code>&lt;enemy_rooms&gt;</code> - [Set](arguments#setdbnation)<br>A comma separated list of nations, alliances and filters</p>

---

</details>