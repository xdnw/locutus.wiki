Resource conversion supports both on-demand and automatic conversion of raw or negative resource balances into cash.

- Manual conversion by ECON roles via the `/deposits convert` command.
- Automatic conversion at deposit/withdrawal time using the `#cash` note.

Rates default to 100% of weekly market average and can be scoped per-nation, tax bracket, role, or custom filter.

## 1. Manual resource conversion

Admins and ECON can manually convert existing balances on demand:

| :books:  Adjust nation's holdings by converting negative resource values of a specific note to a different resource or money |
|-|

<details><summary><bold><kbd>/deposits convert</kbd><br></bold></summary><p>Adjust nation's holdings by converting negative resource values of a specific note to a different resource or money</p><p><strong>Arguments:</strong></p><p><code>&lt;nations&gt;</code> - <a href="arguments#setdbnation">Set<DBNation></a><br />A comma separated list of nations, alliances and filters<br /><code>&lt;mode&gt;</code> - <a href="arguments#rssconvertmode">RssConvertMode</a><br />The mode for calculating resource conversion<br /><strong>Optional: Resources to convert:</strong></p><blockquote><p><code>If no resources are specified, all negative resources are converted to money</code><br /><code>[from_resources=manu,raws,food]</code> - <a href="arguments#setresourcetype">Set<ResourceType></a><br />The resources to convert<br />(A comma separated list of resource types)<br /><code>[to_resource=money]</code> - <a href="arguments#resourcetype">ResourceType</a><br />What resource to convert to<br />Conversion uses weekly market average prices<br />(The name of a resource)<br /><strong>Optional (max 1): Specify the deposit notes to convert:</strong><br /><code>Defaults to all types, except grants</code><br /><code>[-g includeGrants]</code> - <a href="arguments#boolean">boolean</a><br />If grants are also converted<br /><code>[-t depositType]</code> - <a href="arguments#deposittypeinfo">DepositTypeInfo</a><br />Convert transfers of this note category<br />(A DepositType optionally with a value and a city tag<br />See: <a href="https://github.com/xdnw/locutus/wiki/deposits#transfer-notes"><a href="https://github.com/xdnw/locutus/wiki/deposits#transfer-notes">https://github.com/xdnw/locutus/wiki/deposits#transfer-notes</a></a>)<br /><strong>Conversion Options:</strong><br /><code>[-f conversionFactor]</code> - <a href="arguments#double">Double</a><br />What factor to multiple the converted resources by<br />e.g. Use a value below 1.0 to incur a fee<br />(A decimal number)<br /><code>[-n note]</code> - <a href="arguments#string">String</a><br />The transfer note to use for the adjustment<br />(A single line of text)</p></blockquote><p><code>[-s sheet]</code> - <a href="arguments#spreadsheet">SpreadSheet</a><br />A google spreadsheet id or url<br />For shorthand, use a comma when specifying the sheet tab e.g. <code>sheet:ID,TAB_NAME</code>For a url, append <code>#gid=1234</code> or <code>#tab=tabName</code> to specify the id of the tab to use<br /><code>[-force force]</code> - <a href="arguments#boolean">boolean</a></p>

---

</details>

Example:

- `/deposits convert nations: AA:1234,#position>1 mode: ALL from_resources: * to_resource: MONEY conversionfactor: 0.8 includegrants: false`

## 2. Enable member resource conversion

Allow members to deposit or withdraw using `#cash` (e.g. via the `convertCash` argument in transfer commands) .

- Note: If a RESOURCE_CONVERSION role is set via `/role setalias`, only members with that role can use this feature.

| :books:  If members can convert resources to cash.... |
|-|

<details><summary><bold><kbd>/settings_bank_conversion resource_conversion</kbd><br></bold></summary><p>If members can convert resources to cash.<br />This is done virtually in <code>/deposits check</code>Resources are converted using market average<br />Use <code>#cash</code> as the note when depositing or transferring funds</p><p><strong>Arguments:</strong></p><p><code>&lt;enabled&gt;</code> - <a href="arguments#boolean">boolean</a></p>

