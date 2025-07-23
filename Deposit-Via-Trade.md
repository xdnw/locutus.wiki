# Trade Deposit Instructions for Locutus Discord Server: [https://discord.gg/cUuskPDrB7](https://discord.gg/cUuskPDrB7)

---

## 1.  Make sure your nation is registered. 
> Provide either your nation name, id or url. You may be prompted to set your discord username ingame and using the command again. 
- `/register nation:`

<img width="152" height="59" alt="image" src="https://github.com/user-attachments/assets/cde08f44-25b3-4a96-958b-a12010486dc1" />

---

## 2. **[OPTIONAL]** Register your api key
Copy the `Key`, found near the bottom of the account page.
[https://politicsandwar.com/account/#7](https://politicsandwar.com/account/#7)

<img width="590" height="76" alt="image" src="https://github.com/user-attachments/assets/c9cc6c06-2520-4908-8bab-5348bcf821f5" />

* Enable whitelisted access by clicking `Allow Access` 
* Click `Scopes` and enable `Nation View Trades` and `Nation Accept Trade`

<img width="256" height="238" alt="image" src="https://github.com/user-attachments/assets/017ffb2d-c87b-4a70-84a9-a0aac5b554a7" />

* Use the discord slash command `/credentials addapikey apikey:` to register your key
<img width="217" height="32" alt="image" src="https://github.com/user-attachments/assets/6df1e834-0429-480b-8b6e-81856df8fab0" />

---

## 3. **[API ONLY]** Deposit funds via command automated trade
The `receiver` must be `Borg`. Use the command in the server you wish to deposit
- `/trade accept receiver:Borg amount:food=1,money=2`

## 3. **[NO API]** Deposit funds via manual trade
- If you did not provide an API key, you must manually send a trade selling the resources you want to deposit, or buying food for the amount of money you wish to deposit. 
- Send a private trade to `Borg`
- Use the command in the server you wish to deposit
- Do NOT specify an amount in the command
- `/trade accept receiver:Borg`

---

## 4. Checking your balance
Use the discord slash command `/deposits check nationorallianceorguild:` with your nation name or id. 

---

## 5. Withdrawing
Go to the [#withdraw-funds](https://discord.com/channels/647252780817448972/975814380170133574/) channel
- `/transfer self transfer:food=3,coal=1,money=2 bank_note:DEPOSIT`

> To send to another nation or alliance:
- `/transfer resources receiver:Borg transfer:food=3,coal=1,money=2 bank_note:DEPOSIT`