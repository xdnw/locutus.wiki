- Create grant templates for specified changes to a nation.
- Set which nations can receive a grant for a template, using any nation filter
- Default restrictions to prevent repeated or unnecessary grants
- Configurable roles needed to grant a template to others, or themselves
- Absolute and time based global and per template grant allowances.
- Configurable grant expiry and tax account

# Template Types

Note: warchest grants not implemented yet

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


| :books:  Create a new city grant template |
|-|

<details><summary><bold><kbd>/grant_template create city</kbd><br></bold></summary><p>Create a new city grant template</p><p><strong>Arguments:</strong></p><p><code>&lt;name&gt;</code> - <a href="https://t.ly/maKT#string">String</a></p><blockquote>The name of the template<br>Alphanumerical<br>(A single line of text)<br></blockquote><p><code>&lt;allowedRecipients&gt;</code> - <a href="https://t.ly/maKT#nationfilter">NationFilter</a></p><blockquote>A filter for nations allowed to receive this grant<br>Use your alliance link for all nations<br>See: <br>(A comma separated list of filters (can include nations and alliances))<br></blockquote><p><code>&lt;minCity&gt;</code> - <a href="https://t.ly/maKT#integer">Integer</a></p><blockquote>The minimum city range allowed to receive grants<br>(A whole number)<br></blockquote><p><code>&lt;maxCity&gt;</code> - <a href="https://t.ly/maKT#integer">Integer</a></p><blockquote>The maximum city allowed to grant up to<br>(A whole number)<br></blockquote><p><code>[-e econRole]</code> - <a href="https://t.ly/maKT#role">Role</a></p><blockquote>The role that can grant this template to others<br>Defaults to the ECON role (see `{prefix}role setalias`)<br>(A discord role name or mention)<br></blockquote><p><code>[-s selfRole]</code> - <a href="https://t.ly/maKT#role">Role</a></p><blockquote>The role that can grant this template to itself<br>Defaults to disabled<br>(A discord role name or mention)<br></blockquote><p><code>[-b bracket]</code> - <a href="https://t.ly/maKT#taxbracket">TaxBracket</a></p><blockquote>The tax bracket account to use for withdrawals<br>e.g. For a growth circle<br>Defaults to None<br>See: <br>(A tax id or url)<br></blockquote><p><code>[-r useReceiverBracket]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><blockquote>If the receiver&apos;s tax bracket is used as the tax bracket account<br>Defaults to false<br>Alternative to `bracket`<br></blockquote><p><code>[-mt maxTotal]</code> - <a href="https://t.ly/maKT#integer">Integer</a></p><blockquote>Global grants allowed for this template<br>Defaults to unlimited<br>(A whole number)<br></blockquote><p><code>[-md maxDay]</code> - <a href="https://t.ly/maKT#integer">Integer</a></p><blockquote>Grants allowed for this template per day<br>Defaults to unlimited<br>(A whole number)<br></blockquote><p><code>[-mgd maxGranterDay]</code> - <a href="https://t.ly/maKT#integer">Integer</a></p><blockquote>Grants allowed for this template per day by the same sender<br>Defaults to unlimited<br>(A whole number)<br></blockquote><p><code>[-mgt maxGranterTotal]</code> - <a href="https://t.ly/maKT#integer">Integer</a></p><blockquote>Grants allowed for this template by the same sender<br>Defaults to unlimited<br>(A whole number)<br></blockquote><p><code>[-expire allowExpire]</code> - <a href="https://t.ly/maKT#longtimediff">Long[Timediff]</a></p><blockquote>Add a default expiry time to grants sent via this template<br>e.g. 60d<br>The granter can specify an expiry shorter than this value<br>(A time difference or unix timestamp which will resolve as a difference relative to the current date)<br></blockquote><p><code>[-ignore allowIgnore]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><blockquote>Do not include grants in member balances by default<br>Defaults to false<br></blockquote><p><code>[-f force]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p>

---

</details>

| :books:  Create a new build grant template |
|-|

