# Locutus Chatbot,Work in progress

# Emojify your discord

| :books:  Bulk rename channels using a google sheet or AI generated emojis... |
|-|

<details><summary><bold><kbd>/channel rename bulk</kbd><br></bold></summary><p>Bulk rename channels using a google sheet or AI generated emojis<br>The sheet expects columns <code>id</code>, <code>name</code> and optionally <code>description</code><br>If you do not provide a sheet, emojis and descriptions will be generated from the channel names</p><p><strong>Arguments:</strong></p><p><code>[sheet]</code> - [SpreadSheet](arguments#spreadsheet)</p><blockquote>A google spreadsheet id or url<br>For shorthand, use a comma when specifying the sheet tab e.g. `sheet:ID,TAB_NAME`For a url, append `#gid=1234` or `#tab=tabName` to specify the id of the tab to use<br></blockquote><p><code>[-e excludeCategories]</code> - [Set](arguments#setcategory)</p><blockquote>A comma separated list of discord categories<br></blockquote><p><code>[-c includeCategories]</code> - [Set](arguments#setcategory)</p><p><code>[-f force]</code> - [boolean](arguments#boolean)</p><p><code>[-j popCultureQuotes]</code> - [boolean](arguments#boolean)</p>

---

</details>