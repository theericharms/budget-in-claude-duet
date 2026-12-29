# Build your own budget with Claude Duet

This is a set of prompts that you paste into Claude Duet, one at a time. Claude reads your receipts and your bank files, then builds a budget you can open, edit and keep.

You end up with:

- **A 12-month sheet**, with months across the top and expenses down the side. Yearly bills sit in the month you pay them.
- **A list of every subscription** Claude could find, with prices and renewal dates.
- **A slush fund** for everything that isn't a regular bill. It's fed by what each month has left over, and what you don't spend goes to savings.
- **A daily check** that colors a bill orange once its payment email arrives.

### What it looks like

<a href="template/budget-calendar-preview.svg?raw=true" target="_blank"><img src="template/budget-calendar-preview.svg" alt="Example budget calendar: months across the top, every section of the sheet down the side, with paid bills in orange"></a>

Every number is made up. Click the picture to see it full size. [Download the full example sheet](template/budget-example.xlsx?raw=true) to see the rest.

This is a planning tool, not financial advice. Claude can misread a charge or miss one, so check the numbers against your own statements.

## It's a living document

Your budget calendar isn't something you make once and file away. Open it and work with it on a regular basis: check off what's been paid, correct amounts that changed, add new bills and remove what you've cancelled.

This repo is only the boilerplate to help you get set up. The calendar is yours and you control it, so change the categories, layout and reminders to fit how you live.

## Start here

1. Read [Protect your information](#protect-your-information) below. It takes two minutes and matters most.
2. Get the things under [What you need](#what-you-need).
3. Open [PROMPTS.md](PROMPTS.md) and paste the prompts in order.

## The prompts

| | Prompt | What it does |
| --- | --- | --- |
| 1 | [Set the ground rules](PROMPTS.md#1-set-the-ground-rules) | Tells Claude to only read and organize, and checks what's connected. |
| 2 | [Find every subscription and bill](PROMPTS.md#2-find-every-subscription-and-bill) | Searches 13 months of email for anything that charges you repeatedly. |
| 3 | [Sort your bank files](PROMPTS.md#3-sort-your-bank-files) | Sorts a year of transactions by category without counting anything twice. |
| 4 | [Build the budget](PROMPTS.md#4-build-the-budget) | Creates the spreadsheet, with a line for each item and where its number came from. |
| 5 | [Fill in the blanks](PROMPTS.md#5-fill-in-the-blanks) | Asks you, one question at a time, for what no file shows, such as pay and cash. |
| 6 | [Lay out the year](PROMPTS.md#6-lay-out-the-year) | Adds the 12-month calendar and shows which months you'll go over. |
| 7 | [Check the math](PROMPTS.md#7-check-the-math) | Rechecks totals, double counting and savings, then fixes what's wrong. |
| 8 | [Set up the slush fund](PROMPTS.md#8-set-up-the-slush-fund) | Pays for unplanned spending from last month's leftover, and saves the rest. |
| 9 | [Plan for a change in pay (optional)](PROMPTS.md#9-plan-for-a-change-in-pay-optional) | Compares the year with and without the new pay you expect. |
| 10 | [Go line by line](PROMPTS.md#10-go-line-by-line) | Helps you question charges, update prices and spot subscriptions to cancel. |
| 11 | [Set reminders](PROMPTS.md#11-set-reminders) | Lists trials and yearly renewals, then adds calendar reminders once you agree. |
| 12 | [Turn paid bills orange](PROMPTS.md#12-turn-paid-bills-orange) | Checks your email every morning and colors the bills that were paid. |
| 13 | [Keep it going](PROMPTS.md#13-keep-it-going) | Pins the sheet, updates it each month and reminds you to do it. |

## What you need

| What | Why |
| --- | --- |
| **Claude Duet** | It comes with paid Pro, Max, Ultra and Team plans in supported countries. As of late December 2026, that leaves out free plans and plans billed in the UK, Switzerland or the EEA. [Anthropic's help page](https://support.claude.com/en/articles/17631495-get-started-with-claude-duet) has the current list. |
| **Gmail, connected** | Claude searches it for bills, receipts, renewals and payment confirmations. You start the connection yourself, inside the app, and can disconnect it at any time. Gmail empties its trash after about 30 days, so older deleted receipts may be gone. |
| **The last 12 months from each checking account and card** | Email doesn't show groceries, gas or most everyday spending. A year also catches the bills you pay only once. |
| **Google Calendar, connected** (optional) | For reminders before a renewal. |

**Ask your bank for CSV files.** Look for "Download" or "Export" next to your transactions. CSV files are easier to read than PDFs, and a PDF can hide amounts. If your bank limits the date range, download the year in parts.

**Include every account that money moves through.** That means the one your pay lands in, the one your bills come out of, and every card you use. If one is missing, the budget will look better or worse than it is, and that can be hard to spot.

You upload files because Claude Duet can't link to your bank. The work also counts toward your plan's usage limits, so you may want to spread it over a few days.

## Protect your information

**Before you upload a bank file**

- Open it and delete any column or row that shows a full account number, card number, or someone else's details. Dates, descriptions and amounts are all Claude needs.
- Never put passwords, card numbers or your Social Security number in a message, a file or the sheet. If an old spreadsheet of yours holds any logins, delete them before you upload it.

**What stays where**

- Files you upload and what Claude reads for you are saved with your Claude chats. Disconnecting Gmail stops new access, but what Claude already read can stay. If your Claude account belongs to a company, its owners may be able to see some of it. Use a personal account if that matters to you.
- Your budget sheet starts out private to you. Think before you share it, because it shows where you shop and what you earn.

**On GitHub**

- Never commit a bank file, a bill, a screenshot of your numbers, or a filled-in budget to a public repo. Deleting it later doesn't remove it from the history.
- The `.gitignore` here blocks CSV, PDF and spreadsheet files, with two exceptions: the blank template and the made-up example. Save your own copy of the template **outside this folder** before you fill it in, because Git will still track changes to that one.
- Don't paste real numbers into an issue or a pull request.

## What may be different for you

- Menu names and features change, and some depend on your plan or whether your company manages your account.
- If you don't use Gmail, skip the parts that search email. Your bank files still do most of the work.
- The daily check only sees payments that send you an email. A bill with no color may still be paid.
- Claude may ask questions these prompts don't mention. Answer them in your own words.

## License

[MIT](LICENSE). Use it, change it and share it.
