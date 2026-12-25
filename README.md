# LibTrack: Campus Library Book Borrowing System

## About the project
LibTrack is a web application through which students borrow books from a campus library and librarians manage the catalogue and loans.

## Main features
1. Sign in and search the catalogue
2. Borrow and return books with due dates; copy counts update automatically
3. In-app notices for new loans, due dates and overdue books
4. Filter loan records and export them to Excel and PDF

## Web pages and actions
- **Sign in:** the user enters a username and password. The user's role (Member or Librarian) decides what they can do.
- **Catalogue:** members search by title, author or category and see how many copies are available.
- **Borrowing:** a member opens an available book and selects **Borrow**. The loan is due in 14 days, and a member can have up to three loans.
- **Returns:** the librarian marks a loan as returned, and the copy becomes available again.
- **My Loans:** members see their borrowed books, due dates, return dates, status and notices.
- **Reports and dashboard:** the librarian sees books on loan, overdue loans and popular books, and exports reports.

## Technology
Next.js (web client), NestJS (services), PostgreSQL (data), RabbitMQ (events) and Docker Compose (deployment).

## Reused components and tools
- [Open Library Books API](https://openlibrary.org/dev/docs/api/books): book details from an ISBN
- [ExcelJS](https://github.com/exceljs/exceljs): Excel export
- GitHub, Trello and Figma: repository, task board and design