---

</details>

## 3. Allow negative resource withdrawals

Allow nations to withdraw resources into the negative as long as the overall market value of their deposits is positive

| :books:  If members can withdraw resources they don't have, so long as the total value of their balance is positive.... |
|-|

<details><summary><bold><kbd>/settings_bank_conversion allow_negative_resources</kbd><br></bold></summary><p>If members can withdraw resources they don't have, so long as the total value of their balance is positive.<br />This is done virtually in <code>/deposits check</code>Resources are converted using market average<br />Use <code>#cash</code> as the note when depositing or transferring funds to convert to #cash</p><p><strong>Arguments:</strong></p><p><code>&lt;enabled&gt;</code> - <a href="arguments#boolean">boolean</a></p>

---

</details>

## 4. Set conversion rates

Define a percent of weekly market value to use for each resource (default 100 = 100%):

Use `*` to apply to all allowed nations or specify a filter: [Locutus/Wiki/nation_placeholders](../wiki/nation_placeholders) e.g. `#cities>20` or `MyDiscordRole`

| :books:  Set the rate (as a percent of market value) each resource converts to cash... |
|-|

<details><summary><bold><kbd>/settings_bank_conversion add_rss_conversion_rate filter: * prices: {food=60, coal=90, oil=90, uranium=90}</kbd><br></bold></summary><p>Set the rate (as a percent of market value) each resource converts to cash<br />Conversion rates can be set for different nations or roles. Use <code>*</code> to apply to everyone</p><ul><li>note: If a discord role is set for RESOURCE_CONVERSION, they will still need that role<br />In the form: <code>*:{FOOD=75, COAL=90, OIL=90, URANIUM=90, LEAD=90, IRON=90, BAUXITE=90, GASOLINE=80, MUNITIONS=80, STEEL=80, ALUMINUM=80}</code><br />See: <a href="https://github.com/xdnw/locutus/wiki/Nation_placeholders"><a href="https://github.com/xdnw/locutus/wiki/Nation_placeholders">https://github.com/xdnw/locutus/wiki/Nation_placeholders</a></a><br />A value of 75 = 75%<br />Set to 0 to disable conversion for that resource<br />If no value is set for a resource it will default to 100% of weekly market average<br /><strong>It is recommended to set both a default <code>*</code> and a specific value for each resource</strong></li></ul><p><strong>Arguments:</strong></p><p><code>&lt;filter&gt;</code> - <a href="arguments#nationfilter">NationFilter</a><br />A comma separated list of filters (can include nations and alliances)<br /><code>&lt;prices&gt;</code> - <a href="arguments#mapresourcetypedouble">Map&lt;ResourceType,Double&gt;</a><br />A comma separated list of resources and their amounts</p>

---

</details>

To view the current rates: `/settings info key: RSS_CONVERSION_RATES`

## 5. Force conversion on new deposits

Automatically convert all new deposits regardless of `#cash` note:

| :books:  If set, upon depositing, all allowed resources will be converted to cash at the rates set, regardless of #cash being present as a note... |
|-|

<details><summary><bold><kbd>/settings_bank_conversion force_rss_conversion</kbd><br></bold></summary><p>If set, upon depositing, all allowed resources will be converted to cash at the rates set, regardless of #cash being present as a note<br />This is performed when deposits are checked, and only to new deposits<br />Requires resource conversion to be enabled for the nation<br />If no RESOURCE_CONVERSION role is set, then this applies to everyone<br />See also:<code>/deposits convert</code></p><p><strong>Arguments:</strong></p><p><code>&lt;enabled&gt;</code> - <a href="arguments#boolean">boolean</a></p>

---

</details>

Note: This will only apply to nations eligable for resource conversion (such as if you have a role set)