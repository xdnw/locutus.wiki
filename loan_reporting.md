# Loan Reporting Overview

The loan reporting system allows alliances and player banks to share and access information about active or defaulted loans.
Loan information can be useful to avoid loaning to over burdened players with active loan obligations or a history of fraud

Anyone with the INTERNAL_AFFAIRS role can create loans.
All loan information is publicly viewable.
Loans are tied to the server/alliance creating them.
Only those with the `INTERNAL_AFFAIRS` role can update or remove a loan.


# Valid loan status
- OPEN
- CLOSED
- EXTENDED
- MISSED_PAYMENT
- DEFAULTED

# Adding, updating and removing a single loan

| :books:  Add a loan for a nation or alliance |
|-|

<details><summary><bold><kbd>/report loan add</kbd><br></bold></summary><p>Add a loan for a nation or alliance</p><p><strong>Arguments:</strong></p><p><code>&lt;receiver&gt;</code> - <a href="arguments#nationoralliance">NationOrAlliance</a><br />A nation or alliance name, url or id. Prefix with <code>AA:</code> or <code>nation:</code> to avoid ambiguity if there exists both by the same name or id<br /><code>[status]</code> - <a href="arguments#status">Status</a><br />The status of a nation's loan<br /><code>[-o overwriteLoan]</code> - <a href="arguments#dbloanguildloan">DBLoan[GuildLoan]</a><br /><code>[-p principal]</code> - <a href="arguments#mapresourcetype-double">Map&lt;ResourceType, Double&gt;</a><br />A comma separated list of resources and their amounts<br /><code>[-r remaining]</code> - <a href="arguments#mapresourcetype-double">Map&lt;ResourceType, Double&gt;</a><br /><code>[-c amountPaid]</code> - <a href="arguments#mapresourcetype-double">Map&lt;ResourceType, Double&gt;</a><br /><code>[-d dueDate]</code> - <a href="arguments#longtimestamp">Long[Timestamp]</a><br />A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date<br /><code>[-a allianceLending]</code> - <a href="arguments#dballiance">DBAlliance</a><br />An alliance name id or url<br /><code>[-f force]</code> - <a href="arguments#boolean">boolean</a></p>

---

</details>

| :books:  Update a loan for a nation or alliance... |
|-|

<details><summary><bold><kbd>/report loan update</kbd><br></bold></summary><p>Update a loan for a nation or alliance<br />If no other arguments are provided, only the last updated date will be set</p><p><strong>Arguments:</strong></p><p><code>&lt;loan&gt;</code> - <a href="arguments#dbloanguildloan">DBLoan[GuildLoan]</a><br /><code>[-p principal]</code> - <a href="arguments#mapresourcetype-double">Map&lt;ResourceType, Double&gt;</a><br />A comma separated list of resources and their amounts<br /><code>[-r remaining]</code> - <a href="arguments#mapresourcetype-double">Map&lt;ResourceType, Double&gt;</a><br /><code>[-c amountPaid]</code> - <a href="arguments#mapresourcetype-double">Map&lt;ResourceType, Double&gt;</a><br /><code>[-d dueDate]</code> - <a href="arguments#longtimestamp">Long[Timestamp]</a><br />A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date<br /><code>[-f force]</code> - <a href="arguments#boolean">boolean</a></p>

---

</details>

| :books:  Delete a loan for a nation or alliance... |
|-|

<details><summary><bold><kbd>/report loan remove</kbd><br></bold></summary><p>Delete a loan for a nation or alliance<br />Note: To delete all loans use the loan purge command</p><p><strong>Arguments:</strong></p><p><code>&lt;loan&gt;</code> - <a href="arguments#dbloanguildloan">DBLoan[GuildLoan]</a><br /><code>[-f force]</code> - <a href="arguments#boolean">boolean</a></p>

---

</details>

# Viewing loans

| :books:  Generate a google sheet of all loan information banks and alliances have submitted... |
|-|

