# Command Help

<details><summary>Command Syntax</summary><ul><li><code>&lt;arg&gt;</code> - A required parameter</li><li><code>[arg]</code> - An optional parameter</li><li><code>&lt;arg1|arg2&gt;</code> - Multiple parameters options</li><li><code>&lt;arg=value&gt;</code> - Default or suggested value</li><li><code>[-f flag]</code> - A optional command argument flag</li></ul></details>

<details><summary>Using the help commands</summary><p>Show the description, usage information and permissions for a command</p><p><code>/help command</code></p><hr /><p>Locate a command you are looking for.<br />Use keywords for relevant results, or ask a question.</p><p><code>/help find_command</code></p><hr /><p>Locate a nation placeholder you are looking for.<br />Use keywords for relevant results, or ask a question.</p><p><code>/help find_nation_placeholder</code></p><hr /><p>Show the description, usage information and permissions for a nation placeholder</p><p><code>/help nation_placeholder</code></p></details>

<details><summary>List available settings</summary><p><code>/settings info</code></p><hr /><p>Locate a setting you are looking for.<br />Use keywords for relevant results, or ask a question.</p><p><code>/help find_setting</code></p></details>

<details><summary>List ALL settings</summary><code>/settings info listall: true</code></details>

<details><summary>View a setting</summary><p>For example, the <code>ALLIANCE_ID</code> setting</p><p><code>/settings info key: ALLIANCE_ID</code></p></details>

# Overview of this Wiki

### [initial_setup](../wiki/initial_setup)
> - Inviting the bot to your discord server
> - Registering your nation
> - Registering your alliance
> - Creating and registering roles
> - Remove a role alias
> - Setting your API Key
### [hosting_locutus](../wiki/hosting_locutus)
> - 1. Obtaining a Locutus `.jar` file <a name="obtaining-a-locutus-jar-file"></a>
> - 3. Setting up the config yaml <a name="setting-up-the-config-yaml"></a>
> - 4. Credentials for Google Sheets <a name="credentials-for-google-sheets"></a>
### [commands](../wiki/commands)
> List and description of all commands.
### [guild_settings](../wiki/guild_settings)
> List and description of all guild settings.
### [arguments](../wiki/arguments)
> List and description of all arguments types used in commands.
### [war_alerts](../wiki/war_alerts)
> - Prerequisites
> - War Declarations
> - War Status Updates
> - Espionage
> - Target alerts
> - Militarization
> - Login Alerts
### [auto_masking](../wiki/auto_masking)
> - Prerequisites
> - Nicknames
> - Verified roles
> - Manually running the autorole task
> - Alliance Name Roles
> - Applicant / Member roles
> - City Range roles
> - Tax roles
> - Conditional roles
> - Sync roles
> - Bulk role add/remove
### [embassies](../wiki/embassies)
> - Creating embassy category
> - Set the rank required for opening embassies:
> - Open an embassy
### [deposits](../wiki/deposits)
> - Viewing balances
> - Transfer Notes
> - Tax accounts & Including taxes in deposits
> - Manually adding/subtracing balances
> - Shifting balance notes
> - Converting deposits
> - Resetting deposits
> - Allow members to withdraw or offshore
> - Resource conversion
> - Alerts
> - Transfer command arguments
### [resource_conversion](../wiki/resource_conversion)
> - 
### [bank_flows](../wiki/bank_flows)
> - Balance Flow types
> - Viewing Balance Flow breakdown
> - Adjusting Balance Flows
> - Money Trades
### [banking](../wiki/banking)
> - Prerequisites
> - Using the public offshore
> - Offshoring funds
> - For my nation
> - Checking alliance/guild balance
> - Using the local alliance
> - Running your own offshore
> - Removing an offshore
> - Enabling member withdrawals
> - Transfer commands
> - Transfer limits
> - Route Withdrawals via Alliance Bank
> - Offshore browser addon
### [grant_templates](../wiki/grant_templates)
> - Template Types
> - Creating a template
> - Enabling or disabling a template
> - Listing your template
> - Viewing, copying and editing a template
> - Deleting a template
> - Requirements
### [interviews](../wiki/interviews)
> - Prerequisites
> - Set interview message (optional)
> - How do applicant's apply?
> - Managing channels
> - Managing mentees
> - Mentee Announcements
### [recruitment](../wiki/recruitment)
> - Set an `INTERNAL_AFFAIRS` role
> - Setup a recruitment message
> - Send a test message
> - Configure a message to send new applicants
> - Other recruitment strategies
### [do_not_raid](../wiki/do_not_raid)
> - Violation Alerts
> - Ignore another alliance's violations
> - Ping milcom for an alliances violations
> - Instruct FA to attempt peace
> - Set DNR to top alliances
> - Check the DNR
> - DNR an alliance and its applicants
> - Remove an alliance from the DNR coalition
> - DNR only members
> - DNR only inactive
### [coalitions](../wiki/coalitions)
> - In built coalitions
> - Adding to in-built coalition
> - Listing your current coalitions
> - Removing a coalition
> - Creating a custom coaltion
> - Generating a coalition from treaty web
> - Using guilds in coalitions
### [war_rooms](../wiki/war_rooms)
> - Known limitations
> - Enabling war rooms
> - Using a war server
> - Creating a war room
> - Category sorting
> - Generating from blitz sheet
> - War room pins
> - Manually closing war rooms
> - Creating a sheet of war rooms
> - Force update/delete war rooms
### [countering](../wiki/countering)
> - Find a member in range of an enemy
> - Create a sheet of uncountered enemies
> - Create a war room
> - Auto find counters and create war rooms
> - General player tips for countering:
### [tax_automation](../wiki/tax_automation)
> - Prerequisites
> - Viewing tax records for a nation
> - View tax brackets / revenue
> - Setting the tax bracket for a nation
> - Tax bracket accounts
> - Internal tax rates
> - Automated conditional tax brackets
> - Automated conditional internal rates
> - Set tax bracket or internal rate from a sheet
> - Letting members change their tax bracket
### [auditing](../wiki/auditing)
> - Auditing MMR
> - Auditing Warchest
> - Join Leave Alerts
> - Automatic Attack Audits
> - Create or send audit reports
> - New applicant auditing
> - Econ related auditing
> - Day change
> - Espionage
### [target_finding](../wiki/target_finding)
> - Prerequisites
> - Target commands
> - Target embeds
### [escrow](../wiki/escrow)
> - Viewing escrow
> - Using escrow with transfer commands
> - Withdraw escrow
> - Add escrow
> - Reset escrow
> - Add or set escrow using a sheet
> - Escrow alerts
### [sending_targets](../wiki/sending_targets)
> - Converting spy sheet formats
> - Sheet validation
> - Sending sheets
### [blockade_tools](../wiki/blockade_tools)
> - Set the blockade alert channels
> - Blockade Roles
> - Member unblockade requests
> - Target finder enemies blockading allies
### [beige_cycling](../wiki/beige_cycling)
> - Alerts When Enemies Are Beiged
> - Set member beige cycling requirements
> - Alerts when beige cycling violations occur
> - Using the Bot to check if an enemy can be beiged
> - What is Beige
> - How to maximize your attacks during a war
> - What is beige cycling?
> - Example Beige cycling checklist:
### [loan_reporting](../wiki/loan_reporting)
> - Loan Reporting Overview
> - Valid loan status
> - Adding, updating and removing a single loan
> - Viewing loans
> - Using Sheets to bulk add, update or replace loans
> - Bulk deleting loans
> - Marking loan information as updated
> - Global Loan and Report alert channel
> - Player bank discord server
### [reporting](../wiki/reporting)
> - Reporting overview
> - What can be reported
> - Creating and editing a report
> - Viewing reports
> - A report of me is false or no longer valid
> - I've been banned from creating reports
> - I would like to help verify reports
> - Administrating reports (Locutus server only)
### [announcements_and_opsec](../wiki/announcements_and_opsec)
> - Prerequisite settings
> - Bulk mail
> - Reply to messages
> - Mail command results
> - Mail a google spreadsheet
> - Sending unique announcements
> - Sending unique invites
> - Sending unique documents
> - Sending unique polls
> - Converting a screenshot to text
> - Finding a nation from a message or invite
> - Other announcement commands
### [embeds](../wiki/embeds)
> - Embed templates
> - View the commands for an embed
> - Create an embed with title and description
> - Update the title and description
> - Remove a button from an embed
> - Add a button to an embed
> - Add a modal (prompt button) to an embed
> - Multiple commands in one button
### [custom_spreadsheets](../wiki/custom_spreadsheets)
> - Premade sheet templates/selections
> - Statistic sheets
> - Selections
> - Sheet templates
> - Creating tabbed sheet
### [ai_tools](../wiki/ai_tools)
> - Locutus Chatbot,Work in progress
> - Emojify your discord