<details><summary><bold><kbd>/grant_template create build</kbd><br></bold></summary><p>Create a new build grant template</p><p><strong>Arguments:</strong></p><p><code>&lt;name&gt;</code> - <a href="https://t.ly/maKT#string">String</a></p><blockquote>The name of the template<br>Alphanumerical<br>(A single line of text)<br></blockquote><p><code>&lt;allowedRecipients&gt;</code> - <a href="https://t.ly/maKT#nationfilter">NationFilter</a></p><blockquote>A filter for nations allowed to receive this grant<br>Use your alliance link for all nations<br>See: <br>(A comma separated list of filters (can include nations and alliances))<br></blockquote><p><code>[-c build]</code> - <a href="https://t.ly/maKT#citybuild">CityBuild</a></p><blockquote>Only grant this specific city build<br>Defaults to allow any city build<br>(City build json or url)<br></blockquote><p><code>[-m mmr]</code> - <a href="https://t.ly/maKT#mmrint">MMRInt</a></p><blockquote>The MMR required for grants via this template<br>(4 whole numbers representing barracks,factory,hangar,drydock)<br></blockquote><p><code>[-o only_new_cities]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><blockquote>Only allow granting builds for new cities<br>(Past 10 days)<br></blockquote><p><code>[-t allow_after_days]</code> - <a href="https://t.ly/maKT#integer">Integer</a></p><blockquote>Allow grants to cities that have not received a build in the past X days<br>Defaults to no limit<br>(A whole number)<br></blockquote><p><code>[-a allow_after_offensive]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><blockquote>Allow sending to cities after the receiver has had an offensive war<br>e.g. For for switching builds after a counter<br>Defaults to False<br></blockquote><p><code>[-i allow_after_infra]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><blockquote>Allow sending to cities where infrastructure has been damaged<br>Defaults to False<br></blockquote><p><code>[-aa allow_all]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><blockquote>Always allow granting (even if they have received another city build grant)<br></blockquote><p><code>[-lp allow_after_land_or_project]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><blockquote>Allow granting after purchasing land or a project<br>Defaults to False<br></blockquote><p><code>[-e econRole]</code> - <a href="https://t.ly/maKT#role">Role</a></p><blockquote>The role that can grant this template to others<br>Defaults to the ECON role (see `{prefix}role setalias`)<br>(A discord role name or mention)<br></blockquote><p><code>[-s selfRole]</code> - <a href="https://t.ly/maKT#role">Role</a></p><blockquote>The role that can grant this template to itself<br>Defaults to disabled<br>(A discord role name or mention)<br></blockquote><p><code>[-b bracket]</code> - <a href="https://t.ly/maKT#taxbracket">TaxBracket</a></p><blockquote>The tax bracket account to use for withdrawals<br>e.g. For a growth circle<br>Defaults to None<br>See: <br>(A tax id or url)<br></blockquote><p><code>[-r useReceiverBracket]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><blockquote>If the receiver&apos;s tax bracket is used as the tax bracket account<br>Defaults to false<br>Alternative to `bracket`<br></blockquote><p><code>[-mt maxTotal]</code> - <a href="https://t.ly/maKT#integer">Integer</a></p><blockquote>Global grants allowed for this template<br>Defaults to unlimited<br>(A whole number)<br></blockquote><p><code>[-md maxDay]</code> - <a href="https://t.ly/maKT#integer">Integer</a></p><blockquote>Grants allowed for this template per day<br>Defaults to unlimited<br>(A whole number)<br></blockquote><p><code>[-mgd maxGranterDay]</code> - <a href="https://t.ly/maKT#integer">Integer</a></p><blockquote>Grants allowed for this template per day by the same sender<br>Defaults to unlimited<br>(A whole number)<br></blockquote><p><code>[-mgt maxGranterTotal]</code> - <a href="https://t.ly/maKT#integer">Integer</a></p><blockquote>Grants allowed for this template by the same sender<br>Defaults to unlimited<br>(A whole number)<br></blockquote><p><code>[-expire allowExpire]</code> - <a href="https://t.ly/maKT#longtimediff">Long[Timediff]</a></p><blockquote>Add a default expiry time to grants sent via this template<br>e.g. 60d<br>The granter can specify an expiry shorter than this value<br>(A time difference or unix timestamp which will resolve as a difference relative to the current date)<br></blockquote><p><code>[-ignore allowIgnore]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><blockquote>Do not include grants in member balances by default<br>Defaults to false<br></blockquote><p><code>[-repeat repeatable]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><blockquote>If the template can be sent to the same receiver multiple times<br></blockquote><p><code>[-f force]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p>