<details><summary><bold><kbd>/report loan sheet</kbd><br></bold></summary><p>Generate a google sheet of all loan information banks and alliances have submitted<br />If no nations are provided, only the loans for this server are returned<br />If no loan status is provided, all loans are returned</p><p><strong>Arguments:</strong></p><p><code>[nations]</code> - <a href="arguments#setdbnation">Set<DBNation></a><br />A comma separated list of nations, alliances and filters<br /><code>[-s sheet]</code> - <a href="arguments#spreadsheet">SpreadSheet</a><br />A google spreadsheet id or url<br />For shorthand, use a comma when specifying the sheet tab e.g. <code>sheet:ID,TAB_NAME</code>For a url, append <code>#gid=1234</code> or <code>#tab=tabName</code> to specify the id of the tab to use<br /><code>[-l loanStatus]</code> - <a href="arguments#setstatus">Set<Status></a><br />A comma separated list of the status of a nation's loan</p>

---

</details>

# Using Sheets to bulk add, update or replace loans

| :books:  Import loan report data from a google sheet... |
|-|

<details><summary><bold><kbd>/report loan upload</kbd><br></bold></summary><p>Import loan report data from a google sheet<br />Expects the columns: Receiver, Principal, Remaining, Status, Due Date, Loan Date, Paid, Interest<br />This is not affect member balances and is solely for sharing information with the public</p><p><strong>Arguments:</strong></p><p><code>&lt;sheet&gt;</code> - <a href="arguments#spreadsheet">SpreadSheet</a><br />A google spreadsheet id or url<br />For shorthand, use a comma when specifying the sheet tab e.g. <code>sheet:ID,TAB_NAME</code>For a url, append <code>#gid=1234</code> or <code>#tab=tabName</code> to specify the id of the tab to use<br /><code>[defaultStatus]</code> - <a href="arguments#status">Status</a><br />The status of a nation's loan<br /><code>[-o overwriteLoans]</code> - <a href="arguments#boolean">boolean</a><br /><code>[-m overwriteSameNation]</code> - <a href="arguments#boolean">boolean</a><br /><code>[-a addLoans]</code> - <a href="arguments#boolean">boolean</a></p>

---

</details>

# Bulk deleting loans

| :books:  Delete all loan information |
|-|

<details><summary><bold><kbd>/report loan purge</kbd><br></bold></summary><p>Delete all loan information</p><p><strong>Arguments:</strong></p><p><code>[guildOrAllianceId]</code> - <a href="arguments#long">Long</a><br />Purge all loans created by this guild or alliance id<br />(A whole number)<br /><code>[-f force]</code> - <a href="arguments#boolean">boolean</a></p>

---

</details>

# Marking loan information as updated

Active loans which have been reported will be flagged as outdated if they have not been updated in over 7 days

To mark all loans as updated, use the following command

| :books:  Mark all active loans by this guild as up to date... |
|-|

<details><summary><bold><kbd>/report loan update_all</kbd><br></bold></summary><p>Mark all active loans by this guild as up to date<br />It is useful for loan reporting to remain accurate</p><p><strong>Arguments:</strong></p><p><code>[loanStatus]</code> - <a href="arguments#setstatus">Set<Status></a><br />A comma separated list of the status of a nation's loan<br /><code>[-f force]</code> - <a href="arguments#boolean">boolean</a></p>

---

</details>

# Global Loan and Report alert channel

| :books:  The channel to receive alerts when any nation or user is reported to the bot... |
|-|

<details><summary><bold><kbd>/settings_orbis_alerts report_alert_channel</kbd><br></bold></summary><p>The channel to receive alerts when any nation or user is reported to the bot<br />See &lt;/report add:1141362798606176256&gt;</p><p><strong>Arguments:</strong></p><p><code>&lt;channel&gt;</code> - <a href="arguments#messagechannel">MessageChannel</a><br />A discord channel name or mention</p>

---

</details>

# Player bank discord server

`Orbis Business & Innovation Forum` is a player run discord server for fostering communication between banks

- <https://discord.gg/j4yFQeEd5W>