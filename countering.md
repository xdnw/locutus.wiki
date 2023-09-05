# Find a member in range of an enemy

Using the enemies nation link

| :books:  Get a list of nations to counter an enemy... |
|-|

<details><summary><bold><kbd>/war counter nation</kbd><br></bold></summary><p>Get a list of nations to counter an enemy<br>Add <code>-o</code> to ignore nations with 5 offensive slots<br>Add <code>-w</code> to filter out weak attackers<br>Add <code>-a</code> to only list active nations (past hour)</p><p><strong>Arguments:</strong></p><p><code>&lt;target&gt;</code> - <a href="https://t.ly/maKT#dbnation">DBNation</a></p><blockquote>nation id, name or url<br></blockquote><p><code>[counterWith]</code> - <a href="https://t.ly/maKT#setdbnation">Set</a></p><blockquote>Nations to counter with<br>Default: This guild&apos;s alliance nations<br>(A comma separated list of nations, alliances and filters)<br></blockquote><p><code>[-o allowAttackersWithMaxOffensives]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><blockquote>Show counters from nations at max offensive wars<br>i.e. They can counter when they finish a war<br></blockquote><p><code>[-w filterWeak]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><blockquote>Remove countering nations weaker than the enemy<br></blockquote><p><code>[-a onlyActive]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><blockquote>Remove countering nations that are inactive (2 days)<br></blockquote><p><code>[-d requireDiscord]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><blockquote>Remove countering nations NOT registered with Locutus<br></blockquote><p><code>[-p ping]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><blockquote>Include the discord mention of countering nations<br></blockquote><p><code>[-s allowSameAlliance]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><blockquote>Include counters from the same alliance as the defender<br></blockquote>

---

</details>

Using the war url

| :books:  Get a list of nations to counter a war... |
|-|

<details><summary><bold><kbd>/war counter url</kbd><br></bold></summary><p>Get a list of nations to counter a war<br>Add <code>-o</code> to ignore nations with 5 offensive slots<br>Add <code>-w</code> to filter out weak attackers<br>Add <code>-a</code> to only list active nations (past hour)</p><p><strong>Arguments:</strong></p><p><code>&lt;war&gt;</code> - <a href="https://t.ly/maKT#dbwar">DBWar</a></p><blockquote>A war id or url<br></blockquote><p><code>[counterWith]</code> - <a href="https://t.ly/maKT#setdbnation">Set</a></p><blockquote>Nations to counter with<br>Default: This guild&apos;s alliance nations<br>(A comma separated list of nations, alliances and filters)<br></blockquote><p><code>[-o allowAttackersWithMaxOffensives]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><blockquote>Show counters from nations at max offensive wars<br>i.e. They can counter when they finish a war<br></blockquote><p><code>[-w filterWeak]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><blockquote>Remove countering nations weaker than the enemy<br></blockquote><p><code>[-a onlyActive]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><blockquote>Remove countering nations that are inactive (2 days)<br></blockquote><p><code>[-d requireDiscord]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><blockquote>Remove countering nations NOT registered with Locutus<br></blockquote><p><code>[-p ping]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><blockquote>Include the discord mention of countering nations<br></blockquote><p><code>[-s allowSameAlliance]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><blockquote>Include counters from the same alliance as the defender<br></blockquote>

---

</details>

# Create a sheet of uncountered enemies

| :books:  Generate a sheet with a list of nations attacking `allies`... |
|-|

