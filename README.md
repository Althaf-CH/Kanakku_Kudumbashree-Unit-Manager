# Kanakku (കണക്ക്) — Kudumbashree Unit Manager

Desktop app (Java 17, Swing, SQLite) for one Kudumbashree unit: members, passbook (savings),
loans (record-only), meeting minutes, products and stock, income/expense ledger, reports, backup.
Each unit runs its own copy with its own database.

## Team
| Person | Area |
|---|---|
| Mohammed Althaf C H | Lead: core, auth, audit, backup, login, main window |
| Ashish V | Members, Passbook, Loans |
| Adithya Dev P | Meetings, Products/Stock, Ledger |
| Yogeswaran K | Shared UI components, Dashboard, Reports, exports |

## Setup (Ubuntu)
```
sudo apt install git maven openjdk-17-jdk
git clone https://github.com/Althaf-CH/Kanakku_Kudumbashree-Unit-Manager.git
cd Kanakku_Kudumbashree-Unit-Manager
mvn compile
mvn exec:java
mvn test
```

## Rules
See `docs/CONTRIBUTING.md`. The full plan is in the Team Guide doc.