---

</details>

| :books:  Create a new infra grant template |
|-|

<details><summary><bold><kbd>/grant_template create infra</kbd><br></bold></summary><p>Create a new infra grant template</p><p><strong>Arguments:</strong></p><p><code>&lt;name&gt;</code> - <a href="https://t.ly/maKT#string">String</a></p><blockquote>The name of the template<br>Alphanumerical<br>(A single line of text)<br></blockquote><p><code>&lt;allowedRecipients&gt;</code> - <a href="https://t.ly/maKT#nationfilter">NationFilter</a></p><blockquote>A filter for nations allowed to receive this grant<br>Use your alliance link for all nations<br>See: <br>(A comma separated list of filters (can include nations and alliances))<br></blockquote><p><code>&lt;level&gt;</code> - <a href="https://t.ly/maKT#integer">Integer</a></p><blockquote>The infra level allowed to grant to<br>(A whole number)<br></blockquote><p><code>[-n onlyNewCities]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><blockquote>Only allow grants to new cities (past 10 days)<br>Defaults to false<br></blockquote><p><code>[-o requireNOffensives]</code> - <a href="https://t.ly/maKT#integer">Integer</a></p><blockquote>Require N offensive wars before allowing infra grants<br>(A whole number)<br></blockquote><p><code>[-a allowRebuild]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><blockquote>Allow granting infra to cities that have received a grant in the past provided it has received damage<br></blockquote><p><code>[-e econRole]</code> - <a href="https://t.ly/maKT#role">Role</a></p><blockquote>The role that can grant this template to others<br>Defaults to the ECON role (see `{prefix}role setalias`)<br>(A discord role name or mention)<br></blockquote><p><code>[-s selfRole]</code> - <a href="https://t.ly/maKT#role">Role</a></p><blockquote>The role that can grant this template to itself<br>Defaults to disabled<br>(A discord role name or mention)<br></blockquote><p><code>[-b bracket]</code> - <a href="https://t.ly/maKT#taxbracket">TaxBracket</a></p><blockquote>The tax bracket account to use for withdrawals<br>e.g. For a growth circle<br>Defaults to None<br>See: <br>(A tax id or url)<br></blockquote><p><code>[-r useReceiverBracket]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><blockquote>If the receiver&apos;s tax bracket is used as the tax bracket account<br>Defaults to false<br>Alternative to `bracket`<br></blockquote><p><code>[-mt maxTotal]</code> - <a href="https://t.ly/maKT#integer">Integer</a></p><blockquote>Global grants allowed for this template<br>Defaults to unlimited<br>(A whole number)<br></blockquote><p><code>[-md maxDay]</code> - <a href="https://t.ly/maKT#integer">Integer</a></p><blockquote>Grants allowed for this template per day<br>Defaults to unlimited<br>(A whole number)<br></blockquote><p><code>[-mgd maxGranterDay]</code> - <a href="https://t.ly/maKT#integer">Integer</a></p><blockquote>Grants allowed for this template per day by the same sender<br>Defaults to unlimited<br>(A whole number)<br></blockquote><p><code>[-mgt maxGranterTotal]</code> - <a href="https://t.ly/maKT#integer">Integer</a></p><blockquote>Grants allowed for this template by the same sender<br>Defaults to unlimited<br>(A whole number)<br></blockquote><p><code>[-expire allowExpire]</code> - <a href="https://t.ly/maKT#longtimediff">Long[Timediff]</a></p><blockquote>Add a default expiry time to grants sent via this template<br>e.g. 60d<br>The granter can specify an expiry shorter than this value<br>(A time difference or unix timestamp which will resolve as a difference relative to the current date)<br></blockquote><p><code>[-ignore allowIgnore]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><blockquote>Do not include grants in member balances by default<br>Defaults to false<br></blockquote><p><code>[-repeat repeatable]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><blockquote>If the template can be sent to the same receiver multiple times<br></blockquote><p><code>[-f force]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p>

---

