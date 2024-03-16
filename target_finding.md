# Prerequisites

Set the `ENEMIES` coalition. See: [Locutus/Wiki/coalitions](../wiki/coalitions)

# Target commands

# Target embeds

| :books:  High infra targets where you are losing... |
|-|

<details><summary><bold><kbd>/embed template guerilla</kbd><br></bold></summary><p>High infra targets where you are losing<br>To find contestable range, see: strengthTierGraph</p><p><strong>Arguments:</strong></p><p><code>[outputChannel]</code> - [MessageChannel](arguments#messagechannel)</p><blockquote>A discord channel name or mention<br></blockquote>

---

</details>

| :books:  Enemy war targets where a score range is not contestable... |
|-|

<details><summary><bold><kbd>/embed template war_contested_range</kbd><br></bold></summary><p>Enemy war targets where a score range is not contestable<br>To find contestable range, see: strengthTierGraph</p><p><strong>Arguments:</strong></p><p><code>&lt;greaterOrLess&gt;</code> - [Operation](arguments#operation)</p><blockquote>If the cutoff is greater or less than the score<br>(Math comparison operation)<br></blockquote><p><code>&lt;score&gt;</code> - [double](arguments#double)</p><blockquote>The score at which the conflict is not contestable<br>(A decimal number)<br></blockquote><p><code>[outputChannel]</code> - [MessageChannel](arguments#messagechannel)</p><blockquote>A discord channel name or mention<br></blockquote><p><code>[-d resultsInDm]</code> - [boolean](arguments#boolean)</p>

---

</details>

| :books:  Enemy war targets when you are winning... |
|-|

<details><summary><bold><kbd>/embed template war_winning</kbd><br></bold></summary><p>Enemy war targets when you are winning<br>Prioritizes down declares<br>To find contestable range, see: strengthTierGraph</p><p><strong>Arguments:</strong></p><p><code>[outputChannel]</code> - [MessageChannel](arguments#messagechannel)</p><blockquote>A discord channel name or mention<br></blockquote><p><code>[-d resultsInDm]</code> - [boolean](arguments#boolean)</p>

---

</details>

| :books:  Makes a raid panel, which is a discord embed with buttons for different options for finding raid targets |
|-|

<details><summary><bold><kbd>/embed template raid</kbd><br></bold></summary><p>Makes a raid panel, which is a discord embed with buttons for different options for finding raid targets</p><p><strong>Arguments:</strong></p><p><code>[outputChannel]</code> - [MessageChannel](arguments#messagechannel)</p><blockquote>A discord channel name or mention<br></blockquote>

---

</details>

| :books:  Generates sheets for a coalition war:- All enemies... |
|-|

<details><summary><bold><kbd>/embed template ally_enemy_sheets</kbd><br></bold></summary><p>Generates sheets for a coalition war:- All enemies<br>- Priority enemies<br>- All allies<br>- Underutilized allies</p><p><strong>Arguments:</strong></p><p><code>[outputChannel]</code> - [MessageChannel](arguments#messagechannel)</p><blockquote>A discord channel name or mention<br></blockquote><p><code>[allEnemiesSheet]</code> - [SpreadSheet](arguments#spreadsheet)</p><blockquote>A google spreadsheet id or url<br>For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use<br></blockquote><p><code>[priorityEnemiesSheet]</code> - [SpreadSheet](arguments#spreadsheet)</p><p><code>[allAlliesSheet]</code> - [SpreadSheet](arguments#spreadsheet)</p><p><code>[underutilizedAlliesSheet]</code> - [SpreadSheet](arguments#spreadsheet)</p>

---

</details>

[Locutus/Wiki/embeds](../wiki/embeds)

# See also

[Locutus/Wiki/espionage](../wiki/espionage)

[Locutus/Wiki/war_alerts](../wiki/war_alerts)

[Locutus/Wiki/blitzes](../wiki/blitzes)