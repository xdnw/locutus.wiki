# Prerequisites

- Register the server to an alliance: `/settings_default registeralliance`

## Create discord roles

Register a role using: `/role setalias locutusrole: LOCUTUS_ROLE discordrole: @discordRole`

The following Locutus roles can be set

- APPLICANT: `Applying to join the alliance in-game`

- GRADUATED: `Members with this role can have their interview channels archived`

- INTERVIEWER: `Role to get pinged when a user requests an interview to join the alliance`

- MENTOR: `Role for mentoring applicants who have completed their interview`

- INTERNAL_AFFAIRS_STAFF: `Role for some basic IA commands, such as accepting applicants`

## Create `interview` category

Create a category (or several) that start with `interview` or `interview-`.

The following keywords are supported for sorting (i.e. `interview-KEYWORD`):

- `INACTIVE`: `Inactive nations`
- `ENTRY`: `people still doing the initial interview / not a member yet`
- `RAIDS`: `haven't started their initial raids yet`
- `BANK`: `hasn't deposited/withdrawn (using bot) from the alliance bank before
`
- `SPIES`: `hasn't used `/nation spies` and `/spy find intel` (and posted spy report)`
- `BUILD`: `has not gotten a grant for an optimal build`
- `COUNTERS`: `hasn't done two of the following: countered someone, sniped a raid target, fought a defensive war`
- `TEST`: `hasn't done the tests (and received the graduated role)`
- `ARCHIVE`: `graduated nations`

Sort with: `/interview sortinterviews`

### Set category management channels

| :books:  The channel to receive alerts when a member requests an interview |
|-|

