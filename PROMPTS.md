# The prompts

Paste these into Claude Duet in order, and wait for each one to finish before you send the next. Change anything in `[brackets]` first.

Do prompts 1 to 7 for a working budget. The rest are worth doing, but they can wait for another day.

| | Prompt | You need |
| --- | --- | --- |
| 1 | [Set the ground rules](#1-set-the-ground-rules) | Nothing |
| 2 | [Find every subscription and bill](#2-find-every-subscription-and-bill) | Gmail connected |
| 3 | [Sort your bank files](#3-sort-your-bank-files) | Your CSV files |
| 4 | [Build the budget](#4-build-the-budget) | |
| 5 | [Fill in the blanks](#5-fill-in-the-blanks) | A recent pay stub |
| 6 | [Lay out the year](#6-lay-out-the-year) | Today's savings balance and where it's kept |
| 7 | [Check the math](#7-check-the-math) | |
| 8 | [Set up the slush fund](#8-set-up-the-slush-fund) | |
| 9 | [Plan for a change in pay](#9-plan-for-a-change-in-pay-optional) | Optional |
| 10 | [Go line by line](#10-go-line-by-line) | |
| 11 | [Set reminders](#11-set-reminders) | Calendar helps |
| 12 | [Turn paid bills orange](#12-turn-paid-bills-orange) | Gmail connected |
| 13 | [Keep it going](#13-keep-it-going) | |

---

## 1. Set the ground rules

```text
I want to build a household budget with you, one step at a time. I'll send the steps.

Please follow these rules the whole way through:
- Only read and organize. Don't cancel, pay, send, or sign in to anything for me.
- Keep account numbers, card numbers and passwords out of the sheet and out of your messages.
- Use plain category names for anything private, such as health.
- If you're estimating or guessing, say so. Don't fill a gap with a made-up number.
- Ask me one question at a time.

For now, just tell me you understand and what you can already see: is my email connected, and is my calendar connected?
```

**What to expect:** a short reply that says what's connected.

**Check:** if Gmail isn't connected, connect it now. Claude can show you a button for it.

---

## 2. Find every subscription and bill

```text
Search my email for everything I pay for on a repeating basis. Go back 13 months, so that yearly charges show up. Include archived mail, every label and the trash.

Look for receipts, invoices, renewals, "payment received" notices, free trials about to end, price increases and cancellation confirmations. Open the emails instead of going by the subject line.

Make me a list with the name, the price, how often I'm charged, the next date if you can see it, and where you found it. Keep these apart:
1. Active, with a price
2. Probably active, but the email shows no price
3. Already cancelled, or ending soon

Tell me first about anything that will charge me in the next two weeks. Don't cancel anything.
```

**What to expect:** a list, probably longer than you'd guess. Some prices will be missing, because not every company emails a receipt. Your bank files fill those in next.

**Check:** look for free trials and anything you thought you'd already cancelled.

---

## 3. Sort your bank files

Remove account numbers from the files first. Then attach all of them to one message with this prompt.

```text
Here are the last 12 months from my checking account and my cards. I pay my bills from [checking account] and [card]. My pay goes into [account].

Before you add anything up:
- Leave out payments from checking to my own cards, and transfers between my own accounts, so nothing counts twice.
- Take refunds off the category they belong to.
- Check the bank's own categories and fix the ones that look wrong.
- Treat anything over $[200] that isn't a regular bill as a big one-off purchase, on its own line.

Then:
- Use the last 6 full months for my average everyday spending.
- Use the whole year to find bills I pay once, twice or four times a year.
- Match the charges to the subscriptions you found in my email, and fill in the missing prices.

Tell me whether any account or card seems to be missing. For example, look for a payment to a card I didn't send, or pay that lands somewhere else.
```

**What to expect:** a summary by category, and a question or two about missing accounts.

**Check:** pick one month and compare its total with your card statement. If it's far off, ask Claude to explain the difference before you go on. The dates may not line up exactly, because statements rarely run from the 1st to the 31st.

---

## 4. Build the budget

To use the blank sheet from this repo, [download budget-template.xlsx](template/budget-template.xlsx?raw=true), attach it to the same message and add: *"Use the attached template as the layout."*

```text
Now build my budget as a spreadsheet I can open and edit here.

Make a tab called Budget with one line for each item: name, amount a month, group, amount of each payment, payments a year, the first month it's paid, the due day, a status, and where the number came from.

Use these groups: Income, Bills, Subscriptions, Work and side projects, Everyday, Savings, Investments.

For the status, use:
- Confirmed: you saw the charge, bill or notice
- Estimated: it's an average, or you had to interpret it
- Fill in: only I can answer it

Add a tab called Spending history with my last 6 months by category and the average of each. The everyday lines in the Budget tab should read from those averages with formulas, not typed numbers.

Add a tab called To do with three short lists: what only I can fill in, dates to watch, and where I could free up money.

Tell me what's left over each month, and the three numbers you trust least.
```

**What to expect:** a link to your sheet and a first "left over" figure. It will probably look too good, because cash and yearly bills aren't settled yet.

**Check:** read the "where it came from" column. Any line that says *Estimated* is worth a look.

---

## 5. Fill in the blanks

```text
Let's finish the lines marked "Fill in". Ask me about them one at a time, starting with whatever changes my monthly total the most.

Make sure we cover:
- how often I'm paid, my take-home pay per paycheck, and which months have an extra paycheck
- anything taken out of my paycheck, such as health or dental premiums
- cash, and money I send through payment apps
- bills I pay from an account I didn't upload
- taxes I pay myself, if any
- how much I want to save each month, and what for
- what I put into investments each month, such as retirement or brokerage accounts. Don't subtract anything already taken from my paycheck.

Update the sheet after each answer.
```

**What to expect:** a short back and forth. "I don't know" is a fine answer, and Claude can mark that line as an estimate.

**Check:** use take-home pay, after tax and premiums. If premiums are already out of that figure, make sure they aren't subtracted again.

---

## 6. Lay out the year

```text
Add a tab with my whole year, and make it the first tab. Put the months across the top and my expenses down the left, grouped the same way as the Budget tab, starting with [January 2030].

- Put each yearly or quarterly bill in the month I actually pay it, not spread out.
- Add a column for the day each bill is due.
- End every group with a total for each month and for the year.
- At the top, show money in, money out, what's left over, and my savings at the end of each month.
- Start from my real savings balance today, which is $[amount].
- My savings is kept in [account or accounts, or "in checking"]. That balance is the total across them. If any of it is in checking, don't count money I need for bills as savings.
- Have the monthly amounts read from the Budget tab, so changing one there changes every month.

Then tell me which months I'll go over, and why.
```

**What to expect:** some months go negative. That's what this tab is for, because now you can see them coming.

**Check:** find your biggest yearly bill and make sure it's in the right month.

---

## 7. Check the math

```text
Check this budget as if someone else had built it.

- Add up each group yourself and compare it with the totals in the sheet.
- Make sure every total covers all of its rows, including any we added later.
- Confirm that no card payment, transfer or refund is counted twice.
- Work out my December savings from the starting balance, the money in and the money out, and compare it with the sheet.
- List any line that has an amount but no source.

Fix what's wrong and tell me what you changed.
```

**What to expect:** a short list of fixes, or a note that everything adds up.

**Check:** do one yourself. Add up a single month by hand and compare it.

---

## 8. Set up the slush fund

Look at your Everyday group first and decide which lines you'd pay in any month, whatever happens. Groceries and gas are the usual ones.

```text
I want to change how the sheet handles spending that isn't fixed.

Keep a monthly amount only for these everyday lines: [groceries, gas, household, pets].

Move the other everyday lines to a new section called Unplanned expenses, with the monthly amounts blank and five spare rows. I'll type in what I spend, in the month it happens.

Add a Slush fund section that works like this:
- What's left over from one month becomes the slush fund for the next month. The first month has no fund.
- Unplanned expenses come out of that month's fund.
- Whatever I don't spend moves to savings at the end of the month.
- If a month falls short, savings covers the difference.

Show the fund at the start of each month, what came out, and what went to savings. Under Unplanned expenses, show what those lines averaged before, so I can compare.
```

**What to expect:** your year-end savings will jump, because unplanned spending now starts at zero. That isn't real yet. The averages show what you're likely to spend.

**Check:** type a test amount under next month. The fund and your savings should both drop by that amount. Then delete it.

---

## 9. Plan for a change in pay (optional)

Use this if a contract ends, a job starts, or your hours will change.

```text
My pay changes this year. [My contract ends on June 30. I expect a new job from August, but I don't have an offer yet.]

Put each kind of pay on its own row, by month, and label anything that isn't certain. Then show me two versions of the year: one where the new pay arrives as I expect, and one where it doesn't. In the second one, how long would my savings last?

Tell me about any costs that change with the job, such as health insurance.
```

**Check:** use the second version for your decisions until you have the offer in writing.

---

## 10. Go line by line

Open the sheet and read every line. Ask about anything you don't recognize, in your own words. These work well:

```text
What is [name of the charge]? When did it start, how much have I paid this year, and how sure are you?
```

```text
I just cancelled [name]. Take it out of the budget from [month] on. Did I get an email that confirms it?
```

```text
[Name] was a one-time price. It will be $[amount] from [month]. Please update it.
```

```text
Which of my subscriptions overlap, went up in price this year, or look unused? Show what each one costs me a year. Don't cancel anything.
```

**What to expect:** this is where most of the savings turn up. Some charges show only a payment company's name, and Claude may not be able to tell what they are. Your purchase history in the app store or shop usually can.

**Check:** after you cancel something, look for the confirmation email and keep it.

---

## 11. Set reminders

```text
Go through the budget and find every free trial, first-year price and yearly renewal.

List them with the date I'd be charged. Then suggest a reminder for each one that leaves me enough time to cancel or switch. Put the steps for cancelling in the reminder.

Show me the list first. Add them to my calendar once I say yes.
```

**Check:** some app stores want you to cancel at least a day before a trial ends, so leave some room.

---

## 12. Turn paid bills orange

```text
Set up a scheduled task that runs every morning at [8 AM].

It should search my email, trash included, for payment confirmations from the last 4 days for the items under Bills, Subscriptions, Work and side projects, Savings, and Investments. When an email clearly says a payment went through, turn that item's cell orange in the month it was paid.

Rules for it:
- Read the sheet fresh each time, and find rows by name, because I'll move things around.
- A bill, a reminder or a "payment scheduled" notice doesn't count as paid.
- The email has to come from the company itself or its payment service, and the amount should be close to mine.
- If you're not sure, leave the cell alone.
- Change only the color. Never change an amount, a name or a formula.
- Don't open links, sign in, or pay anything.
- Only message me if a payment failed or the check stops working.

First, tell me which of my bills send a payment email and which don't.
```

**What to expect:** cells turn orange over the month, with no daily message.

**Check:** a bill with no color isn't always unpaid, because some companies never send an email. Look at your bank before you worry.

---

## 13. Keep it going

Pin the sheet so it's easy to find:

```text
Pin my budget.
```

Then once a month, download your new transactions, remove the account numbers, attach the files and send this:

```text
Here are last month's transactions. Compare them with my budget for [month].

- Add only the spending that isn't already a budget line to Unplanned expenses, so nothing counts twice. If I don't have that section, just tell me the total.
- Leave out card payments and transfers between my own accounts, and take refunds off.
- Tell me which regular bills came in higher or lower than planned, and which never showed up.
- List any new repeating charge.
- Update my savings balance to $[amount], and explain any difference from what the sheet expected.

Don't change any amounts for future months until I say so.
```

So you don't forget, send this once:

```text
Add a monthly reminder to my calendar on day [3] to download my new transactions and update my budget. Show it to me before you add it.
```

If your calendar isn't connected, set the reminder yourself.

To stop the daily check, say: *"Stop the paid bills check."*
