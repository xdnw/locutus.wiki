See first:[Locutus/Wiki/deposits](../wiki/deposits)

# Balance Flow types

- INTERNAL - Balance changes due to discord commands (such as `/deposits add`)
- WITHDRAWAL - Transfers received by the nation
- DEPOSIT - Transfers deposited by the nation


# Viewing Balance Flow breakdown

## For a single nation

| :books:  Check the flow for a specific transaction note, showing the net by internal addbalance, withdrawals, and deposits |
|-|

<details><summary><bold><kbd>/deposits flows</kbd><br></bold></summary><p>Check the flow for a specific transaction note, showing the net by internal addbalance, withdrawals, and deposits</p><p><strong>Arguments:</strong></p><p><code>&lt;nation&gt;</code> - <a href="https://t.ly/maKT#dbnation">DBNation</a></p><blockquote>nation id, name or url<br></blockquote><p><code>&lt;note&gt;</code> - <a href="https://t.ly/maKT#deposittype">DepositType</a></p><blockquote>A note to use for a bank transfer<br></blockquote>

---

</details>

e.g. with `note` set to `TRADE` to only show the flow for #trade

`/deposits flows nation: Borg note: TRADE`

## For multiple nations

- `flow_internal` - funds added or removed via commands
- `flow_withdrawal`  - funds withdrawn
- `flow_deposit` - funds deposited

By default flow breakdown will use all transfers, to specify a note, set  `useFlowNote` argument to only show the flow breakdown for that specific note (e.g. `TRADE`)

`/deposits sheet useflownote: TRADE`

# Adjusting Balance Flows

Shift the transfer note notegory flows for a nation.

Does not change overall or note balance unless it is shifted to `#ignore`

By default this will shift it to `DEPOSIT`, though you can specify `noteTo`.

Use a negative amount to subtract, and positive to add.

| :books:  Shift the transfer note notegory flows for a nation.... |
|-|

<details><summary><bold><kbd>/deposits shiftflow</kbd><br></bold></summary><p>Shift the transfer note notegory flows for a nation.<br>For adjusting whether amounts are internal, withdrawn or deposited.<br>Does not change overall or note balance unless it is shifted to <code>#ignore</code></p><p><strong>Arguments:</strong></p><p><code>&lt;nation&gt;</code> - <a href="https://t.ly/maKT#dbnation">DBNation</a></p><blockquote>nation id, name or url<br></blockquote><p><code>&lt;noteFrom&gt;</code> - <a href="https://t.ly/maKT#deposittype">DepositType</a></p><blockquote>A note to use for a bank transfer<br></blockquote><p><code>&lt;flowType&gt;</code> - <a href="https://t.ly/maKT#flowtype">FlowType</a></p><blockquote>Bank transaction flow type (internal, withdrawal, depost)<br></blockquote><p><code>&lt;amount&gt;</code> - <a href="https://t.ly/maKT#mapresourcetype-double">Map</a></p><blockquote>A comma separated list of resources and their amounts<br></blockquote><p><code>[noteTo]</code> - <a href="https://t.ly/maKT#deposittype">DepositType</a></p><p><code>[-a alliance]</code> - <a href="https://t.ly/maKT#dballiance">DBAlliance</a></p><blockquote>An alliance name id or url<br></blockquote><p><code>[-f force]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p>

---

</details>

# Money Trades

A money trade is between nations buying food for large $ amounts, such as $50m per food.

Use the command to show the net money trades for a nation, categorized by receiver:

| :books:  View an accumulation of all the net money trades a nation made, grouped by nation... |
|-|

<details><summary><bold><kbd>/trade moneytrades</kbd><br></bold></summary><p>View an accumulation of all the net money trades a nation made, grouped by nation<br>Money trades are selling resources for close to $0 or buying for very large money amounts</p><p><strong>Arguments:</strong></p><p><code>&lt;nation&gt;</code> - <a href="https://t.ly/maKT#dbnation">DBNation</a></p><blockquote>nation id, name or url<br></blockquote><p><code>&lt;time&gt;</code> - <a href="https://t.ly/maKT#longtimestamp">long[Timestamp]</a></p><blockquote>Date to start from<br>(A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date)<br></blockquote><p><code>[-f forceUpdate]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><p><code>[-a addBalance]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><blockquote>Return a deposits add command for each grouping<br></blockquote>

---

</details>