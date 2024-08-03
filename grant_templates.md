<bold style="color:red">NOT PUBLICLY AVAILABLE. The documentation below applies to a feature currently in development, and not yet available for public use</bold>
- Create grant templates for specified changes to a nation.
- Set which nations can receive a grant for a template, using any nation filter
- Default restrictions to prevent repeated or unnecessary grants
- Configurable roles needed to grant a template to others, or themselves
- Absolute and time based global and per template grant allowances.
- Configurable grant expiry and tax account

# Template Types

- CITY
- PROJECT
- INFRA
- LAND
- BUILD
- WARCHEST
- RAWS

# Creating a template

Created templates are disabled by default
Use nation filters to specify who can receive a template:
- <https://github.com/xdnw/locutus/wiki/nation_placeholders>

Specify a role to choose who can grant this template

Note: Grant limits are per template.


| :books:  Create a new city grant template |
|-|

<details><summary><bold><kbd>/grant_template create city</kbd><br></bold></summary><p>Create a new city grant template</p><p><strong>Arguments:</strong></p><p><code>&lt;name&gt;</code> - [String](arguments#string)<br>The name of the template<br>Alphanumerical<br>(A single line of text)<br><code>&lt;allowedRecipients&gt;</code> - [NationFilter](arguments#nationfilter)<br>A filter for nations allowed to receive this grant<br>Use your alliance link for all nations<br>See: <br>(A comma separated list of filters (can include nations and alliances))<br><code>&lt;minCity&gt;</code> - [Integer](arguments#integer)<br>The minimum city range allowed to receive grants<br>(A whole number)<br><code>&lt;maxCity&gt;</code> - [Integer](arguments#integer)<br>The maximum city allowed to grant up to<br>(A whole number)<br><code>[-e econRole]</code> - [Role](arguments#role)<br>The role that can grant this template to others<br>Defaults to the ECON role (see <code>{prefix}role setalias</code>)<br>(A discord role name or mention)<br><code>[-s selfRole]</code> - [Role](arguments#role)<br>The role that can grant this template to itself<br>Defaults to disabled<br>(A discord role name or mention)<br><code>[-b bracket]</code> - [TaxBracket](arguments#taxbracket)<br>The tax bracket account to use for withdrawals<br>e.g. For a growth circle<br>Defaults to None<br>See: <br>(A tax id or url)<br><code>[-r useReceiverBracket]</code> - [boolean](arguments#boolean)<br>If the receiver&apos;s tax bracket is used as the tax bracket account<br>Defaults to false<br>Alternative to <code>bracket</code><br><code>[-mt maxTotal]</code> - [Integer](arguments#integer)<br>Global grants allowed for this template<br>Defaults to unlimited<br>(A whole number)<br><code>[-md maxDay]</code> - [Integer](arguments#integer)<br>Grants allowed for this template per day<br>Defaults to unlimited<br>(A whole number)<br><code>[-mgd maxGranterDay]</code> - [Integer](arguments#integer)<br>Grants allowed for this template per day by the same sender<br>Defaults to unlimited<br>(A whole number)<br><code>[-mgt maxGranterTotal]</code> - [Integer](arguments#integer)<br>Grants allowed for this template by the same sender<br>Defaults to unlimited<br>(A whole number)<br><code>[-expire expireTime]</code> - [Long[Timediff]](arguments#longtimediff)<br>Add a default expiry time to grants sent via this template<br>e.g. 60d<br>The granter can specify an expiry shorter than this value<br>(A time difference or unix timestamp which will resolve as a difference relative to the current date)<br><code>[-decay decayTime]</code> - [Long[Timediff]](arguments#longtimediff)<br>Add a default decaying expiry time to grants sent via this template<br>e.g. 60d<br>The granter can specify an expiry shorter than this value<br>(A time difference or unix timestamp which will resolve as a difference relative to the current date)<br><code>[-ignore allowIgnore]</code> - [boolean](arguments#boolean)<br>Do not include grants in member balances by default<br>Defaults to false<br><code>[-f force]</code> - [boolean](arguments#boolean)</p>

---

</details>

| :books:  Create a new build grant template |
|-|

<details><summary><bold><kbd>/grant_template create build</kbd><br></bold></summary><p>Create a new build grant template</p><p><strong>Arguments:</strong></p><p><code>&lt;name&gt;</code> - [String](arguments#string)<br>The name of the template<br>Alphanumerical<br>(A single line of text)<br><code>&lt;allowedRecipients&gt;</code> - [NationFilter](arguments#nationfilter)<br>A filter for nations allowed to receive this grant<br>Use your alliance link for all nations<br>See: <br>(A comma separated list of filters (can include nations and alliances))<br><code>[-c build]</code> - [CityBuild](arguments#citybuild)<br>Only grant this specific city build<br>Defaults to allow any city build<br>(City build json or url)<br><code>[-m mmr]</code> - [MMRInt](arguments#mmrint)<br>The MMR required for grants via this template<br>(4 whole numbers representing barracks,factory,hangar,drydock)<br><code>[-o only_new_cities]</code> - [boolean](arguments#boolean)<br>Only allow granting builds for new cities<br>(Past 10 days)<br><code>[-t allow_after_days]</code> - [Integer](arguments#integer)<br>Allow grants to cities that have not received a build in the past X days<br>Defaults to no limit<br>(A whole number)<br><code>[-a allow_after_offensive]</code> - [boolean](arguments#boolean)<br>Allow sending to cities after the receiver has had an offensive war<br>e.g. For for switching builds after a counter<br>Defaults to False<br><code>[-i allow_after_infra]</code> - [boolean](arguments#boolean)<br>Allow sending to cities where infrastructure has been damaged<br>Defaults to False<br><code>[-aa allow_all]</code> - [boolean](arguments#boolean)<br>Always allow granting (even if they have received another city build grant)<br><code>[-lp allow_after_land_or_project]</code> - [boolean](arguments#boolean)<br>Allow granting after purchasing land or a project<br>Defaults to False<br><code>[-e econRole]</code> - [Role](arguments#role)<br>The role that can grant this template to others<br>Defaults to the ECON role (see <code>{prefix}role setalias</code>)<br>(A discord role name or mention)<br><code>[-s selfRole]</code> - [Role](arguments#role)<br>The role that can grant this template to itself<br>Defaults to disabled<br>(A discord role name or mention)<br><code>[-b bracket]</code> - [TaxBracket](arguments#taxbracket)<br>The tax bracket account to use for withdrawals<br>e.g. For a growth circle<br>Defaults to None<br>See: <br>(A tax id or url)<br><code>[-r useReceiverBracket]</code> - [boolean](arguments#boolean)<br>If the receiver&apos;s tax bracket is used as the tax bracket account<br>Defaults to false<br>Alternative to <code>bracket</code><br><code>[-mt maxTotal]</code> - [Integer](arguments#integer)<br>Global grants allowed for this template<br>Defaults to unlimited<br>(A whole number)<br><code>[-md maxDay]</code> - [Integer](arguments#integer)<br>Grants allowed for this template per day<br>Defaults to unlimited<br>(A whole number)<br><code>[-mgd maxGranterDay]</code> - [Integer](arguments#integer)<br>Grants allowed for this template per day by the same sender<br>Defaults to unlimited<br>(A whole number)<br><code>[-mgt maxGranterTotal]</code> - [Integer](arguments#integer)<br>Grants allowed for this template by the same sender<br>Defaults to unlimited<br>(A whole number)<br><code>[-expire expireTime]</code> - [Long[Timediff]](arguments#longtimediff)<br>Add a default expiry time to grants sent via this template<br>e.g. 60d<br>The granter can specify an expiry shorter than this value<br>(A time difference or unix timestamp which will resolve as a difference relative to the current date)<br><code>[-decay decayTime]</code> - [Long[Timediff]](arguments#longtimediff)<br>Add a default decaying expiry time to grants sent via this template<br>e.g. 60d<br>The granter can specify an expiry shorter than this value<br>(A time difference or unix timestamp which will resolve as a difference relative to the current date)<br><code>[-ignore allowIgnore]</code> - [boolean](arguments#boolean)<br>Do not include grants in member balances by default<br>Defaults to false<br><code>[-repeat repeatable_time]</code> - [Long[Timediff]](arguments#longtimediff)<br>If the template can be sent to the same receiver multiple times<br>(A time difference or unix timestamp which will resolve as a difference relative to the current date)<br><code>[-f force]</code> - [boolean](arguments#boolean)</p>

---

</details>

| :books:  Create a new infra grant template |
|-|

<details><summary><bold><kbd>/grant_template create infra</kbd><br></bold></summary><p>Create a new infra grant template</p><p><strong>Arguments:</strong></p><p><code>&lt;name&gt;</code> - [String](arguments#string)<br>The name of the template<br>Alphanumerical<br>(A single line of text)<br><code>&lt;allowedRecipients&gt;</code> - [NationFilter](arguments#nationfilter)<br>A filter for nations allowed to receive this grant<br>Use your alliance link for all nations<br>See: <br>(A comma separated list of filters (can include nations and alliances))<br><code>&lt;level&gt;</code> - [Integer](arguments#integer)<br>The infra level allowed to grant to<br>(A whole number)<br><code>[-n onlyNewCities]</code> - [boolean](arguments#boolean)<br>Only allow grants to new cities (past 10 days)<br>Defaults to false<br><code>[-o requireNOffensives]</code> - [Integer](arguments#integer)<br>Require N offensive wars before allowing infra grants<br>(A whole number)<br><code>[-a allowRebuild]</code> - [boolean](arguments#boolean)<br>Allow granting infra to cities that have received a grant in the past provided it has received damage<br><code>[-e econRole]</code> - [Role](arguments#role)<br>The role that can grant this template to others<br>Defaults to the ECON role (see <code>{prefix}role setalias</code>)<br>(A discord role name or mention)<br><code>[-s selfRole]</code> - [Role](arguments#role)<br>The role that can grant this template to itself<br>Defaults to disabled<br>(A discord role name or mention)<br><code>[-b bracket]</code> - [TaxBracket](arguments#taxbracket)<br>The tax bracket account to use for withdrawals<br>e.g. For a growth circle<br>Defaults to None<br>See: <br>(A tax id or url)<br><code>[-r useReceiverBracket]</code> - [boolean](arguments#boolean)<br>If the receiver&apos;s tax bracket is used as the tax bracket account<br>Defaults to false<br>Alternative to <code>bracket</code><br><code>[-mt maxTotal]</code> - [Integer](arguments#integer)<br>Global grants allowed for this template<br>Defaults to unlimited<br>(A whole number)<br><code>[-md maxDay]</code> - [Integer](arguments#integer)<br>Grants allowed for this template per day<br>Defaults to unlimited<br>(A whole number)<br><code>[-mgd maxGranterDay]</code> - [Integer](arguments#integer)<br>Grants allowed for this template per day by the same sender<br>Defaults to unlimited<br>(A whole number)<br><code>[-mgt maxGranterTotal]</code> - [Integer](arguments#integer)<br>Grants allowed for this template by the same sender<br>Defaults to unlimited<br>(A whole number)<br><code>[-expire expireTime]</code> - [Long[Timediff]](arguments#longtimediff)<br>Add a default expiry time to grants sent via this template<br>e.g. 60d<br>The granter can specify an expiry shorter than this value<br>(A time difference or unix timestamp which will resolve as a difference relative to the current date)<br><code>[-decay decayTime]</code> - [Long[Timediff]](arguments#longtimediff)<br>Add a default decaying expiry time to grants sent via this template<br>e.g. 60d<br>The granter can specify an expiry shorter than this value<br>(A time difference or unix timestamp which will resolve as a difference relative to the current date)<br><code>[-ignore allowIgnore]</code> - [boolean](arguments#boolean)<br>Do not include grants in member balances by default<br>Defaults to false<br><code>[-repeat repeatable_time]</code> - [Long[Timediff]](arguments#longtimediff)<br>If the template can be sent to the same receiver multiple times<br>(A time difference or unix timestamp which will resolve as a difference relative to the current date)<br><code>[-f force]</code> - [boolean](arguments#boolean)</p>

---

</details>

| :books:  Create a new land grant template |
|-|

<details><summary><bold><kbd>/grant_template create land</kbd><br></bold></summary><p>Create a new land grant template</p><p><strong>Arguments:</strong></p><p><code>&lt;name&gt;</code> - [String](arguments#string)<br>The name of the template<br>Alphanumerical<br>(A single line of text)<br><code>&lt;allowedRecipients&gt;</code> - [NationFilter](arguments#nationfilter)<br>A filter for nations allowed to receive this grant<br>Use your alliance link for all nations<br>See: <br>(A comma separated list of filters (can include nations and alliances))<br><code>&lt;level&gt;</code> - [Integer](arguments#integer)<br>The land level to grant up to (inclusive)<br>(A whole number)<br><code>[-n onlyNewCities]</code> - [boolean](arguments#boolean)<br>Only allow grants to new cities (past 10 days)<br><code>[-e econRole]</code> - [Role](arguments#role)<br>The role that can grant this template to others<br>Defaults to the ECON role (see <code>{prefix}role setalias</code>)<br>(A discord role name or mention)<br><code>[-s selfRole]</code> - [Role](arguments#role)<br>The role that can grant this template to itself<br>Defaults to disabled<br>(A discord role name or mention)<br><code>[-b bracket]</code> - [TaxBracket](arguments#taxbracket)<br>The tax bracket account to use for withdrawals<br>e.g. For a growth circle<br>Defaults to None<br>See: <br>(A tax id or url)<br><code>[-r useReceiverBracket]</code> - [boolean](arguments#boolean)<br>If the receiver&apos;s tax bracket is used as the tax bracket account<br>Defaults to false<br>Alternative to <code>bracket</code><br><code>[-mt maxTotal]</code> - [Integer](arguments#integer)<br>Global grants allowed for this template<br>Defaults to unlimited<br>(A whole number)<br><code>[-md maxDay]</code> - [Integer](arguments#integer)<br>Grants allowed for this template per day<br>Defaults to unlimited<br>(A whole number)<br><code>[-mgd maxGranterDay]</code> - [Integer](arguments#integer)<br>Grants allowed for this template per day by the same sender<br>Defaults to unlimited<br>(A whole number)<br><code>[-mgt maxGranterTotal]</code> - [Integer](arguments#integer)<br>Grants allowed for this template by the same sender<br>Defaults to unlimited<br>(A whole number)<br><code>[-expire expireTime]</code> - [Long[Timediff]](arguments#longtimediff)<br>Add a default expiry time to grants sent via this template<br>e.g. 60d<br>The granter can specify an expiry shorter than this value<br>(A time difference or unix timestamp which will resolve as a difference relative to the current date)<br><code>[-decay decayTime]</code> - [Long[Timediff]](arguments#longtimediff)<br>Add a default decaying expiry time to grants sent via this template<br>e.g. 60d<br>The granter can specify an expiry shorter than this value<br>(A time difference or unix timestamp which will resolve as a difference relative to the current date)<br><code>[-ignore allowIgnore]</code> - [boolean](arguments#boolean)<br>Do not include grants in member balances by default<br>Defaults to false<br><code>[-repeat repeatable_time]</code> - [Long[Timediff]](arguments#longtimediff)<br>If the template can be sent to the same receiver multiple times<br>(A time difference or unix timestamp which will resolve as a difference relative to the current date)<br><code>[-f force]</code> - [boolean](arguments#boolean)</p>

---

</details>

| :books:  Create a new project grant template |
|-|

<details><summary><bold><kbd>/grant_template create project</kbd><br></bold></summary><p>Create a new project grant template</p><p><strong>Arguments:</strong></p><p><code>&lt;name&gt;</code> - [String](arguments#string)<br>The name of the template<br>Alphanumerical<br>(A single line of text)<br><code>&lt;allowedRecipients&gt;</code> - [NationFilter](arguments#nationfilter)<br>A filter for nations allowed to receive this grant<br>Use your alliance link for all nations<br>See: <br>(A comma separated list of filters (can include nations and alliances))<br><code>&lt;project&gt;</code> - [Project](arguments#project)<br>The project to grant<br>(A project name. Replace spaces with <code>_</code>. See: <a href="https://politicsandwar.com/nation/projects/"><a href="https://politicsandwar.com/nation/projects/">https://politicsandwar.com/nation/projects/</a></a>)<br><code>[-e econRole]</code> - [Role](arguments#role)<br>The role that can grant this template to others<br>Defaults to the ECON role (see <code>{prefix}role setalias</code>)<br>(A discord role name or mention)<br><code>[-s selfRole]</code> - [Role](arguments#role)<br>The role that can grant this template to itself<br>Defaults to disabled<br>(A discord role name or mention)<br><code>[-b bracket]</code> - [TaxBracket](arguments#taxbracket)<br>The tax bracket account to use for withdrawals<br>e.g. For a growth circle<br>Defaults to None<br>See: <br>(A tax id or url)<br><code>[-r useReceiverBracket]</code> - [boolean](arguments#boolean)<br>If the receiver&apos;s tax bracket is used as the tax bracket account<br>Defaults to false<br>Alternative to <code>bracket</code><br><code>[-mt maxTotal]</code> - [Integer](arguments#integer)<br>Global grants allowed for this template<br>Defaults to unlimited<br>(A whole number)<br><code>[-md maxDay]</code> - [Integer](arguments#integer)<br>Grants allowed for this template per day<br>Defaults to unlimited<br>(A whole number)<br><code>[-mgd maxGranterDay]</code> - [Integer](arguments#integer)<br>Grants allowed for this template per day by the same sender<br>Defaults to unlimited<br>(A whole number)<br><code>[-mgt maxGranterTotal]</code> - [Integer](arguments#integer)<br>Grants allowed for this template by the same sender<br>Defaults to unlimited<br>(A whole number)<br><code>[-expire expireTime]</code> - [Long[Timediff]](arguments#longtimediff)<br>Add a default expiry time to grants sent via this template<br>e.g. 60d<br>The granter can specify an expiry shorter than this value<br>(A time difference or unix timestamp which will resolve as a difference relative to the current date)<br><code>[-decay decayTime]</code> - [Long[Timediff]](arguments#longtimediff)<br>Add a default decaying expiry time to grants sent via this template<br>e.g. 60d<br>The granter can specify an expiry shorter than this value<br>(A time difference or unix timestamp which will resolve as a difference relative to the current date)<br><code>[-ignore allowIgnore]</code> - [boolean](arguments#boolean)<br>Do not include grants in member balances by default<br>Defaults to false<br><code>[-f force]</code> - [boolean](arguments#boolean)</p>

---

</details>

| :books:  Create a new raws grant template |
|-|

<details><summary><bold><kbd>/grant_template create raws</kbd><br></bold></summary><p>Create a new raws grant template</p><p><strong>Arguments:</strong></p><p><code>&lt;name&gt;</code> - [String](arguments#string)<br>The name of the template<br>Alphanumerical<br>(A single line of text)<br><code>&lt;allowedRecipients&gt;</code> - [NationFilter](arguments#nationfilter)<br>A filter for nations allowed to receive this grant<br>Use your alliance link for all nations<br>See: <br>(A comma separated list of filters (can include nations and alliances))<br><code>&lt;days&gt;</code> - [long](arguments#long)<br>Allow disbursing raw resources to run cities for up to a number of days<br>(A whole number)<br><code>[-o overdrawPercent]</code> - [Long](arguments#long)<br>Allow oversupply of resources by a certain percent<br>Defaults to: 20 (percent)<br>(A whole number)<br><code>[-e econRole]</code> - [Role](arguments#role)<br>The role that can grant this template to others<br>Defaults to the ECON role (see <code>{prefix}role setalias</code>)<br>(A discord role name or mention)<br><code>[-s selfRole]</code> - [Role](arguments#role)<br>The role that can grant this template to itself<br>Defaults to disabled<br>(A discord role name or mention)<br><code>[-b bracket]</code> - [TaxBracket](arguments#taxbracket)<br>The tax bracket account to use for withdrawals<br>e.g. For a growth circle<br>Defaults to None<br>See: <br>(A tax id or url)<br><code>[-r useReceiverBracket]</code> - [boolean](arguments#boolean)<br>If the receiver&apos;s tax bracket is used as the tax bracket account<br>Defaults to false<br>Alternative to <code>bracket</code><br><code>[-mt maxTotal]</code> - [Integer](arguments#integer)<br>Global grants allowed for this template<br>Defaults to unlimited<br>(A whole number)<br><code>[-md maxDay]</code> - [Integer](arguments#integer)<br>Grants allowed for this template per day<br>Defaults to unlimited<br>(A whole number)<br><code>[-mgd maxGranterDay]</code> - [Integer](arguments#integer)<br>Grants allowed for this template per day by the same sender<br>Defaults to unlimited<br>(A whole number)<br><code>[-mgt maxGranterTotal]</code> - [Integer](arguments#integer)<br>Grants allowed for this template by the same sender<br>Defaults to unlimited<br>(A whole number)<br><code>[-expire expireTime]</code> - [Long[Timediff]](arguments#longtimediff)<br>Add a default expiry time to grants sent via this template<br>e.g. 60d<br>The granter can specify an expiry shorter than this value<br>(A time difference or unix timestamp which will resolve as a difference relative to the current date)<br><code>[-decay decayTime]</code> - [Long[Timediff]](arguments#longtimediff)<br>Add a default decaying expiry time to grants sent via this template<br>e.g. 60d<br>The granter can specify an expiry shorter than this value<br>(A time difference or unix timestamp which will resolve as a difference relative to the current date)<br><code>[-ignore allowIgnore]</code> - [boolean](arguments#boolean)<br>Do not include grants in member balances by default<br>Defaults to false<br><code>[-repeat repeatable_time]</code> - [Long[Timediff]](arguments#longtimediff)<br>If the template can only sent to the same receiver once<br>Defaults to 1d<br>(A time difference or unix timestamp which will resolve as a difference relative to the current date)<br><code>[-f force]</code> - [boolean](arguments#boolean)</p>

---

</details>

| :books:  Create a new warchest grant template |
|-|

<details><summary><bold><kbd>/grant_template create warchest</kbd><br></bold></summary><p>Create a new warchest grant template</p><p><strong>Arguments:</strong></p><p><code>&lt;name&gt;</code> - [String](arguments#string)<br>The name of the template<br>Alphanumerical<br>(A single line of text)<br><code>&lt;allowedRecipients&gt;</code> - [NationFilter](arguments#nationfilter)<br>A filter for nations allowed to receive this grant<br>Use your alliance link for all nations<br>See: <br>(A comma separated list of filters (can include nations and alliances))<br><code>[-a allowancePerCity]</code> - [Map](arguments#mapresourcetype-double)<br>The warchest allowed to grant (per city)<br>Defaults to the guild setting: <code>WARCHEST_PER_CITY</code><br>(A comma separated list of resources and their amounts)<br><code>[-t trackDays]</code> - [Long](arguments#long)<br>Allow granting warchest if they have not received it in the past number of days<br>(A whole number)<br><code>[-c subtractExpenditure]</code> - [boolean](arguments#boolean)<br>Allow granting warchest that has been consumed in war<br><code>[-o overdrawPercent]</code> - [Long](arguments#long)<br>Allow granting a certain percent above the allowance to account for unintended losses (e.g. looting)<br>Defaults to 0 (percent)<br>(A whole number)<br><code>[-e econRole]</code> - [Role](arguments#role)<br>The role that can grant this template to others<br>Defaults to the ECON role (see <code>{prefix}role setalias</code>)<br>(A discord role name or mention)<br><code>[-s selfRole]</code> - [Role](arguments#role)<br>The role that can grant this template to itself<br>Defaults to disabled<br>(A discord role name or mention)<br><code>[-b bracket]</code> - [TaxBracket](arguments#taxbracket)<br>The tax bracket account to use for withdrawals<br>e.g. For a growth circle<br>Defaults to None<br>See: <br>(A tax id or url)<br><code>[-r useReceiverBracket]</code> - [boolean](arguments#boolean)<br>If the receiver&apos;s tax bracket is used as the tax bracket account<br>Defaults to false<br>Alternative to <code>bracket</code><br><code>[-mt maxTotal]</code> - [Integer](arguments#integer)<br>Global grants allowed for this template<br>Defaults to unlimited<br>(A whole number)<br><code>[-md maxDay]</code> - [Integer](arguments#integer)<br>Grants allowed for this template per day<br>Defaults to unlimited<br>(A whole number)<br><code>[-mgd maxGranterDay]</code> - [Integer](arguments#integer)<br>Grants allowed for this template per day by the same sender<br>Defaults to unlimited<br>(A whole number)<br><code>[-mgt maxGranterTotal]</code> - [Integer](arguments#integer)<br>Grants allowed for this template by the same sender<br>Defaults to unlimited<br>(A whole number)<br><code>[-expire expireTime]</code> - [Long[Timediff]](arguments#longtimediff)<br>Add a default expiry time to grants sent via this template<br>e.g. 60d<br>The granter can specify an expiry shorter than this value<br>(A time difference or unix timestamp which will resolve as a difference relative to the current date)<br><code>[-decay decayTime]</code> - [Long[Timediff]](arguments#longtimediff)<br>Add a default decaying expiry time to grants sent via this template<br>e.g. 60d<br>The granter can specify an expiry shorter than this value<br>(A time difference or unix timestamp which will resolve as a difference relative to the current date)<br><code>[-ignore allowIgnore]</code> - [boolean](arguments#boolean)<br>Do not include grants in member balances by default<br>Defaults to false<br><code>[-repeat repeatable_time]</code> - [Long[Timediff]](arguments#longtimediff)<br>If the template can be sent to the same receiver multiple times<br>Defaults to 1d<br>(A time difference or unix timestamp which will resolve as a difference relative to the current date)<br><code>[-f force]</code> - [boolean](arguments#boolean)</p>

---

</details>

# Enabling or disabling a template

Templates are disabled by default

| :books:  Set a disabled grant template as enabled |
|-|

<details><summary><bold><kbd>/grant_template enable</kbd><br></bold></summary><p>Set a disabled grant template as enabled</p><p><strong>Arguments:</strong></p><p><code>&lt;template&gt;</code> - [AGrantTemplate](arguments#agranttemplate)<br>The name of a created grant template</p>

---

</details>

| :books:  Set an active grant template as disabled |
|-|

<details><summary><bold><kbd>/grant_template disable</kbd><br></bold></summary><p>Set an active grant template as disabled</p><p><strong>Arguments:</strong></p><p><code>&lt;template&gt;</code> - [AGrantTemplate](arguments#agranttemplate)<br>The name of a created grant template<br><code>[-f force]</code> - [boolean](arguments#boolean)</p>

---

</details>

# Listing your template

| :books:  List all grant templates for the specified category |
|-|

<details><summary><bold><kbd>/grant_template list</kbd><br></bold></summary><p>List all grant templates for the specified category</p><p><strong>Arguments:</strong></p><p><code>[category]</code> - [TemplateTypes](arguments#templatetypes)<br>The category of templates to list<br>Defaults to all categories<br>(A category for a grant template)<br><code>[-d listDisabled]</code> - [boolean](arguments#boolean)<br>List the disabled grant templates</p>

---

</details>

# Viewing, copying and editing a template

| :books:  Full information about a grant template |
|-|

<details><summary><bold><kbd>/grant_template info</kbd><br></bold></summary><p>Full information about a grant template</p><p><strong>Arguments:</strong></p><p><code>&lt;template&gt;</code> - [AGrantTemplate](arguments#agranttemplate)<br>The name of a created grant template<br><code>[receiver]</code> - [DBNation](arguments#dbnation)<br>View additional info related to granting the template to this nation<br>Such as cost/eligability<br>(nation id, name or url)<br><code>[value]</code> - [String](arguments#string)<br>The value to provide to the grant template<br>Such as:<br>- Number (infra, land, grant, city, raws)<br>- City build json (build)<br>- Resources (warchest)<br>(A single line of text)<br><code>[-e show_command]</code> - [boolean](arguments#boolean)<br>Show the command used to create this template<br>i.e. If you want to copy or recreate the template</p>

---

</details>

## Copying or Editing a template

Use the `show_command: True` argument to get the creation command

Modify the command to edit, use a new template name to create a copy.


`/grant_template info template: YOUR_TEMPLATE show_command: True`

# Deleting a template

| :books:  Delete a grant template |
|-|

<details><summary><bold><kbd>/grant_template delete</kbd><br></bold></summary><p>Delete a grant template</p><p><strong>Arguments:</strong></p><p><code>&lt;template&gt;</code> - [AGrantTemplate](arguments#agranttemplate)<br>The name of a created grant template<br><code>[-f force]</code> - [boolean](arguments#boolean)</p>

---

</details>

# Requirements

The following is a list of requirement messages for each grant type.
- Default requirements apply to all grant templates
- `[Optional]` Requirements act as warnings, and can be sent after confirmation

<details><summary>Default Requirements</summary><ul><li>Nation must match: <code>{filter}</code></li><li>Grant template must NOT be disabled: </li><li>Must NOT exceed grant limit of: <code>{max_total}</code> total grants for this template</li><li>Must NOT exceed grant limit of: <code>{max_day}</code> grants per day for this template</li><li>Must NOT exceed grant limit of: <code>{max_granter_total}</code> total grants sent from sender</li><li>Must NOT exceed grant limit of: <code>{max_granter_day}</code> grants per day sent from sender</li><li>Nation must NOT receive a grant template twice (when <code>repeatable: false</code>)</li><li>Nation must be verified: </li><li>Nation must be in an alliance</li><li>Nation must be a member of an alliance</li><li>Nation must NOT be in VM</li><li>Nation must NOT be gray</li><li>Nation must be in the alliance id: <code>{allianceids}</code></li><li>Nation must NOT be added to setting: <code>GRANT_TEMPLATE_BLACKLIST</code></li><li>Nation must be active in past 24h</li><li>Nation must have 10d seniority</li><li><strong>[Optional]</strong> Nation must NOT be close to being beiged (&lt;30 resistance after attacks)</li><li>Nation must NOT be blockaded</li><li>Nation must NOT receive a transfer whilst this grant is being sent. Please try again</li></ul></details>

<details><summary>CITY Requirements</summary><ul><li>Nation must match: <code>{filter}</code></li><li>Grant template must NOT be disabled: </li><li>Must NOT exceed grant limit of: <code>{max_total}</code> total grants for this template</li><li>Must NOT exceed grant limit of: <code>{max_day}</code> grants per day for this template</li><li>Must NOT exceed grant limit of: <code>{max_granter_total}</code> total grants sent from sender</li><li>Must NOT exceed grant limit of: <code>{max_granter_day}</code> grants per day sent from sender</li><li>Nation must NOT receive a grant template twice (when <code>repeatable: false</code>)</li><li>Nation must be verified: </li><li>Nation must be in an alliance</li><li>Nation must be a member of an alliance</li><li>Nation must NOT be in VM</li><li>Nation must NOT be gray</li><li>Nation must be in the alliance id: <code>{allianceids}</code></li><li>Nation must NOT be added to setting: <code>GRANT_TEMPLATE_BLACKLIST</code></li><li>Nation must be active in past 24h</li><li>Nation must have 10d seniority</li><li><strong>[Optional]</strong> Nation must NOT be close to being beiged (&lt;30 resistance after attacks)</li><li>Nation must NOT be blockaded</li><li>Nation must NOT receive a transfer whilst this grant is being sent. Please try again</li></ul></details>

<details><summary>PROJECT Requirements</summary><ul><li>Must NOT have a project timer</li><li>Must not have received a transfer for <code>{project}</code> already</li><li>Has NOT received a project grant in the past 10 days</li><li>Nation does NOT have the project <code>{project}</code></li><li>Requires the projects: <code>{required_projects}</code></li><li>Project requires at most <code>{max_cities}</code> cities</li><li>Project requires at least <code>{min_cities}</code> cities</li><li><strong>[Optional]</strong> Domestic policy must be <code>TECHNOLOGICAL_ADVANCEMENT</code></li></ul></details>

<details><summary>INFRA Requirements</summary><ul><li>Infra granted must NOT exceed: <code>{level}</code></li><li>Requires 0 wars against nations stronger or with NRF/MLP</li><li><strong>[Optional]</strong> Requires the project: <code>CENTER_FOR_CIVIL_ENGINEERING</code></li><li><strong>[Optional]</strong> Requires the project: <code>ADVANCED_ENGINEERING_CORPS</code></li><li>Requires domestic policy to be <code>URBANIZATION</code></li><li><strong>[Optional]</strong> Nation must have purchased a city in the past 10 days (when <code>onlyNewCities: True</code>)</li></ul></details>

<details><summary>LAND Requirements</summary><ul><li>Land granted must NOT exceed: <code>{level}</code></li><li><strong>[Optional]</strong> Requires the project: <code>ARABLE_LAND_AGENCY</code></li><li><strong>[Optional]</strong> Requires the project: <code>ADVANCED_ENGINEERING_CORPS</code></li><li><strong>[Optional]</strong> Must have purchased a city in the past 10 days (when <code>onlyNewCities: True</code>)</li><li><strong>[Optional]</strong> Requires domestic policy to be <code>RAPID_EXPANSION</code></li></ul></details>

<details><summary>BUILD Requirements</summary><ul><li>Build must NOT have more than 80 buildings (4k infra)</li><li><strong>[Optional]</strong> Must have purchased a city in the past 10 days (when <code>onlyNewCities: True</code>)</li><li>Nation must NOT have received a new city build grant (when <code>repeatable: False</code>)</li><li>Cannot build in {continent}</li></ul></details>

<details><summary>WARCHEST Requirements</summary><ul><li>Amount must NOT be negative: <code>{amount}</code></li><li>Amount must NOT exceed remaining allowance: <code>{amount}</code> &gt; <code>{allowance_remaining}</code></li></ul></details>

<details><summary>RAWS Requirements</summary><ul><li>Days granted must NOT exceed: <code>{days}</code></li></ul></details>