</details>

| :books:  Create a new land grant template |
|-|

<details><summary><bold><kbd>/grant_template create land</kbd><br></bold></summary><p>Create a new land grant template</p><p><strong>Arguments:</strong></p><p><code>&lt;name&gt;</code> - <a href="https://t.ly/maKT#string">String</a></p><blockquote>The name of the template<br>Alphanumerical<br>(A single line of text)<br></blockquote><p><code>&lt;allowedRecipients&gt;</code> - <a href="https://t.ly/maKT#nationfilter">NationFilter</a></p><blockquote>A filter for nations allowed to receive this grant<br>Use your alliance link for all nations<br>See: <br>(A comma separated list of filters (can include nations and alliances))<br></blockquote><p><code>&lt;level&gt;</code> - <a href="https://t.ly/maKT#integer">Integer</a></p><blockquote>The land level to grant up to (inclusive)<br>(A whole number)<br></blockquote><p><code>[-n onlyNewCities]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><blockquote>Only allow grants to new cities (past 10 days)<br></blockquote><p><code>[-e econRole]</code> - <a href="https://t.ly/maKT#role">Role</a></p><blockquote>The role that can grant this template to others<br>Defaults to the ECON role (see `{prefix}role setalias`)<br>(A discord role name or mention)<br></blockquote><p><code>[-s selfRole]</code> - <a href="https://t.ly/maKT#role">Role</a></p><blockquote>The role that can grant this template to itself<br>Defaults to disabled<br>(A discord role name or mention)<br></blockquote><p><code>[-b bracket]</code> - <a href="https://t.ly/maKT#taxbracket">TaxBracket</a></p><blockquote>The tax bracket account to use for withdrawals<br>e.g. For a growth circle<br>Defaults to None<br>See: <br>(A tax id or url)<br></blockquote><p><code>[-r useReceiverBracket]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><blockquote>If the receiver&apos;s tax bracket is used as the tax bracket account<br>Defaults to false<br>Alternative to `bracket`<br></blockquote><p><code>[-mt maxTotal]</code> - <a href="https://t.ly/maKT#integer">Integer</a></p><blockquote>Global grants allowed for this template<br>Defaults to unlimited<br>(A whole number)<br></blockquote><p><code>[-md maxDay]</code> - <a href="https://t.ly/maKT#integer">Integer</a></p><blockquote>Grants allowed for this template per day<br>Defaults to unlimited<br>(A whole number)<br></blockquote><p><code>[-mgd maxGranterDay]</code> - <a href="https://t.ly/maKT#integer">Integer</a></p><blockquote>Grants allowed for this template per day by the same sender<br>Defaults to unlimited<br>(A whole number)<br></blockquote><p><code>[-mgt maxGranterTotal]</code> - <a href="https://t.ly/maKT#integer">Integer</a></p><blockquote>Grants allowed for this template by the same sender<br>Defaults to unlimited<br>(A whole number)<br></blockquote><p><code>[-expire allowExpire]</code> - <a href="https://t.ly/maKT#longtimediff">Long[Timediff]</a></p><blockquote>Add a default expiry time to grants sent via this template<br>e.g. 60d<br>The granter can specify an expiry shorter than this value<br>(A time difference or unix timestamp which will resolve as a difference relative to the current date)<br></blockquote><p><code>[-ignore allowIgnore]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><blockquote>Do not include grants in member balances by default<br>Defaults to false<br></blockquote><p><code>[-repeat repeatable]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><blockquote>If the template can be sent to the same receiver multiple times<br></blockquote><p><code>[-f force]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p>

---

</details>

| :books:  Create a new project grant template |
|-|

