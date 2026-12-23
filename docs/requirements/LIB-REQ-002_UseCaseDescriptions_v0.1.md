# LibTrack Use Case Descriptions

| CI ID | Version | Status | Owner | Date |
|---|---|---|---|---|
| LIB-REQ-002 | 0.1 | Draft | Ebawak Gebisa | 2026-12-22 |

Actor for all use cases: **Student**

## UC-01: Log in
- **Requirements:** FR-01, FR-02, FR-03
- **Precondition:** The student has an account.
- **Main flow:**
  1. The student opens the login page.
  2. The student enters a username and password.
  3. The system checks the details.
  4. The system opens the dashboard.
- **Alternative flow:** If the details are wrong, the system shows an error message and stays on the login page.
- **Postcondition:** The student is logged in.

## UC-02: View books
- **Requirements:** FR-04
- **Precondition:** The student is logged in.
- **Main flow:**
  1. The system opens the dashboard.
  2. The system shows each book's title, author and availability.
- **Alternative flow:** If the book list cannot be loaded, the system shows an error message.
- **Postcondition:** The student sees the book list.

## UC-03: Borrow a book
- **Requirements:** FR-05, FR-06, FR-07, FR-08
- **Precondition:** The student is logged in and viewing the dashboard.
- **Main flow:**
  1. The student chooses an available book.
  2. The student selects Borrow.
  3. The system records the loan with the user, book and date.
  4. The system marks the book as unavailable.
  5. The system shows a confirmation message.
- **Alternative flow:** If the book is unavailable, the system does not allow it to be borrowed.
- **Postcondition:** The loan is recorded and the availability is updated.

## Revision history
| Version | Date | Author | Description |
|---|---|---|---|
| 0.1 | 2026-12-22 | Ebawak Gebisa | First draft |