<details><summary><bold><kbd>/war counter sheet</kbd><br></bold></summary><p>Generate a sheet with a list of nations attacking <code>allies</code><br>(Defaults to those attacking allies)<br>Please still check the war history in case it is not valid to counter (and add a note to the note column indicating such)<br>Add <code>-a</code> to filter out applicants<br>Add <code>-i</code> to filter out inactive members<br>Add <code>-e</code> to include enemies not attacking</p><p><strong>Arguments:</strong></p><p><code>[enemyFilter]</code> - <a href="https://t.ly/maKT#setdbnation">Set</a></p><blockquote>Only include these attackers<br>(A comma separated list of nations, alliances and filters)<br></blockquote><p><code>[allies]</code> - <a href="https://t.ly/maKT#setdballiance">Set</a></p><blockquote>Show attackers against these alliances<br>(A comma separated list of alliances)<br></blockquote><p><code>[-a excludeApplicants]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><blockquote>Exclude applicants<br></blockquote><p><code>[-i excludeInactives]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><blockquote>Exclude inactive nations (3.4 days)<br></blockquote><p><code>[-e includeAllEnemies]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><blockquote>Include enemies not attacking<br></blockquote><p><code>[-s sheetUrl]</code> - <a href="https://t.ly/maKT#string">String</a></p><blockquote>A single line of text<br></blockquote>

---

</details>

# Create a war room

| :books:  Create a war room... |
|-|

<details><summary><bold><kbd>/war room create</kbd><br></bold></summary><p>Create a war room<br>Add <code>-p</code> to ping users that are added<br>Add <code>-a</code> to skip adding users<br>Add <code>-f</code> to force create channels (if checks fail)<br>Add <code>-m</code> to send standard counter messages</p><p><strong>Arguments:</strong></p><p><code>&lt;enemy&gt;</code> - <a href="https://t.ly/maKT#dbnation">DBNation</a></p><blockquote>nation id, name or url<br></blockquote><p><code>&lt;attackers&gt;</code> - <a href="https://t.ly/maKT#setdbnation">Set</a></p><blockquote>Nations to counter with<br>Default: This guild&apos;s alliance nations<br>(A comma separated list of nations, alliances and filters)<br></blockquote><p><code>[max=3]</code> - <a href="https://t.ly/maKT#int">int</a></p><blockquote>Max number of nations to counter with<br>(A whole number)<br></blockquote><p><code>[-f force]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><p><code>[-w excludeWeakAttackers]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><blockquote>Remove countering nations weaker than the enemy<br></blockquote><p><code>[-d requireDiscord]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><blockquote>Remove countering nations NOT registered with Locutus<br></blockquote><p><code>[-o allowAttackersWithMaxOffensives]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><blockquote>Show counters from nations at max offensive wars<br>i.e. They can counter when they finish a war<br></blockquote><p><code>[-p pingMembers]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><blockquote>Ping the countering nations on discord<br></blockquote><p><code>[-a skipAddMembers]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><blockquote>Do not add countering nations to a war room for the enemy<br></blockquote><p><code>[-m sendMail]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><blockquote>Send counter message ingame to the nations countering<br></blockquote>

---

</details>

# Auto find counters and create war rooms

| :books:  Auto generate counters... |
|-|

<details><summary><bold><kbd>/war counter auto</kbd><br></bold></summary><p>Auto generate counters<br>Add <code>-p</code> to ping users that are added<br>Add <code>-a</code> to skip adding users<br>Add <code>-m</code> to send standard counter messages</p><p><strong>Arguments:</strong></p><p><code>&lt;enemy&gt;</code> - <a href="https://t.ly/maKT#dbnation">DBNation</a></p><blockquote>nation id, name or url<br></blockquote><p><code>[attackers]</code> - <a href="https://t.ly/maKT#setdbnation">Set</a></p><blockquote>Nations to counter with<br>Default: This guild&apos;s alliance nations<br>(A comma separated list of nations, alliances and filters)<br></blockquote><p><code>[max=3]</code> - <a href="https://t.ly/maKT#int">int</a></p><blockquote>Max number of nations to counter with<br>(A whole number)<br></blockquote><p><code>[-p pingMembers]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><blockquote>Ping the countering nations on discord<br></blockquote><p><code>[-a skipAddMembers]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><blockquote>Do not add countering nations to a war room for the enemy<br></blockquote><p><code>[-m sendMail]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><blockquote>Send counter message ingame to the nations countering<br></blockquote>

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