<details><summary><bold><kbd>/grant_template create project</kbd><br></bold></summary><p>Create a new project grant template</p><p><strong>Arguments:</strong></p><p><code>&lt;name&gt;</code> - <a href="https://t.ly/maKT#string">String</a></p><blockquote>The name of the template<br>Alphanumerical<br>(A single line of text)<br></blockquote><p><code>&lt;allowedRecipients&gt;</code> - <a href="https://t.ly/maKT#nationfilter">NationFilter</a></p><blockquote>A filter for nations allowed to receive this grant<br>Use your alliance link for all nations<br>See: <br>(A comma separated list of filters (can include nations and alliances))<br></blockquote><p><code>&lt;project&gt;</code> - <a href="https://t.ly/maKT#project">Project</a></p><blockquote>The project to grant<br>(A project name. Replace spaces with `_`. See: )<br></blockquote><p><code>[-e econRole]</code> - <a href="https://t.ly/maKT#role">Role</a></p><blockquote>The role that can grant this template to others<br>Defaults to the ECON role (see `{prefix}role setalias`)<br>(A discord role name or mention)<br></blockquote><p><code>[-s selfRole]</code> - <a href="https://t.ly/maKT#role">Role</a></p><blockquote>The role that can grant this template to itself<br>Defaults to disabled<br>(A discord role name or mention)<br></blockquote><p><code>[-b bracket]</code> - <a href="https://t.ly/maKT#taxbracket">TaxBracket</a></p><blockquote>The tax bracket account to use for withdrawals<br>e.g. For a growth circle<br>Defaults to None<br>See: <br>(A tax id or url)<br></blockquote><p><code>[-r useReceiverBracket]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><blockquote>If the receiver&apos;s tax bracket is used as the tax bracket account<br>Defaults to false<br>Alternative to `bracket`<br></blockquote><p><code>[-mt maxTotal]</code> - <a href="https://t.ly/maKT#integer">Integer</a></p><blockquote>Global grants allowed for this template<br>Defaults to unlimited<br>(A whole number)<br></blockquote><p><code>[-md maxDay]</code> - <a href="https://t.ly/maKT#integer">Integer</a></p><blockquote>Grants allowed for this template per day<br>Defaults to unlimited<br>(A whole number)<br></blockquote><p><code>[-mgd maxGranterDay]</code> - <a href="https://t.ly/maKT#integer">Integer</a></p><blockquote>Grants allowed for this template per day by the same sender<br>Defaults to unlimited<br>(A whole number)<br></blockquote><p><code>[-mgt maxGranterTotal]</code> - <a href="https://t.ly/maKT#integer">Integer</a></p><blockquote>Grants allowed for this template by the same sender<br>Defaults to unlimited<br>(A whole number)<br></blockquote><p><code>[-expire allowExpire]</code> - <a href="https://t.ly/maKT#longtimediff">Long[Timediff]</a></p><blockquote>Add a default expiry time to grants sent via this template<br>e.g. 60d<br>The granter can specify an expiry shorter than this value<br>(A time difference or unix timestamp which will resolve as a difference relative to the current date)<br></blockquote><p><code>[-ignore allowIgnore]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><blockquote>Do not include grants in member balances by default<br>Defaults to false<br></blockquote><p><code>[-f force]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p>

---

</details>

| :books:  Create a new raws grant template |
|-|

