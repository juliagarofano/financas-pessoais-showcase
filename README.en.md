# Garo

[Leia em português](README.md)

Garo, formerly called Finanças Pessoais ("Personal Finance"), is a web app that pulls together bank and brokerage statements, splits expenses between people and tracks the health of a portfolio built for passive income. It started for one person and now has invite-only signup.

This repository tells how it was built. The code lives in a private repository.

I did not write the code. I led the build with Claude Code: I defined what the app does, the business rules, the name and the visual identity, and I decided what to test and what to leave out.

![Dashboard with income, expenses, balance and spending by category](docs/imagens/painel.png)

*All images use a demo database. Names, assets and amounts are made up. The app itself is in Portuguese.*

## Why it exists

To manage my finances I used at least four apps. I needed to track spending, get a full view of credit cards and checking accounts, see my investments and get suggestions, and split expenses with partners. This project brings those needs together in one place.

## What it does

- **Imports real files** (CSV, XLSX and PDF), detects the bank and the type from the content, removes duplicates and flags which months are missing. Screenshots of statements and card bills are read by AI. On iPhone, you can send the file straight from the bank app with an Apple Shortcut. If you stop halfway, your edits are kept for 7 days so you can finish later.
- **Categorizes** with keyword rules and with the user's own history, comparing the whole description. Before reclassifying existing entries, it shows what would change.
- **Splits expenses** by person or group, imports from Splitwise and matches the same expense across two connected accounts. You pick the person from a list, and each split option already says who owes how much. Duplicate records of the same person can be merged.
- **Shows the month** on a dashboard, with an optional AI analysis (Gemini or Claude).
- **Looks ahead:** infers upcoming card instalments, detects recurring bills for the user to confirm and forecasts the current month and the next two.
- **Tracks investments**: portfolio, dividends and interest, exchange rates, and a 0 to 100 score for income from stocks and REITs, built on open data from CVM, Brazil's securities regulator.
- **Suggests where to invest next** from rules the user defines, and projects income with compound interest.
- **Opens on the iPhone** as an app from the Home Screen, with a tab bar at the bottom and a button to log an expense. It reaches the server through a private network (Tailscale).
- **Welcomes newcomers** with a tour on each screen and a summary after the first file.
- **Protects what is on screen:** one button hides the amounts, and password-protected PDFs are opened without the password being stored.
- **Shows how it is being used:** it records screens opened and failed imports, with no amounts or descriptions, and asks at most one one-tap question a week.
- **Recovers the password** through a single-use link sent by email, and lets users change it inside the account.

## What it does not do

It does not recommend buying or selling. It does not ask for bank passwords. It has no open signup.

## Screens

| Expense splitting | Portfolio |
|---|---|
| ![Balances per person](docs/imagens/divisao.png) | ![Net worth over time and allocation](docs/imagens/carteira.png) |

| Dividends and interest | Stock score |
|---|---|
| ![Dividends and interest received per month](docs/imagens/proventos.png) | ![Ranking with score, confidence and alerts](docs/imagens/score.png) |

## How it is built, and who did what

Claude Code wrote the code; I decided what to build and checked the result with tests and with the app open. The stack is Flask and SQLAlchemy on the backend, SQLite, both on my computer during development and on the live server; the app is also ready for Postgres. The frontend is plain HTML, CSS and JavaScript, with Chart.js for the charts. PDFs are read with pdfplumber and spreadsheets with pandas.

In numbers, as of the January 2027 version:

| | |
|---|---|
| Documented business rules | 96 |
| Automated checks in the test suite | 1,576, all passing |
| Python modules | 36 |
| Commits between Jul 14, 2026 and Jan 2, 2027 | 132, of which 126 co-authored by Claude |

The history starts with the app already working, so the commit counts do not cover the beginning.

## Read more

The documents below are in Portuguese.

- [Journey](docs/JORNADA.md): what was built, and in what order
- [Lessons learned](docs/APRENDIZADOS.md): what went wrong and what came out of it
- [Architecture decisions](docs/DECISOES.md): why each choice, and what it cost

## Status

In beta, by invitation. It runs on an AWS Lightsail server, reachable only through a private network.

Want to talk about the project? Message me on [LinkedIn](https://www.linkedin.com/in/julia-garofano-dos-santos-021b15a5/).