<details><summary><bold><kbd>/settings_interview interview_pending_alerts</kbd><br></bold></summary><p>The channel to receive alerts when a member requests an interview</p><p><strong>Arguments:</strong></p><p><code>&lt;channel&gt;</code> - [MessageChannel](arguments#messagechannel)</p><blockquote>A discord channel name or mention<br></blockquote>

---

</details>

| :books:  The name or id of the CATEGORY you would like `/channel close current` to move channels to |
|-|

<details><summary><bold><kbd>/settings_interview archive_category</kbd><br></bold></summary><p>The name or id of the CATEGORY you would like  to move channels to</p><p><strong>Arguments:</strong></p><p><code>&lt;category&gt;</code> - [Category](arguments#category)</p><blockquote>A discord category name or mention<br></blockquote>

---

</details>

| :books:  The channel to receive info spam about expired interview channels |
|-|

<details><summary><bold><kbd>/settings_interview interview_info_spam</kbd><br></bold></summary><p>The channel to receive info spam about expired interview channels</p><p><strong>Arguments:</strong></p><p><code>&lt;channel&gt;</code> - [MessageChannel](arguments#messagechannel)</p><blockquote>A discord channel name or mention<br></blockquote>

---

</details>

# Set interview message (optional)

Such as for the initial questions or instructions

| :books:  Set the interview message |
|-|

<details><summary><bold><kbd>/interview questions set</kbd><br></bold></summary><p>Set the interview message</p><p><strong>Arguments:</strong></p><p><code>&lt;message&gt;</code> - [String](arguments#string)</p><blockquote>A single line of text<br></blockquote>

---

</details>

| :books:  View the interview message |
|-|

<details><summary><bold><kbd>/interview questions view</kbd><br></bold></summary><p>View the interview message</p><p><code>This command has no arguments</code></p>

---

</details>

# How do applicant's apply?

The command to open an interview is `/interview create`

To bind this command to a button, see: [Locutus/Wiki/embeds#create-an-embed-with-title-and-description](../wiki/embeds#create-an-embed-with-title-and-description)

OR use a discord bot such as MEE6 to give an applicant role

# Managing channels

You can manually delete channels, or use commands

| :books:  Force an update of all interview channels and print the results |
|-|

<details><summary><bold><kbd>/interview syncinterviews</kbd><br></bold></summary><p>Force an update of all interview channels and print the results</p><p><code>This command has no arguments</code></p>

---

</details>

| :books:  Delete a discord channel |
|-|

<details><summary><bold><kbd>/channel delete current</kbd><br></bold></summary><p>Delete a discord channel</p><p><strong>Arguments:</strong></p><p><code>&lt;channel&gt;</code> - [MessageChannel](arguments#messagechannel)</p><blockquote>A discord channel name or mention<br></blockquote>

---

</details>

| :books:  Purge a category's channels older than the time specified |
|-|

<details><summary><bold><kbd>/channel delete inactive</kbd><br></bold></summary><p>Purge a category&apos;s channels older than the time specified</p><p><strong>Arguments:</strong></p><p><code>&lt;category&gt;</code> - [Category](arguments#category)</p><blockquote>A discord category name or mention<br></blockquote><p><code>&lt;cutoff&gt;</code> - [long[Timestamp]](arguments#longtimestamp)</p><blockquote>A unix timestamp, a DMY date or a time difference that will resolve to a timestamp from the current date<br></blockquote>

---

</details>

## Change an interview's category

| :books:  Set the discord category for an interview channel |
|-|

<details><summary><bold><kbd>/interview iacat</kbd><br></bold></summary><p>Set the discord category for an interview channel</p><p><strong>Arguments:</strong></p><p><code>&lt;category&gt;</code> - [Category](arguments#category)</p><blockquote>A discord category name or mention<br></blockquote>

---

</details>

## Listing channels

| :books:  List the interview channels, by category + activity |
|-|

<details><summary><bold><kbd>/interview iachannels</kbd><br></bold></summary><p>List the interview channels, by category + activity</p><p><strong>Arguments:</strong></p><p><code>&lt;filter&gt;</code> - [String](arguments#string)</p><blockquote>A single line of text<br></blockquote><p><code>[time=1d]</code> - [long[Timediff]](arguments#longtimediff)</p><blockquote>Highlight channels inactive for longer than the time specified<br>(A time difference or unix timestamp which will resolve as a difference relative to the current date)<br></blockquote>

---

</details>

# Managing mentees

| :books:  Set yourself as the referrer for a user |
|-|

<details><summary><bold><kbd>/interview setreferrer</kbd><br></bold></summary><p>Set yourself as the referrer for a user</p><p><strong>Arguments:</strong></p><p><code>&lt;user&gt;</code> - [User](arguments#user)</p><blockquote>A discord user mention, or if a nation name, id or url if they are registered<br></blockquote>

---

</details>

| :books:  List mentees, grouped by their respective mentors |
|-|

<details><summary><bold><kbd>/interview mymentees</kbd><br></bold></summary><p>List mentees, grouped by their respective mentors</p><p><strong>Arguments:</strong></p><p><code>[mentees=*]</code> - [Set](arguments#setdbnation)</p><blockquote>A comma separated list of nations, alliances and filters<br></blockquote><p><code>[timediff=2w]</code> - [long[Timediff]](arguments#longtimediff)</p><blockquote>Activity requirements for mentors<br>(A time difference or unix timestamp which will resolve as a difference relative to the current date)<br></blockquote>

---

</details>

| :books:  Assign yourself as someone's mentor |
|-|

<details><summary><bold><kbd>/interview mentee</kbd><br></bold></summary><p>Assign yourself as someone&apos;s mentor</p><p><strong>Arguments:</strong></p><p><code>&lt;mentee&gt;</code> - [DBNation](arguments#dbnation)</p><blockquote>nation id, name or url<br></blockquote><p><code>[-f force]</code> - [boolean](arguments#boolean)</p>

---

</details>

| :books:  Assign a mentor to a mentee |
|-|

<details><summary><bold><kbd>/interview mentor</kbd><br></bold></summary><p>Assign a mentor to a mentee</p><p><strong>Arguments:</strong></p><p><code>&lt;mentor&gt;</code> - [DBNation](arguments#dbnation)</p><blockquote>nation id, name or url<br></blockquote><p><code>&lt;mentee&gt;</code> - [DBNation](arguments#dbnation)</p><p><code>[-f force]</code> - [boolean](arguments#boolean)</p>

---

</details>

| :books:  List mentors, grouped by their respective mentees |
|-|

<details><summary><bold><kbd>/interview listmentors</kbd><br></bold></summary><p>List mentors, grouped by their respective mentees</p><p><strong>Arguments:</strong></p><p><code>[mentors=*]</code> - [Set](arguments#setdbnation)</p><blockquote>A comma separated list of nations, alliances and filters<br></blockquote><p><code>[mentees=*]</code> - [Set](arguments#setdbnation)</p><p><code>[timediff=2w]</code> - [long[Timediff]](arguments#longtimediff)</p><blockquote>Activity requirements for mentors<br>(A time difference or unix timestamp which will resolve as a difference relative to the current date)<br></blockquote><p><code>[-a includeAudit]</code> - [boolean](arguments#boolean)</p><blockquote>Include an audit summary with the list<br></blockquote><p><code>[-u ignoreUnallocatedMembers]</code> - [boolean](arguments#boolean)</p><blockquote>Do NOT list members without a mentor<br></blockquote><p><code>[-i listIdleMentors]</code> - [boolean](arguments#boolean)</p><blockquote>List mentors without any active mentees<br></blockquote>

---

</details>

| :books:  Unassign a mentee from all mentors |
|-|

<details><summary><bold><kbd>/interview unassignmentee</kbd><br></bold></summary><p>Unassign a mentee from all mentors</p><p><strong>Arguments:</strong></p><p><code>&lt;mentee&gt;</code> - [DBNation](arguments#dbnation)</p><blockquote>nation id, name or url<br></blockquote>

---

</details>

# Mentee Announcements

1. Create a channel and manually ping the applicant role

2. Use the announce command (if opsec is needed): [Locutus/Wiki/announcements_and_opsec](../wiki/announcements_and_opsec)

3. Send message in interview channels: 

| :books:  Send a message to the interview channels of the nations specified |
|-|

<details><summary><bold><kbd>/interview interviewmessage</kbd><br></bold></summary><p>Send a message to the interview channels of the nations specified</p><p><strong>Arguments:</strong></p><p><code>&lt;nations&gt;</code> - [Set](arguments#setdbnation)</p><blockquote>A comma separated list of nations, alliances and filters<br></blockquote><p><code>&lt;message&gt;</code> - [String](arguments#string)</p><blockquote>A single line of text<br></blockquote><p><code>[-p pingMentee]</code> - [boolean](arguments#boolean)</p>

---

</details>