<details><summary><bold><kbd>/grant_template create raws</kbd><br></bold></summary><p>Create a new raws grant template</p><p><strong>Arguments:</strong></p><p><code>&lt;name&gt;</code> - <a href="https://t.ly/maKT#string">String</a></p><blockquote>The name of the template<br>Alphanumerical<br>(A single line of text)<br></blockquote><p><code>&lt;allowedRecipients&gt;</code> - <a href="https://t.ly/maKT#nationfilter">NationFilter</a></p><blockquote>A filter for nations allowed to receive this grant<br>Use your alliance link for all nations<br>See: <br>(A comma separated list of filters (can include nations and alliances))<br></blockquote><p><code>&lt;days&gt;</code> - <a href="https://t.ly/maKT#long">long</a></p><blockquote>Allow disbursing raw resources to run cities for up to a number of days<br>(A whole number)<br></blockquote><p><code>[-o overdrawPercent]</code> - <a href="https://t.ly/maKT#long">Long</a></p><blockquote>Allow oversupply of resources by a certain percent<br>Defaults to: 20 (percent)<br>(A whole number)<br></blockquote><p><code>[-e econRole]</code> - <a href="https://t.ly/maKT#role">Role</a></p><blockquote>The role that can grant this template to others<br>Defaults to the ECON role (see `{prefix}role setalias`)<br>(A discord role name or mention)<br></blockquote><p><code>[-s selfRole]</code> - <a href="https://t.ly/maKT#role">Role</a></p><blockquote>The role that can grant this template to itself<br>Defaults to disabled<br>(A discord role name or mention)<br></blockquote><p><code>[-b bracket]</code> - <a href="https://t.ly/maKT#taxbracket">TaxBracket</a></p><blockquote>The tax bracket account to use for withdrawals<br>e.g. For a growth circle<br>Defaults to None<br>See: <br>(A tax id or url)<br></blockquote><p><code>[-r useReceiverBracket]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><blockquote>If the receiver&apos;s tax bracket is used as the tax bracket account<br>Defaults to false<br>Alternative to `bracket`<br></blockquote><p><code>[-mt maxTotal]</code> - <a href="https://t.ly/maKT#integer">Integer</a></p><blockquote>Global grants allowed for this template<br>Defaults to unlimited<br>(A whole number)<br></blockquote><p><code>[-md maxDay]</code> - <a href="https://t.ly/maKT#integer">Integer</a></p><blockquote>Grants allowed for this template per day<br>Defaults to unlimited<br>(A whole number)<br></blockquote><p><code>[-mgd maxGranterDay]</code> - <a href="https://t.ly/maKT#integer">Integer</a></p><blockquote>Grants allowed for this template per day by the same sender<br>Defaults to unlimited<br>(A whole number)<br></blockquote><p><code>[-mgt maxGranterTotal]</code> - <a href="https://t.ly/maKT#integer">Integer</a></p><blockquote>Grants allowed for this template by the same sender<br>Defaults to unlimited<br>(A whole number)<br></blockquote><p><code>[-expire allowExpire]</code> - <a href="https://t.ly/maKT#longtimediff">Long[Timediff]</a></p><blockquote>Add a default expiry time to grants sent via this template<br>e.g. 60d<br>The granter can specify an expiry shorter than this value<br>(A time difference or unix timestamp which will resolve as a difference relative to the current date)<br></blockquote><p><code>[-ignore allowIgnore]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><blockquote>Do not include grants in member balances by default<br>Defaults to false<br></blockquote><p><code>[-repeat nonRepeatable]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><blockquote>If the template can only sent to the same receiver once<br></blockquote><p><code>[-f force]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p>

---

</details>

| :books:  Create a new warchest grant template |
|-|

