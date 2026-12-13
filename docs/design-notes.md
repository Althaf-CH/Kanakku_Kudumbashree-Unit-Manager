# Design notes (fill in at the Day 1 contract meeting)

## Database tables and columns
(Althaf finalises in Schema.java)

## Promised method signatures
| Owner | Methods |
|---|---|
| Ashish | MemberService.findAllActive(), PassbookService.getBalance(memberId), PassbookService.totalSavings(from,to), LoanService.totalOutstanding(), LoanService.outstandingFor(memberId) |
| Adithya | MeetingService.listBetween(from,to), MeetingService.attendanceSummary(from,to), ProductService.lowStock(), LedgerService.totalIncome(from,to), LedgerService.totalExpense(from,to) |
| Yogeswaran | DataTable, DateField, Dialogs usage examples |
| Althaf | Database.connect(), Validator.*, AuditLog.record(action, table, id, details) |
