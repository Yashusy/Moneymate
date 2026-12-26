# MoneyMate: final test checklist (all phases)

## Setup
1. Extract into a new folder and copy your .env.local into it.
2. In Supabase SQL Editor, run any of these you have not run yet, in order: 0001_init, 0002_transactions, 0003_ai_limit, 0004_advanced (in supabase/migrations). Run each only once.
3. `npm install`, then `npm test` (should end with "database tests ok"), then `npm run dev`.

For each failure note the number, what you saw and the terminal error.

## Login and profile
- [ ] 1. Register, confirm the email, reach the dashboard.
- [ ] 2. Change your name in Settings and refresh: it stays.
- [ ] 3. Log out, open /dashboard: goes to login.
- [ ] 4. Forgot password: reset and log in with the new one.

## Transactions and dashboard
- [ ] 5. Add income and expense: both survive a refresh, balance is right.
- [ ] 6. Edit one and delete another.
- [ ] 7. Search, filter by date and category, move between pages (21+ entries).
- [ ] 8. Add a monthly repeat dated two months ago: three entries. Stop it.
- [ ] 9. Edit a repeating entry: the date is locked.
- [ ] 10. Dashboard cards and charts match Transactions.

## Budgets and goals
- [ ] 11. Food budget 1000, spend 850: warning. Spend 200 more: over.
- [ ] 12. Save the same budget again: no duplicate. Copy it to next month.
- [ ] 13. Create a goal, set money aside, release it, then fill it: "completed".

## Reports
- [ ] 14. This month and a custom range match Transactions. Wrong date order warns.
- [ ] 15. CSV opens in Excel. Save as PDF preview hides menus.

## Bills, subscriptions, debts
- [ ] 16. Subscription due today: Paid adds one expense and moves the date a month.
- [ ] 17. Add a bill due this month, then press Done.
- [ ] 18. Borrow 500, repay 200: 300 left. Repaying 400 is refused.

## MoneyMate AI (Gemini)
- [ ] 19. Without GEMINI_API_KEY it says it is not set up.
- [ ] 20. With a key and AI_DATA_MODE=synthetic, ask a suggested question: the answer says it uses sample data.
- [ ] 21. Follow up with "and last month?": it keeps the context.
- [ ] 22a. AI_DATA_MODE=off: the assistant and receipt scan are turned off.
- [ ] 22b. Only with a paid Gemini project: AI_DATA_MODE=real, tick consent, compare figures with Reports.

## Phase 11
- [ ] 22. Wallets: add a bank wallet with 1000. Net worth rises by 1000.
- [ ] 23. Transfer 200 to Cash: both balances change, total and expenses do not.
- [ ] 24. Net worth adds money lent and subtracts money borrowed.
- [ ] 25. Financial health: check savings rate = (income - expense) / income.
- [ ] 26. Set a daily limit of 100 and spend 150: dashboard warns.
- [ ] 27. No-spend challenge from a past date: count matches days without expenses.
- [ ] 28. Split 100 with "Aman, Riya": expense 100, each owes 33.33 under Bills.
- [ ] 29. Type "Metro recharge" as description and leave the field: Travel is chosen.
- [ ] 30. Scan a clear receipt (needs key), correct details, save. A PDF or huge photo is refused.

## Final checks
- [ ] 31. Phone size (F12): the bottom menu scrolls to every page.
- [ ] 32. Dark and light theme on every page.
- [ ] 33. Second account: sees none of the first account's data.
- [ ] 34. Turn off internet and open a page: an error message, not a blank screen.
