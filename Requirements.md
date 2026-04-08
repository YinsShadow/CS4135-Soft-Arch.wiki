# Requirements Analysis & SRS
## Functional Requirements

ID | Requirement | Actor | Service
-- | -- | -- | --
FR-01 | Users can register with name, email, and password | All Users | User Service
FR-02 | Users can log in and receive a JWT token for authenticated requests | All Users | User Service
FR-03 | Librarian can promote a user to Admin or Staff role | Librarian | User Service
FR-04 | Users can browse and search the book catalogue by title, author, or category | All Users | Catalogue Service
FR-05 | Librarian can add, edit, and delete books including cover image upload | Librarian | Catalogue Service
FR-06 | System displays real-time availability status for each book | All Users | Catalogue Service
FR-07 | Students can borrow a book if under their borrowing limit (max 5 active loans) | Student | Borrowing Service
FR-08 | System assigns a 14-day due date on borrow and sends an automated reminder | System | Borrowing Service
FR-09 | Books are automatically marked as returned when the due date elapses | System | Borrowing Service
FR-10 | Faculty members can place long-term holds on course materials | Faculty | Borrowing Service
FR-11 | System calculates a fine of $0.50 per day for overdue books | System | Fine Service
FR-12 | Users can pay outstanding fines through a simulated payment gateway | All Users | Fine Service
FR-13 | Librarian can access an admin dashboard with circulation statistics and reports | Librarian | Fine Service
FR-14 | Users can view their full borrowing history and all current active loans | All Users | Borrowing Service


## Non-Functional Requirements
ID | Requirement | Actor | Service
-- | -- | -- | --
FR-01 | Users can register with name, email, and password | All Users | User Service
FR-02 | Users can log in and receive a JWT token for authenticated requests | All Users | User Service
FR-03 | Librarian can promote a user to Admin or Staff role | Librarian | User Service
FR-04 | Users can browse and search the book catalogue by title, author, or category | All Users | Catalogue Service
FR-05 | Librarian can add, edit, and delete books including cover image upload | Librarian | Catalogue Service
FR-06 | System displays real-time availability status for each book | All Users | Catalogue Service
FR-07 | Students can borrow a book if under their borrowing limit (max 5 active loans) | Student | Borrowing Service
FR-08 | System assigns a 14-day due date on borrow and sends an automated reminder | System | Borrowing Service
FR-09 | Books are automatically marked as returned when the due date elapses | System | Borrowing Service
FR-10 | Faculty members can place long-term holds on course materials | Faculty | Borrowing Service
FR-11 | System calculates a fine of $0.50 per day for overdue books | System | Fine Service
FR-12 | Users can pay outstanding fines through a simulated payment gateway | All Users | Fine Service
FR-13 | Librarian can access an admin dashboard with circulation statistics and reports | Librarian | Fine Service
FR-14 | Users can view their full borrowing history and all current active loans | All Users | Borrowing Service

<!--EndFragment-->
</body>
</html>
