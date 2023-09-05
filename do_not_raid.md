Mark an alliance's members or applicants as Do Not Raid (DNR). Ping `FOREIGN_AFFAIRS` for violations.Prevent DNR nations appearing in war and raid find commands, as well as target alerts.
Set the DNR by alliance rank or activity

# Violation Alerts

## Member violations

Set the `FOREIGN_AFFAIRS` role to be pinged for violations

`/role setalias locutusrole: FOREIGN_AFFAIRS discordrole: @foreign_affairs`

Members will be pinged in offensive war channel and sent an ingame mail if they violate the dnr

See: [Locutus/Wiki/war_alerts](../wiki/war_alerts)

# Ignore another alliance's violations

Alliances to not ping fa for

`/coalition create alliances: AA:Camelot coalitionname: IGNORE_FA`

# Ping milcom for an alliances violations

Alliances to always counter

`/coalition create alliances: AA:Guardian coalitionname: COUNTER`

# Instruct FA to attempt peace

Alliances to e.g. request peace before countering

`/coalition create alliances: AA:Arrgh coalitionname: FA_FIRST`

# Set DNR to top alliances

### `/settings_foreign_affairs do_not_raid_top_x`
The number of top alliances to include in the Do Not Raid (DNR) list
Members are not permitted to declare on members of these alliances or their direct allies
Results in the DNR will be excluded from commands, and will alert Foreign Affairs if violated
Defaults to `0`

**Arguments:**

`<topAllianceScore>` - [Integer](https://t.ly/maKT#integer)

> A whole number



---



# Check the DNR

`/coalition list filter: dnr`

### `/war dnr`
Check if declaring war on a nation is allowed by the guild's Do Not Raid (DNR) settings

**Arguments:**

`<nation>` - [DBNation](https://t.ly/maKT#dbnation)

> nation id, name or url



---



# DNR an alliance and its applicants

`/coalition create alliances: AA:Rose coalitionname: DNR`

# Remove an alliance from the DNR coalition

`/coalition remove alliances: AA:Eclipse coalitionname: DNR`

If they are not added, but are DNR by `DO_NOT_RAID_TOP_X`:

`/coalition create alliances: AA:Rose coalitionname: CAN_RAID`

Exclude inactives (1w):

`/coalition create alliances: AA:Rose coalitionname: CAN_RAID_INACTIVE`

Note: Adding to `ENEMIES` will also exclude them from the DNR

# DNR only members

Use the coalition `DNR_MEMBER` to only add members to the DNR

`/coalition create alliances: AA:The Knights Radiant coalitionname: DNR_MEMBER`

# DNR only inactive

Add a time difference to the coalition name, like so: `DNR_1w` or `DNR_MEMBER_30d`

`/coalition create alliances: AA:Aurora coalitionname: DNR_1w`

# See also

You can also add DNR information to the war declaration message in-game on your alliance management page