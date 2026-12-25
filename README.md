# Expense Splitter

A full-stack web app for splitting shared expenses in IIT-R hostel life: rooms, mess tables, trips and club events. Users create groups, log expenses, track who owes whom and settle up in as few payments as practical.

**Contributor:** Khushi Agarwal ([@sskhushiag-iitr](https://github.com/sskhushiag-iitr))

## Features

- User signup and login
- Group creation and member management
- Equal, exact-amount and percentage splits
- Expense history with edit and delete
- Live group balances
- Settle-Up plan with recorded settlements

## Tech Stack

- **Frontend:** React (JavaScript)
- **Backend:** Node.js, Express
- **Database:** MySQL

## Proposed Approach

### Data model

- `users`: account details
- `groups`: group information
- `group_members`: which users belong to which group
- `expenses`: payer, amount, description and split type
- `splits`: each member’s share of an expense
- `settlements`: recorded repayments

### Money handling

All amounts are stored as integer paise. Any remainder from a split is distributed one paisa at a time, so shares always add up to the total.

### Settle-Up logic

1. Compute each member’s net balance from expenses and settlements.
2. Match the largest debtor with the largest creditor.
3. Transfer the smaller of the two amounts and repeat until all balances are zero.

This greedy method needs at most *n − 1* payments for *n* members. It keeps the number of payments low, though it is not guaranteed to be the minimum in every case.

## 4-Week Roadmap

| Week | Focus | Outcome |
|---|---|---|
| 1 | Foundation | Database schema, login/signup, group creation |
| 2 | Expense tracking | All three split types, history, edit/delete |
| 3 | Settlement and UI | Settle-Up plan, Record Settlement, mobile-friendly UI |
| 4 | Testing and release | Testing with 3–4 friends, bug fixes, deployment, demo video |

**Stretch goals:** UPI payment links, CSV export

## Deliverables

- Deployed web app with accounts, groups and all split types
- Working Settle-Up flow with recorded settlements
- README and project notes (tools used, what broke, what I learned)
- 2-minute demo video
