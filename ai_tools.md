# Locutus Chatbot,Work in progress

# Emojify your discord

| :books:  Bulk rename channels using a google sheet or AI generated emojis... |
|-|

<details><summary><bold><kbd>/channel rename bulk</kbd><br></bold></summary><p>Bulk rename channels using a google sheet or AI generated emojis<br>The sheet expects columns <code>id</code>, <code>name</code> and optionally <code>description</code><br>If you do not provide a sheet, emojis and descriptions will be generated from the channel names</p><p><strong>Arguments:</strong></p><p><code>[sheet]</code> - [SpreadSheet](arguments#spreadsheet)<br>A google spreadsheet id or url<br>For shorthand, use a comma when specifying the sheet tab e.g. <code>sheet:ID,TAB_NAME</code>For a url, append <code>#gid=1234</code> or <code>#tab=tabName</code> to specify the id of the tab to use<br><code>[-e excludeCategories]</code> - [Set](arguments#setcategory)<br>A comma separated list of discord categories<br><code>[-c includeCategories]</code> - [Set](arguments#setcategory)<br><code>[-f force]</code> - [boolean](arguments#boolean)<br><code>[-j popCultureQuotes]</code> - [boolean](arguments#boolean)</p>

---

</details>