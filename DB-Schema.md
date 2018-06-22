![](https://user-images.githubusercontent.com/3792147/41755332-219c18ea-75ad-11e8-9e8d-a6dbd90f3e30.png)

Quick Database Diagram Code:
```
Customer
---
id pk int
name string
cpf string unique
phone string
address string

PromissoryNote
---
id pk
barCode 
totalAmount decimal
amountPaid decimal
customerId int FK >- Customer.id
dailyBalanceId int FK >- DailyBalance.id
timestamps

Installment
---
id pk
amount decimal
dueDate date
status enum(open,overdue,partially_paid,fully_paid,voided)
promissoryNoteId int FK >- PromissoryNote.id
timestamps

Payment
---
id pk
amount decimal
paymentMethod string
customerId int FK >- Customer.id
installmentId int FK >-< Installment.id
dailyBalanceId int FK >- DailyBalance.id

Refund
---
id pk
amount decimal
customerId int FK >- Customer.id
paymentId int FK >-< Payment.id

DailyBalance
---
id pk
date date unique
status (open,closed)
```