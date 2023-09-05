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

<details><summary><bold><kbd>/report loan add</kbd><br></bold></summary>Add a loan for a nation or alliance

**Arguments:**

`<receiver>` - [NationOrAlliance](https://t.ly/maKT#nationoralliance)

> A nation or alliance name, url or id. Prefix with `AA:` or `nation:` to avoid ambiguity if there exists both by the same name or id

`[status]` - [Status](https://t.ly/maKT#status)

> The status of a nation's loan

`[-o overwriteLoan]` - [DBLoan[GuildLoan]](https://t.ly/maKT#dbloanguildloan)

`[-p principal]` - [Map<ResourceType, Double>](https://t.ly/maKT#mapresourcetype-double)

> A comma separated list of resources and their amounts

`[-r remaining]` - [Map<ResourceType, Double>](https://t.ly/maKT#mapresourcetype-double)

`[-c amountPaid]` - [Map<ResourceType, Double>](https://t.ly/maKT#mapresourcetype-double)

`[-d dueDate]` - [Long[Timestamp]](https://t.ly/maKT#longtimestamp)

> A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date

`[-a allianceLending]` - [DBAlliance](https://t.ly/maKT#dballiance)

> An alliance name id or url

`[-f force]` - [boolean](https://t.ly/maKT#boolean)

</details>

| :books:  Update a loan for a nation or alliance... |
|-|

<details><summary><bold><kbd>/report loan update</kbd><br></bold></summary>Update a loan for a nation or alliance
If no other arguments are provided, only the last updated date will be set

**Arguments:**

`<loan>` - [DBLoan[GuildLoan]](https://t.ly/maKT#dbloanguildloan)

`[-p principal]` - [Map<ResourceType, Double>](https://t.ly/maKT#mapresourcetype-double)

> A comma separated list of resources and their amounts

`[-r remaining]` - [Map<ResourceType, Double>](https://t.ly/maKT#mapresourcetype-double)

`[-c amountPaid]` - [Map<ResourceType, Double>](https://t.ly/maKT#mapresourcetype-double)

`[-d dueDate]` - [Long[Timestamp]](https://t.ly/maKT#longtimestamp)

> A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date

`[-f force]` - [boolean](https://t.ly/maKT#boolean)

</details>

| :books:  Delete a loan for a nation or alliance... |
|-|

<details><summary><bold><kbd>/report loan remove</kbd><br></bold></summary>Delete a loan for a nation or alliance
Note: To delete all loans use the loan purge command

**Arguments:**

`<loan>` - [DBLoan[GuildLoan]](https://t.ly/maKT#dbloanguildloan)

`[-f force]` - [boolean](https://t.ly/maKT#boolean)

</details>

# Viewing loans

| :books:  Generate a google sheet of all loan information banks and alliances have submitted... |
|-|

<details><summary><bold><kbd>/report loan sheet</kbd><br></bold></summary>Generate a google sheet of all loan information banks and alliances have submitted
If no nations are provided, only the loans for this server are returned
If no loan status is provided, all loans are returned

**Arguments:**

`[nations]` - [Set<DBNation>](https://t.ly/maKT#setdbnation)

> A comma separated list of nations, alliances and filters

`[-s sheet]` - [SpreadSheet](https://t.ly/maKT#spreadsheet)

> A google spreadsheet id or url

`[-l loanStatus]` - [Set<Status>](https://t.ly/maKT#setstatus)

> A comma separated list of the status of a nation's loan

</details>

# Using Sheets to bulk add, update or replace loans

| :books:  Import loan report data from a google sheet... |
|-|

<details><summary><bold><kbd>/report loan upload</kbd><br></bold></summary>Import loan report data from a google sheet
Expects the columns: Receiver, Principal, Remaining, Status, Due Date, Loan Date, Paid, Interest
This is not affect member balances and is solely for sharing information with the public

**Arguments:**

`<sheet>` - [SpreadSheet](https://t.ly/maKT#spreadsheet)

> A google spreadsheet id or url

`[defaultStatus]` - [Status](https://t.ly/maKT#status)

> The status of a nation's loan

`[-o overwriteLoans]` - [boolean](https://t.ly/maKT#boolean)

`[-m overwriteSameNation]` - [boolean](https://t.ly/maKT#boolean)

`[-a addLoans]` - [boolean](https://t.ly/maKT#boolean)

</details>

# Bulk deleting loans

| :books:  Delete all loan information |
|-|

<details><summary><bold><kbd>/report loan purge</kbd><br></bold></summary>Delete all loan information

**Arguments:**

`[guildOrAllianceId]` - [Long](https://t.ly/maKT#long)

> Purge all loans created by this guild or alliance id
> (A whole number)

`[-f force]` - [boolean](https://t.ly/maKT#boolean)

</details>

# Marking loan information as updated

Active loans which have been reported will be flagged as outdated if they have not been updated in over 7 days

To mark all loans as updated, use the following command

| :books:  Mark all active loans by this guild as up to date... |
|-|

<details><summary><bold><kbd>/report loan update_all</kbd><br></bold></summary>Mark all active loans by this guild as up to date
It is useful for loan reporting to remain accurate

**Arguments:**

`[loanStatus]` - [Set<Status>](https://t.ly/maKT#setstatus)

> A comma separated list of the status of a nation's loan

`[-f force]` - [boolean](https://t.ly/maKT#boolean)

</details>

# Global Loan and Report alert channel

| :books:  The channel to receive alerts when any nation or user is reported to the bot... |
|-|

<details><summary><bold><kbd>/settings_orbis_alerts report_alert_channel</kbd><br></bold></summary>The channel to receive alerts when any nation or user is reported to the bot
See </report add:1141362798606176256>

**Arguments:**

`<channel>` - [MessageChannel](https://t.ly/maKT#messagechannel)

> A discord channel name or mention

</details>

# Player bank discord server

`Orbis Business & Innovation Forum` is a player run discord server for fostering communication between banks

- <https://discord.gg/j4yFQeEd5W>