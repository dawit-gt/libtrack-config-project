# Software Requirements Specification (SRS)
## Campus Library Book Borrowing System (LibTrack)

| Field | Value |
|---|---|
| CI ID | LIB-REQ-001 |
| Version | 0.1 |
| Status | Draft |
| Category | REQ |
| Owner | Ebawak Gebisa (Requirements Analyst) |
| Baseline | BL1 |
| Date | 2026-12-22 |

## 1. Introduction

### 1.1 Purpose
This document defines the requirements of LibTrack. It is the reference for design, development, testing, change requests and the Functional Configuration Audit.

### 1.2 Scope
LibTrack is a simple web prototype with a login page, a service list (dashboard) page, a core "Borrow a Book" action and JSON data files. The project emphasizes the Software Configuration Management process rather than programming complexity.

### 1.3 References
- LIB-SCM-002, Software Configuration Management Plan
- LIB-SCM-003, Configuration Item Register
- LIB-REQ-002, Use Case Descriptions

## 2. Overall description

### 2.1 User
A student who logs in, views the available books and borrows one.

### 2.2 Operating environment
A web browser.

### 2.3 Assumptions
- User accounts already exist in `users.json`; there is no self-registration.
- Returning books, fines and librarian functions are outside this version.

## 3. Functional requirements

| ID | Requirement | Priority |
|---|---|---|
| FR-01 | The system shall let a user log in with a username and password. | High |
| FR-02 | The system shall reject invalid login details and show an error message. | High |
| FR-03 | The system shall allow access to the dashboard only after a successful login. | High |
| FR-04 | The dashboard shall list the books with their title, author and availability. | High |
| FR-05 | The system shall let a logged-in user borrow an available book. | High |
| FR-06 | The system shall prevent the borrowing of an unavailable book. | High |
| FR-07 | The system shall record each loan with the user, book and borrow date. | High |
| FR-08 | The system shall update a book's availability after it is borrowed. | High |

## 4. Non-functional requirements

| ID | Requirement |
|---|---|
| NFR-01 | The system shall run in a web browser. |
| NFR-02 | The pages shall be simple enough to use without training. |

## 5. Data requirements

| File | Content |
|---|---|
| `src/data/users.json` | User accounts |
| `src/data/books.json` | Book details and availability |
| `src/data/loans.json` | Borrowing records |
| `src/data/schema.json` | Structure of the data files |

## 6. Constraints
- The system is built with HTML, CSS and JavaScript.
- Source code and data files use lowercase names without spaces.
- Every controlled file has a CI ID, version and owner in the CI Register.
- After baselining, this document changes only through an approved Change Request.

## 7. Release requirements

| Release | Contents |
|---|---|
| v1.0 | Initial working system: login, dashboard, borrow action and JSON data |
| v1.1 | System after implementation of approved Change Requests |

## 8. Traceability

| Feature | Requirements | Main CIs | Test cases |
|---|---|---|---|
| Login | FR-01 to FR-03 | LIB-SRC-001, LIB-DBS-001 | LIB-TST-002 |
| Dashboard | FR-04 | LIB-SRC-002, LIB-DBS-002 | LIB-TST-003 |
| Borrow a Book | FR-05 to FR-08 | LIB-SRC-004, LIB-DBS-002, LIB-DBS-004 | LIB-TST-004 |

## Revision history

| Version | Date | Author | Description |
|---|---|---|---|
| 0.1 | 2026-12-22 | Ebawak Gebisa | First draft |
