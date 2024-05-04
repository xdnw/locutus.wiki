Live at: <https://wars.locutus.link/>


Browse featured Alliance Vs Alliance conflicts and statistics
For fine grained war stats, please use other bot commands


# Listing conflicts

<details><summary><bold><kbd>/conflict list</kbd><br></bold></summary><p><code>No description provided</code></p><p><strong>Arguments:</strong></p><p><code>[-i includeInactive]</code> - [boolean](arguments#boolean)</p>

---

</details>

# Viewing conflict attributes on discord

TODO

# Site Administration

!! ONLY AVAILABLE TO SITE MODERATORS !!

Note: Conflicts created within the bot are NOT automatically pushed to the site, see below for instructions

## Importing conflicts

TODO: Instructions for wiki/ctowned importing

<details><summary><bold><kbd>/conflict clone</kbd><br></bold></summary><p><code>No description provided</code></p><p><strong>Arguments:</strong></p><p><code>[-c ctowned]</code> - [boolean](arguments#boolean)<br><code>[-g graphData]</code> - [Set](arguments#setconflict)<br>The name of a stored conflict between two coalitions<br><code>[-a allianceNames]</code> - [boolean](arguments#boolean)<br><code>[-w wiki]</code> - [boolean](arguments#boolean)<br><code>[-s all]</code> - [boolean](arguments#boolean)</p>

---

</details>

## Manually Creating/Deleting a conflict

TODO: Instructions for manually creating/deleting a conflict

<details><summary><bold><kbd>/conflict create</kbd><br></bold></summary><p><code>No description provided</code></p><p><strong>Arguments:</strong></p><p><code>&lt;category&gt;</code> - [ConflictCategory](arguments#conflictcategory)<br>The category for a conflict<br><code>&lt;coalition1&gt;</code> - [Set](arguments#setdballiance)<br>A comma separated list of alliances<br><code>&lt;coalition2&gt;</code> - [Set](arguments#setdballiance)<br><code>[-n conflictName]</code> - [String](arguments#string)<br>A single line of text<br><code>[-d start]</code> - [Long[Timestamp]](arguments#longtimestamp)<br>A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date</p>

---

</details>

<details><summary><bold><kbd>/conflict delete</kbd><br></bold></summary><p><code>No description provided</code></p><p><strong>Arguments:</strong></p><p><code>&lt;conflict&gt;</code> - [Conflict](arguments#conflict)<br>The name of a stored conflict between two coalitions<br><code>[-f confirm]</code> - [boolean](arguments#boolean)</p>

---

</details>

## Configuring a conflict

### Start/End date

<details><summary><bold><kbd>/conflict start</kbd><br></bold></summary><p><code>No description provided</code></p><p><strong>Arguments:</strong></p><p><code>&lt;conflict&gt;</code> - [Conflict](arguments#conflict)<br>The name of a stored conflict between two coalitions<br><code>&lt;time&gt;</code> - [long[Timestamp]](arguments#longtimestamp)<br>A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date<br><code>[-a alliance]</code> - [DBAlliance](arguments#dballiance)<br>An alliance name id or url</p>

---

</details>

<details><summary><bold><kbd>/conflict end</kbd><br></bold></summary><p><code>No description provided</code></p><p><strong>Arguments:</strong></p><p><code>&lt;conflict&gt;</code> - [Conflict](arguments#conflict)<br>The name of a stored conflict between two coalitions<br><code>&lt;time&gt;</code> - [long[Timestamp]](arguments#longtimestamp)<br>A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date<br><code>[-a alliance]</code> - [DBAlliance](arguments#dballiance)<br>An alliance name id or url</p>

---

</details>

### Participants

TODO participant START/END

<details><summary><bold><kbd>/conflict alliance add</kbd><br></bold></summary><p><code>No description provided</code></p><p><strong>Arguments:</strong></p><p><code>&lt;conflict&gt;</code> - [Conflict](arguments#conflict)<br>The name of a stored conflict between two coalitions<br><code>&lt;alliances&gt;</code> - [Set](arguments#setdballiance)<br>A comma separated list of alliances<br><code>[-col1 isCoalition1]</code> - [boolean](arguments#boolean)<br><code>[-col2 isCoalition2]</code> - [boolean](arguments#boolean)</p>

---

</details>

<details><summary><bold><kbd>/conflict alliance remove</kbd><br></bold></summary><p><code>No description provided</code></p><p><strong>Arguments:</strong></p><p><code>&lt;conflict&gt;</code> - [Conflict](arguments#conflict)<br>The name of a stored conflict between two coalitions<br><code>&lt;alliances&gt;</code> - [Set](arguments#setdballiance)<br>A comma separated list of alliances</p>

---

</details>

### Attributes

<details><summary><bold><kbd>/conflict rename</kbd><br></bold></summary><p><code>No description provided</code></p><p><strong>Arguments:</strong></p><p><code>&lt;conflict&gt;</code> - [Conflict](arguments#conflict)<br>The name of a stored conflict between two coalitions<br><code>&lt;name&gt;</code> - [String](arguments#string)<br>A single line of text<br><code>[-col1 isCoalition1]</code> - [boolean](arguments#boolean)<br><code>[-col2 isCoalition2]</code> - [boolean](arguments#boolean)</p>

---

</details>

TODO: Wiki link

## Pushing stats to webpage

This does NOT create any new conflicts within the bot, only updating the site with the conflicts that already exist

Note: To recalculate conflict stats before updating the site, set `reloadWars: True`

If `includeGraphs` is false, the graph pages will not be updated

### Updating ALL conflicts

`/conflict sync conflicts: * includegraphs: true`

### Updating a specific conflict

The conflict ID is in the conflict URL

`/conflict sync conflicts: 1234 includegraphs: true`