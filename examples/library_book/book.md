# The library book
## Use
- A member borrows the book from its shelf. While it is out, late or not, nobody can borrow it.
- The day passes when the book has to be back. If it is out, it is late now. A book on its shelf is never late, and a late book stays late.
- A member returns the book, late or not. It is on its shelf again, and the next loan starts without a reminder. If the book is on its shelf, there is nothing to return.
- The library looks by itself for a late book, and can send a reminder.

## Criteria
- **AC1** The library reminds a member about a late book, and only once for each loan. (P1, P2)
  - If the book is late and the library sent no reminder yet, it sends one to the member, and it remembers that.
  - If the book is on its shelf, or out and not late, the library does nothing.
  - If the book is late and the library sent the reminder already, it does nothing.

## Not in this plan
- How many days a loan has.
- A second member who waits for the book.

## Promises

- **P1** In the end, no book is late without a reminder.
- **P2** A reminder always goes to the member who has the book.