<details><summary><bold><kbd>/grant_template create warchest</kbd><br></bold></summary><p>Create a new warchest grant template</p><p><strong>Arguments:</strong></p><p><code>&lt;name&gt;</code> - <a href="https://t.ly/maKT#string">String</a></p><blockquote>The name of the template<br>Alphanumerical<br>(A single line of text)<br></blockquote><p><code>&lt;allowedRecipients&gt;</code> - <a href="https://t.ly/maKT#nationfilter">NationFilter</a></p><blockquote>A filter for nations allowed to receive this grant<br>Use your alliance link for all nations<br>See: <br>(A comma separated list of filters (can include nations and alliances))<br></blockquote><p><code>[-a allowancePerCity]</code> - <a href="https://t.ly/maKT#mapresourcetype-double">Map</a></p><blockquote>The warchest allowed to grant (per city)<br>Defaults to the guild setting: `WARCHEST_PER_CITY`<br>(A comma separated list of resources and their amounts)<br></blockquote><p><code>[-t trackDays]</code> - <a href="https://t.ly/maKT#long">long</a></p><blockquote>Allow granting warchest if they have not received it in the past number of days<br>(A whole number)<br></blockquote><p><code>[-c subtractExpenditure]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><blockquote>Allow granting warchest that has been consumed in war<br></blockquote><p><code>[-o overdrawPercent]</code> - <a href="https://t.ly/maKT#long">long</a></p><blockquote>Allow granting a certain percent above the allowance to account for unintended losses (e.g. looting)<br>Defaults to 0 (percent)<br>(A whole number)<br></blockquote><p><code>[-e econRole]</code> - <a href="https://t.ly/maKT#role">Role</a></p><blockquote>The role that can grant this template to others<br>Defaults to the ECON role (see `{prefix}role setalias`)<br>(A discord role name or mention)<br></blockquote><p><code>[-s selfRole]</code> - <a href="https://t.ly/maKT#role">Role</a></p><blockquote>The role that can grant this template to itself<br>Defaults to disabled<br>(A discord role name or mention)<br></blockquote><p><code>[-b bracket]</code> - <a href="https://t.ly/maKT#taxbracket">TaxBracket</a></p><blockquote>The tax bracket account to use for withdrawals<br>e.g. For a growth circle<br>Defaults to None<br>See: <br>(A tax id or url)<br></blockquote><p><code>[-r useReceiverBracket]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><blockquote>If the receiver&apos;s tax bracket is used as the tax bracket account<br>Defaults to false<br>Alternative to `bracket`<br></blockquote><p><code>[-mt maxTotal]</code> - <a href="https://t.ly/maKT#integer">Integer</a></p><blockquote>Global grants allowed for this template<br>Defaults to unlimited<br>(A whole number)<br></blockquote><p><code>[-md maxDay]</code> - <a href="https://t.ly/maKT#integer">Integer</a></p><blockquote>Grants allowed for this template per day<br>Defaults to unlimited<br>(A whole number)<br></blockquote><p><code>[-mgd maxGranterDay]</code> - <a href="https://t.ly/maKT#integer">Integer</a></p><blockquote>Grants allowed for this template per day by the same sender<br>Defaults to unlimited<br>(A whole number)<br></blockquote><p><code>[-mgt maxGranterTotal]</code> - <a href="https://t.ly/maKT#integer">Integer</a></p><blockquote>Grants allowed for this template by the same sender<br>Defaults to unlimited<br>(A whole number)<br></blockquote><p><code>[-expire allowExpire]</code> - <a href="https://t.ly/maKT#longtimediff">Long[Timediff]</a></p><blockquote>Add a default expiry time to grants sent via this template<br>e.g. 60d<br>The granter can specify an expiry shorter than this value<br>(A time difference or unix timestamp which will resolve as a difference relative to the current date)<br></blockquote><p><code>[-ignore allowIgnore]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><blockquote>Do not include grants in member balances by default<br>Defaults to false<br></blockquote><p><code>[-repeat repeatable]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><blockquote>If the template can be sent to the same receiver multiple times<br></blockquote><p><code>[-f force]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p>

---

</details>

# Enabling or disabling a template

Templates are disabled by default

| :books:  Set a disabled grant template as enabled |
|-|

<details><summary><bold><kbd>/grant_template enable</kbd><br></bold></summary><p>Set a disabled grant template as enabled</p><p><strong>Arguments:</strong></p><p><code>&lt;template&gt;</code> - <a href="https://t.ly/maKT#agranttemplate">AGrantTemplate</a></p><blockquote>The name of a created grant template<br></blockquote>

---

</details>

| :books:  Set an active grant template as disabled |
|-|

<details><summary><bold><kbd>/grant_template disable</kbd><br></bold></summary><p>Set an active grant template as disabled</p><p><strong>Arguments:</strong></p><p><code>&lt;template&gt;</code> - <a href="https://t.ly/maKT#agranttemplate">AGrantTemplate</a></p><blockquote>The name of a created grant template<br></blockquote><p><code>[-f force]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p>

---

</details>

# Listing your template

| :books:  List all grant templates for the specified category |
|-|

<details><summary><bold><kbd>/grant_template list</kbd><br></bold></summary><p>List all grant templates for the specified category</p><p><strong>Arguments:</strong></p><p><code>[category]</code> - <a href="https://t.ly/maKT#templatetypes">TemplateTypes</a></p><blockquote>The category of templates to list<br>Defaults to all categories<br>(A category for a grant template)<br></blockquote><p><code>[-d listDisabled]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><blockquote>List the disabled grant templates<br></blockquote>

---

</details>

# Viewing, copying and editing a template

| :books:  Full information about a grant template |
|-|