# Placeholders & Filters

Used in commands to filter a selection, or as placeholders for sheets or messages

- [alliance_placeholders](../wiki/alliance_placeholders)
- [attacktype_placeholders](../wiki/attacktype_placeholders)
- [audittype_placeholders](../wiki/audittype_placeholders)
- [ban_placeholders](../wiki/ban_placeholders)
- [bounty_placeholders](../wiki/bounty_placeholders)
- [building_placeholders](../wiki/building_placeholders)
- [city_placeholders](../wiki/city_placeholders)
- [conflict_placeholders](../wiki/conflict_placeholders)
- [continent_placeholders](../wiki/continent_placeholders)
- [guild_placeholders](../wiki/guild_placeholders)
- [guildsetting_placeholders](../wiki/guildsetting_placeholders)
- [iattack_placeholders](../wiki/iattack_placeholders)
- [militaryunit_placeholders](../wiki/militaryunit_placeholders)
- [nation_placeholders](../wiki/nation_placeholders)
- [nationcolor_placeholders](../wiki/nationcolor_placeholders)
- [nationlist_placeholders](../wiki/nationlist_placeholders)
- [nationoralliance_placeholders](../wiki/nationoralliance_placeholders)
- [project_placeholders](../wiki/project_placeholders)
- [resourcetype_placeholders](../wiki/resourcetype_placeholders)
- [taxbracket_placeholders](../wiki/taxbracket_placeholders)
- [taxdeposit_placeholders](../wiki/taxdeposit_placeholders)
- [textchannel_placeholders](../wiki/textchannel_placeholders)
- [trade_placeholders](../wiki/trade_placeholders)
- [transaction_placeholders](../wiki/transaction_placeholders)
- [treasure_placeholders](../wiki/treasure_placeholders)
- [treaty_placeholders](../wiki/treaty_placeholders)
- [treatytype_placeholders](../wiki/treatytype_placeholders)
- [user_placeholders](../wiki/user_placeholders)
- [war_placeholders](../wiki/war_placeholders)


# Permissions

Some commands and placeholders may require certain permissions to use.
This page lists the types of permissions used.
See each respective command or placeholder page for more details.

[Permissions](../wiki/Permissions)