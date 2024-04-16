# Find a member in range of an enemy

Using the enemies nation link

| :books:  Get a list of nations to counter an enemy |
|-|

<details><summary><bold><kbd>/war counter nation</kbd><br></bold></summary><p>Get a list of nations to counter an enemy</p><p><strong>Arguments:</strong></p><p><code>&lt;target&gt;</code> - [DBNation](arguments#dbnation)<br>nation id, name or url<br>__Counter Options:__<br>&gt; <code>By default active alliance members with free war slots will be used</code><br>&gt; <code>[counterWith]</code> - [Set](arguments#setdbnation)<br>&gt; Nations to counter with<br>&gt; Default: This guild&apos;s alliance nations<br>&gt; (A comma separated list of nations, alliances and filters)<br><code>[-o allowMaxOffensives]</code> - [boolean](arguments#boolean)<br>Show counters from nations at max offensive wars<br>i.e. They can counter when they finish a war<br>&gt; <code>[-w filterWeak]</code> - [boolean](arguments#boolean)<br>&gt; Remove countering nations weaker than the enemy<br>&gt; <code>[-a onlyOnline]</code> - [boolean](arguments#boolean)<br>&gt; Remove countering nations that are inactive (2 days)<br>&gt; <code>[-d requireDiscord]</code> - [boolean](arguments#boolean)<br>&gt; Remove countering nations NOT registered with Locutus<br>&gt; <code>[-s allowSameAlliance]</code> - [boolean](arguments#boolean)<br>&gt; Don&apos;t filter out counters from the same alliance as the defender</p><p><code>[-i includeInactive]</code> - [boolean](arguments#boolean)<br><code>[-m includeNonMembers]</code> - [boolean](arguments#boolean)<br>__Display Info:__<br>&gt; <code>[-p ping]</code> - [boolean](arguments#boolean)<br>&gt; Include the discord mention of countering nations</p>

---

</details>

Using the war url

| :books:  Get a list of nations to counter a war... |
|-|

<details><summary><bold><kbd>/war counter url</kbd><br></bold></summary><p>Get a list of nations to counter a war<br>Add <code>-o</code> to ignore nations with 5 offensive slots<br>Add <code>-w</code> to filter out weak attackers<br>Add <code>-a</code> to only list active nations (past hour)</p><p><strong>Arguments:</strong></p><p><code>&lt;war&gt;</code> - [DBWar](arguments#dbwar)<br>A war id or url<br><code>[counterWith]</code> - [Set](arguments#setdbnation)<br>Nations to counter with<br>Default: This guild&apos;s alliance nations<br>(A comma separated list of nations, alliances and filters)<br><code>[-o allowAttackersWithMaxOffensives]</code> - [boolean](arguments#boolean)<br>Show counters from nations at max offensive wars<br>i.e. They can counter when they finish a war<br><code>[-w filterWeak]</code> - [boolean](arguments#boolean)<br>Remove countering nations weaker than the enemy<br><code>[-a onlyActive]</code> - [boolean](arguments#boolean)<br>Remove countering nations that are inactive (2 days)<br><code>[-d requireDiscord]</code> - [boolean](arguments#boolean)<br>Remove countering nations NOT registered with Locutus<br><code>[-s allowSameAlliance]</code> - [boolean](arguments#boolean)<br>Include counters from the same alliance as the defender<br><code>[-i includeInactive]</code> - [boolean](arguments#boolean)<br><code>[-m includeNonMembers]</code> - [boolean](arguments#boolean)<br><code>[-p ping]</code> - [boolean](arguments#boolean)<br>Include the discord mention of countering nations</p>

---

</details>

# Create a sheet of uncountered enemies

| :books:  Generate a sheet with a list of nations attacking `allies`... |
|-|

<details><summary><bold><kbd>/war counter sheet</kbd><br></bold></summary><p>Generate a sheet with a list of nations attacking <code>allies</code><br>(Defaults to those attacking allies)<br>Please still check the war history in case it is not valid to counter (and add a note to the note column indicating such)<br>Add <code>-a</code> to filter out applicants<br>Add <code>-i</code> to filter out inactive members<br>Add <code>-e</code> to include enemies not attacking</p><p><strong>Arguments:</strong></p><p><code>[enemyFilter]</code> - [Set](arguments#setdbnation)<br>Only include these attackers<br>(A comma separated list of nations, alliances and filters)<br><code>[allies]</code> - [Set](arguments#setdballiance)<br>Show attackers against these alliances<br>(A comma separated list of alliances)<br><code>[-a excludeApplicants]</code> - [boolean](arguments#boolean)<br>Exclude applicants<br><code>[-i excludeInactives]</code> - [boolean](arguments#boolean)<br>Exclude inactive nations (3.4 days)<br><code>[-e includeAllEnemies]</code> - [boolean](arguments#boolean)<br>Include enemies not attacking<br><code>[-s sheetUrl]</code> - [String](arguments#string)<br>A single line of text</p>

---

</details>

# Create a war room

| :books:  Create a war room... |
|-|

<details><summary><bold><kbd>/war room create</kbd><br></bold></summary><p>Create a war room<br>Add <code>-p</code> to ping users that are added<br>Add <code>-a</code> to skip adding users<br>Add <code>-f</code> to force create channels (if checks fail)<br>Add <code>-m</code> to send standard counter messages</p><p><strong>Arguments:</strong></p><p><code>&lt;enemy&gt;</code> - [DBNation](arguments#dbnation)<br>nation id, name or url<br><code>&lt;attackers&gt;</code> - [Set](arguments#setdbnation)<br>Nations to counter with<br>Default: This guild&apos;s alliance nations<br>(A comma separated list of nations, alliances and filters)<br><code>[max=3]</code> - [int](arguments#int)<br>Max number of nations to counter with<br>(A whole number)<br><code>[-f force]</code> - [boolean](arguments#boolean)<br><code>[-w excludeWeakAttackers]</code> - [boolean](arguments#boolean)<br>Remove countering nations weaker than the enemy<br><code>[-d requireDiscord]</code> - [boolean](arguments#boolean)<br>Remove countering nations NOT registered with Locutus<br><code>[-o allowAttackersWithMaxOffensives]</code> - [boolean](arguments#boolean)<br>Show counters from nations at max offensive wars<br>i.e. They can counter when they finish a war<br><code>[-p pingMembers]</code> - [boolean](arguments#boolean)<br>Ping the countering nations on discord<br><code>[-a skipAddMembers]</code> - [boolean](arguments#boolean)<br>Do not add countering nations to a war room for the enemy<br><code>[-m sendMail]</code> - [boolean](arguments#boolean)<br>Send counter message ingame to the nations countering</p>

---

</details>

# Auto find counters and create war rooms

| :books:  Auto generate counters... |
|-|

<details><summary><bold><kbd>/war counter auto</kbd><br></bold></summary><p>Auto generate counters<br>Add <code>-p</code> to ping users that are added<br>Add <code>-a</code> to skip adding users<br>Add <code>-m</code> to send standard counter messages</p><p><strong>Arguments:</strong></p><p><code>&lt;enemy&gt;</code> - [DBNation](arguments#dbnation)<br>nation id, name or url<br><code>[attackers]</code> - [Set](arguments#setdbnation)<br>Nations to counter with<br>Default: This guild&apos;s alliance nations<br>(A comma separated list of nations, alliances and filters)<br><code>[max=3]</code> - [int](arguments#int)<br>Max number of nations to counter with<br>(A whole number)<br><code>[-p pingMembers]</code> - [boolean](arguments#boolean)<br>Ping the countering nations on discord<br><code>[-a skipAddMembers]</code> - [boolean](arguments#boolean)<br>Do not add countering nations to a war room for the enemy<br><code>[-m sendMail]</code> - [boolean](arguments#boolean)<br>Send counter message ingame to the nations countering</p>

---

</details>

# General player tips for countering:
A counter is when an alliance declares a war on a nation for attacking one of its members/applicants. They are usually authorized counters for unprovoked attacks on members.

Unlike a raid, the goal of a counter isn't to profit, it's to get the enemy's military down to inhibit their ability to raid or damage our members. If you have spare MAP and they have low (or no) units, it is usually better to hold your attacks until they buy more military.

The alliance can cover costs for a counter

1.  Switch your mmr for the counter (e.g. mmr=5051 for a pirate with only soldiers, mmr=5551 for a militarized enemy)

2.  Use e.g. `/nation score nation: @user builtmmr: 5551` to see if you will be in war range if you buy military units now. If you will not be in range, you will want to buy those units AFTER you declare your war.

3.  If you think you might need resources for your counter (e.g. money, munitions, steel, aluminum, gasoline), withdraw your own funds, or ask in #grant-requests (it will be sent as a loan and what you spend will be reimbursed)

4.  Units can be purchased each day. It is therefore preferable to declare (along with the other people countering) just before day change, and buy your units then. Note: You can change your day change: <https://politicsandwar.com/account/>

5.  After declaring, use your war room to communicate with other people countering.

6.  After you finish the counter (win, lose or timeout), request reimbursement in #grant-requests by posting the war link

7.  When the conflict is over, you can sell some of your military and switch back to your peacetime mmr.

Tips:

-   Focus on taking down the units the enemy is strongest in. If the enemy has strong ground or air, take that down first.

-   If the enemy is weak and their military is not currently a threat, get a blockade up and sit on them

-   Don't airstrike infra, cash, waste fortifies, or double blockades, or unnecessarily suicide units