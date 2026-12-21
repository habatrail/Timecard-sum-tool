# Time Card Sum Tool

Adding up a time card by hand means juggling hours and minutes, then converting to decimal hours, and it's easy to get wrong. Type the four punches from each day and this tool gives you daily and weekly totals in both hours:minutes and decimal hours.

## Running it

It only needs Python 3 with tkinter (included with most Python installs), so there's nothing extra to install.

```
python "Current working version.py"
```

## Using it

Each of the 7 day rows has four boxes: **Clock In**, **Lunch Out**, **Lunch In**, **Clock Out**.

- **Typing times:** `7`, `730`, `7:30`, `0730`, `7:30a`, `7:30p` and `19:30` all work.
- **AM/PM is worked out for you.** Clock in is taken as AM, and each later punch is the first matching time after the one before it. So `6` → `10:30` → `11` → `3` reads as 6:00 AM → 10:30 AM → 11:00 AM → 3:00 PM. Night shifts that cross midnight work too. Add `a` or `p` to any time to force it.
- **Enter** (or numpad Enter) moves to the next box, so you can type a whole card from the number pad.
- Under each box you'll see the time the tool understood, for example `3:00 PM`, so you can check it.
- **No lunch?** Leave both lunch boxes empty.
- Totals update as you type. The **Week Total** at the bottom shows hours:minutes, decimal hours and total minutes.
- **Clear all** empties the card. It asks first if anything has been entered.

## Error messages

A day shows **—** with a note instead of a total when:

- a time can't be read (that box also turns red and shows `?`)
- only one of clock in / clock out is filled in: *Need clock in and out*
- only one lunch time is filled in: *Need both lunch times*

## License

MIT. See `LICENSE`.
