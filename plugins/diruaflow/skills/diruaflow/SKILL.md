---
name: diruaflow
description: Read, check and change the projects of DiruaFlow, the Windows application of personal finances that forecasts the balances of the accounts from their recurring movements (.dirua files) - the payments due in some days, the forecast, and the comparison of the statements of the banks, as CSV, with what the project expects. Use whenever the user mentions DiruaFlow, .dirua files, or wants their movements, payments or forecast checked against their bank.
---

# DiruaFlow (.dirua)

This skill is for DiruaFlow 1.0.

DiruaFlow keeps the accounts of the user with their balances on a day, and the **movements** that come in or go out of them every so often, as a salary, a rent or a loan. From them it forecasts the balances ahead, and it notes the payments as **executed** when the user brings its counters up to date. Each window of the application has one project, a `.dirua` file, and the project keeps past **snapshots** of itself.

## The commands
`DiruaFlow.exe` is a command of the version of the Microsoft Store. Otherwise, run it with its full path, which is in the command that opens the `.dirua` files, set when the user associates them in Settings: `reg query "HKCU\Software\Classes\DiruaFlow.dirua\shell\open\command"`. When it is not found, ask the user where it is. Each command writes a JSON and ends at once; from PowerShell, pipe it (`| Out-String`) so it waits for its output. `-out <file>` writes it to that file instead, in a folder of the user, not under `AppData`, which the version of the Store keeps apart. Every answer has `ok`, `version`, and `error` with the reason when it is false; the process then ends with code 2. Days are written as `2026-10-25`, and amounts are in cents: `-123456` is 1.234,56 going out.

- `DiruaFlow.exe --state [file]` - the windows open, each with `name`, `file` (empty while it has none), `modified` (changes not saved), `readOnly`, `encrypted` (it has a password), `dialogOpen`, `editing` (a box of a panel is being written and is not in the project yet), `changedOutside` (its file was written after the window read it, and it has not taken it yet) and `snapshot` (`now`, or the past one the window shows). With a file, only the window of it, and `open`. `unanswered` is how many windows did not answer, busy: while it is not 0, a window may have the file.
- `DiruaFlow.exe --payments <file> <from> <to> [-account <id>]` - the payments of every movement on a day from `from` to `to`, both in, of an account or of all of them, in the order of their days. Each one has `date`, `movement` (its id), `number` (of the payment, from 1 at its reference), `concept`, `statement`, `account`, `accountName`, `category`, `categoryName`, `type`, `active`, `made` (false when it is not made), `amount`, and `estimated` for an interest, whose amount is worked out as the one of now; `usualDate` when it was moved to another day, `exception` when it has something of its own, and `past` when its day is not after `notedUpTo`, so it is already noted or in the balances; the ones after `balanceDate` are not in the balances yet, so `--forecast` has them as to come. The payments of movements not `active`, and the ones not `made`, as an interest of no account, are told too, but the forecast does not count them. Also `noted`, the payments noted as executed in those days, and the `accounts` with their balances, `balanceDate`, `caughtUpDate` and `notedUpTo`.
- `DiruaFlow.exe --forecast <file> <to> [-account <id>]` - the forecast from `balanceDate` to that day: `start`, `lowest` and `highest` balance, and `events`, each with `date`, `movement`, `concept`, `account`, `accountName`, `amount`, and `balance` after it; before them, with `past` and no `balance`, the last ones noted, already in the balances.
- `DiruaFlow.exe --highlight <file> <ids>` - the movements of those ids, as `12,14,20`, chosen in the table of Movements of the window of the file, for the user to see them. It answers `chosen`, how many it found. It is refused while a dialog is open, a box is being written, the window has not taken its file changed outside, or it shows a past snapshot.

`--payments` and `--forecast` read the file as it is saved, the snapshot of now. A project with a password can only be read in the application: tell the user so.

Its `version` is the one of the application. When it is newer than the one this skill is for, tell the user once that the skill is older than their application, and that opening the application once brings the skill up to date by itself.

## The format
A `.dirua` file is a JSON in UTF-8. The snapshot of now is `current`; `snapshots` are the past ones, which you do not change. Each snapshot has:

