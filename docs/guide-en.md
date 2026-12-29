# MapleCheck for Windows

[**Download for Windows x64**](https://github.com/NAMYUN01/MapleCheck/releases/download/v1.1.0/MapleCheck-1.1.0.exe)

[Overview](../README.md) · [한국어](guide.md) · [Version 1.1.0](release.md)

## First launch

1. Open `MapleCheck-1.1.0.exe`. In the top right, click **ENG**, immediately to the left of the theme icon. **KOR** brings the interface back to Korean.
2. Open **Boss Checklist → + Character**. Choose **KRONOS** or **HYPERION**. Enter the exact name and click **Look up** or press **Enter**.
3. Confirm the world, level, class and image. If the character is missing from the public rankings, enter the details manually. **Add only** saves the character. **Add and set bosses** also opens the boss setup screen.
4. Select one difficulty per boss and set the party size. Check a clear to record the crystal payout. Use **Drops** to record items separately.

[View the character form](screenshots/lookup.png) · [View the English dashboard](screenshots/english.png)

## Managing multiple worlds

Pick a world in the top bar to filter the dashboard. **All worlds** shows combined totals. Each world has its own crystal cap. Lookups and saved profiles use both world and character name. If you change the world during a lookup, wait for the new search before saving.

Under **Worlds**, expand **Event worlds** to set up a temporary server. For a character that has already moved from Challengers in the game, choose the actual destination under **World Leap destination** and confirm. This updates your local records only.

## Tasks and boss schedules

- Click **+** in Daily Tasks or Weekly Tasks to choose a preset or create a task. Notes and custom task names keep their original text.
- Add recurring runs or individual dates in **Boss Schedule**. Dates follow the selected calendar. Use the time zone shown on the time field when planning a run.
- GMS tasks reset at 00:00 UTC. Changing the visible clock to Korea time keeps the same reset moment. Boss weeks run from Thursday through Wednesday.
- In **History**, select the period and world to see income and drops. Click an amount on the dashboard for the full meso value instead of the abbreviated total.

## Income by month

Choose **Widget settings → Monthly income basis**.

| Mode | Estimated income | Actual income |
|---|---|---|
| Weekday | Weekly plan multiplied by the number of chosen weekdays in the month, plus monthly bosses. | Weekly payouts go to the month containing that weekday. Monthly clears use the month of the clear. |
| Boss calendar | Scheduled runs with a configured difficulty and party size. | Use the matching appointment’s month. Without an appointment, use the clear date. |

Sunday is the default. If January 31 is Sunday, the week counts toward January. If it is Saturday, the next day is Sunday, February 1, and the week counts toward February. Duplicate appointments for the same character and boss use the first date in the reset period.

## Liberation dates

Select a character under **Liberation Calculator**. Set a mission, target and starting balance. Use the balance immediately before the start of the selected GMS day.

- Genesis and Destiny use your configured bosses and party sizes. Bellona’s Destiny value is an estimate that you can adjust.
- Astra uses your level for the default daily amount. You can enter a fixed weekly amount or record individual weeks. A weekly entry replaces that week’s default unless you mark it as extra.
- Save the plan to keep the calculation. Apply it to the calendar to pin the projected date. Apply again when you want to replace the pinned date.

## Backup and updates

Use **Widget settings → Export backup** and keep the JSON file private. Quit the old version before opening the new one. MapleCheck reads the existing records for the same Windows user. Reapply the startup option if you moved or renamed the executable. Use **Restore backup** to load a saved copy.