<details><summary><bold><kbd>/grant_template info</kbd><br></bold></summary><p>Full information about a grant template</p><p><strong>Arguments:</strong></p><p><code>&lt;template&gt;</code> - <a href="https://t.ly/maKT#agranttemplate">AGrantTemplate</a></p><blockquote>The name of a created grant template<br></blockquote><p><code>[receiver]</code> - <a href="https://t.ly/maKT#dbnation">DBNation</a></p><blockquote>View additional info related to granting the template to this nation<br>Such as cost/eligability<br>(nation id, name or url)<br></blockquote><p><code>[value]</code> - <a href="https://t.ly/maKT#string">String</a></p><blockquote>The value to provide to the grant template<br>Such as:<br>- Number (infra, land, grant, city, raws)<br>- City build json (build)<br>- Resources (warchest)<br>(A single line of text)<br></blockquote><p><code>[-e show_command]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p><blockquote>Show the command used to create this template<br>i.e. If you want to copy or recreate the template<br></blockquote>

---

</details>

## Copying or Editing a template

Use the `show_command: True` argument to get the creation command

Modify the command to edit, use a new template name to create a copy.


`/grant_template info template: YOUR_TEMPLATE show_command: True`

# Deleting a template

| :books:  Delete a grant template |
|-|

<details><summary><bold><kbd>/grant_template delete</kbd><br></bold></summary><p>Delete a grant template</p><p><strong>Arguments:</strong></p><p><code>&lt;template&gt;</code> - <a href="https://t.ly/maKT#agranttemplate">AGrantTemplate</a></p><blockquote>The name of a created grant template<br></blockquote><p><code>[-f force]</code> - <a href="https://t.ly/maKT#boolean">boolean</a></p>

---

</details>

# Requirements

<details><summary>Default Requirements</summary>- Nation does not match: `{filter}`
- Grant is disabled. See: `/grant_template enable`
- Grant limit reached: 2147483647 total grants
- Grant limit reached: 2147483647 grants per day
- Grant limit reached: 2147483647 total grants send from sender
- Grant limit reached: 2147483647 grants per day send from sender
- Nation has already received this grant
- Nation is not verified: `/register`
- Nation is not in an alliance
- Nation is not a member of an alliance
- Nation is in VM
- Nation is gray
- Nation is not in the alliance id: {allianceids}
- Nation is blacklisted
- Nation is not active in past 24h
- Nation does not have 10d seniority
- Nation is close to being beiged
- Nation is blockaded
- Nation has received a transfer since attempting this grant, please try again</details>

<details><summary>CITY Requirements</summary>- Amount must be greater than 0 not `1`
- Cannot grant more 1 city at a time past city 10
- Nation has built a city, please run the grant command again
- Requires at least {min_city} cities
- Cannot grant past {max_city} cities
- Cannot have a city timer
- Requires the project: URBAN_PLANNING
- Requires the project: ADVANCED_URBAN_PLANNING
- Requires the project: METROPOLITAN_PLANNING
- Requires domestic policy to be MANIFEST_DESTINY
- Already received a city grant in past 10 days
- Already received a grant for a city</details>

<details><summary>PROJECT Requirements</summary>- Has a project timer
- Received transfer for {project} already
- Has not received a project grant in the past 10 days
- Already has the project {project}
- Requires the projects: {required_projects}
- Project requires at most {max_cities} cities
- Project requires at least {min_cities} cities
- Domestic policy must be technological advancement</details>

<details><summary>INFRA Requirements</summary>- Infra granted cannot be greater than: {level}
- Nation is fighting stronger nations or they have NRF/MLP
- Missing the project: CENTER_FOR_CIVIL_ENGINEERING
- Missing the project: ADVANCED_ENGINEERING_CORPS
- Requires domestic policy to be URBANIZATION
- Nation hasn't bought a city in the past 10 days</details>

<details><summary>LAND Requirements</summary>- Land granted cannot be greater than: {level}
- Missing the project: ARABLE_LAND_AGENCY
- Missing the project: ADVANCED_ENGINEERING_CORPS
- Nation hasn't bought a city in the past 10 days
- Requires domestic policy to be RAPID_EXPANSION</details>

<details><summary>BUILD Requirements</summary>- Too many buildings (max 4k infra)
- Nation hasn't bought a city in the past 10 days (as onlyNewCities=True)
- Nation has already received a new city build grant</details>

<details><summary>WARCHEST Requirements</summary>- </details>

<details><summary>RAWS Requirements</summary>- Days granted cannot be greater than: {days}</details>