- `balanceDate`: the day the balances are of; `caughtUpDate`: the day the counters of the movements are up to date to. Payments up to the later of the two are noted or in the balances.
- `accounts`: `id`, `name`, `balance` (cents), `notes`.
- `categories`: `id`, `name`, `color` (`#RRGGBB`), `ignored`.
- `movements`, each with:
  - `id`, `active`, `concept`, `statement` (the text the bank writes for it), `notes`, `account` and `category` (ids, 0 for none).
  - `reference`: the day of its first payment; `periodCount` and `periodUnit` (`week` or `month`): every how long; `totalPayments`: how many from the reference, 0 for one with no end.
  - `amount`: cents, negative for what goes out.
  - `pattern` (optional): rows that repeat, each `{}` for the usual amount, `{"paid": false}` for none, or `{"amount": -5000}` for another one; `patternRepeat` `year` (the rows are the payments of a year from the reference) or `rows` (one payment each, again and again).
  - `type`: `normal` (the default), `interest` or `loan`. Both have `rate`, the rate a year in hundredths of a percent (325 is 3,25 %), and `rates`, its changes `{date, rate}`. An interest also has `withholding`, in the same units, and may have `tiers` `{upTo, rate}`, in the order of `upTo`, one of each, an `upTo` above 0 and a `rate` of 0 or more, as the others are left out or taken up to 0: what the account has up to each `upTo`, in cents, from the one before it, is at that rate, and what is above the last one at its rate of the day; a loan has `capital`, what was lent, with `totalPayments` as its term, and its amount is worked out.
  - `exceptions` (optional): what a payment has of its own, in the order of `index` (the number of the payment, from 0 at the reference): `date` for another day, `paid` false for one not made, `amount` for another amount. `paid` and `amount` only of `normal` movements.
- `executed`: the payments noted, `date`, `concept`, `movement`, `account`, `accountName`, `amount`.

The root also has `nextAccountId`, `nextCategoryId` and `nextMovementId`: a new one takes that id, and the number goes up by one. Leave the rest as it is.

## Changing a project
Change the file only when `--state <file>` tells that no window has it, with `unanswered` 0, or that its window has `modified`, `dialogOpen` and `editing` false, and `snapshot` `now`; when it has `encrypted` or `readOnly`, do not change it. Otherwise ask the user to save, close the dialog or finish what they write, and ask again. Keep every key and every line you were not asked to change as it was, and write it as UTF-8. The window takes the file when the user goes back to it, loading it again or asking them, as they chose; until then `--state` tells `changedOutside`.

Before writing, tell the user what you will change, and wait for them to agree.

## Checking the statements of the bank
The user gives the movements of an account as the bank exports them, usually a CSV: find its columns of day, text and amount, the separator of its decimals and its sign. Then:

1. Find the account of the project it is of, by its name, or ask.
2. `--payments` of that account from a week before the first day of the CSV to a week after the last one, so a payment the bank wrote some days after or before its day is there; the ones out of the days of the CSV are not missing.
3. Leave out the payments not `made`, and the ones of a movement not `active` that are not in `noted`: they are not expected; a line of the CSV that matches one of them is told apart. A movement that reached its last payment is left not `active` when the counters are brought up to date, so its payments made are in `noted`. Match each other line of the CSV with a payment: the same amount, a day a few days apart, and a text that matches its `statement`, or its `concept`. The interests are `estimated`: match them by their text and their day, and tell the difference.
4. Tell the user, briefly: the payments matched with another day or another amount; the ones expected that are not in the CSV; the lines of the CSV of no movement, which may be one not in the project or one of a single time. Give the ids of the movements, and show them with `--highlight`.
5. Propose the changes and wait for the user to agree: a payment of another day or amount is an exception of that payment, with its `index` (`number` - 1); one not made, an exception with `paid` false; a `normal` movement that changed for good is ended at its last payment, with `totalPayments`, and a new one made from its next payment, as changing the movement itself changes what its past payments were too; with a `pattern`, of `year` or of `rows`, its rows start at the payment of its `reference`, so the new one has them turned to start at the row of its first payment; a new rate of an `interest` or a `loan` is a change of its `rates`, from its day: an interest counts it from that day, and a payment of a loan is of the rate of the usual day of the payment before it, its `usualDate` when it was moved, so a new payment of a loan needs the change on that day or before, as their amounts are worked out from it, and their `totalPayments` is never changed for it, as it is the term of a loan; a new movement that repeats is added. Never change what is `past` without the user asking for it: it is already noted or in the balances.
