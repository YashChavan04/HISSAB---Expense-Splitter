# HISAAB – Expense Splitter 💰

A simple group expense management application that helps users track shared expenses and calculate settlements.

### Features
- Create and manage multiple groups.
- Add and manage group members.
- Record, edit and delete expenses.
- Automatically calculate individual balances.
- Generate simplified settlement suggestions.
- Dashboard with expense summaries.
- Persistent data storage using LocalStorage.

### Settle Up Algorithm
HISAAB calculates each member's balance by subtracting their equal share from the amount they paid. For example, if four members spend ₹3,500, each person's share is ₹875. If A pays ₹2,000, B pays ₹1,000, C pays ₹500 and D pays ₹0, the suggested settlements are:

- D → A: ₹875
- C → A: ₹250
- C → B: ₹125

This minimizes the number of transactions needed to settle the expenses.

### Tech Stack
- HTML5
- CSS3
- JavaScript
- LocalStorage

### Run Locally
1. Clone this repository.
2. Open the project folder in VS Code.
3. Run `index.html` using Live Server.

### Developer
**Yash Chavan**  
[GitHub](https://github.com/YashChavan04)

## 🌐 Live Demo
https://hisaab-expense-splitter.vercel.app/

Built as part of the Ascent Labs Web Development Internship.