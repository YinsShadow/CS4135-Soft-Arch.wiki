# Event Storming Outcomes
## Flow 1: Book Borrowing
Type | Item
-- | --
Actors | Patron, Librarian, System
Commands | SearchBooks, SelectBook, BorrowBook, ReserveBook
Domain Events | BookSearched, BookSelected, BorrowingInitiated, BookBorrowed, LoanCreated, AvailabilityUpdated, DueDateSet
Policies | When DueDateApproaching → SendReminderNotification
Hotspots | What happens if a patron borrows while having unpaid fines? How to handle when reserved book becomes available?
Uncertainties | Should borrowing be blocked immediately upon exceeding limit, or allow with warning?


## Flow 2: Returns & Fines
Type | Item
-- | --
Actors | Patron, Librarian, System
Commands | SearchBooks, SelectBook, BorrowBook, ReserveBook
Domain Events | BookSearched, BookSelected, BorrowingInitiated, BookBorrowed, LoanCreated, AvailabilityUpdated, DueDateSet
Policies | When DueDateApproaching → SendReminderNotification
Hotspots | What happens if a patron borrows while having unpaid fines? How to handle when reserved book becomes available?
Uncertainties | Should borrowing be blocked immediately upon exceeding limit, or allow with warning?

## Flow 3: Catalog Management
Type | Item
-- | --
Actors | Librarian, System
Commands | AddBook, UpdateMetadata, RemoveBook, AddCopy
Domain Events | BookAdded, MetadataUpdated, BookRemoved, CopyAdded, CopyRemoved
Policies | When BookRemoved → MarkAllCopiesAsUnavailable
Hotspots | What if a book is on loan and librarian removes it? Handling duplicate ISBN entries
Uncertainties | Should removed books be soft-deleted or hard-deleted?

## Flow 4: Reservations
Type | Item
-- | --
Actors | Patron, System
Commands | PlaceReservation, CancelReservation, NotifyAvailability
Domain Events | ReservationPlaced, ReservationCancelled, CopyBecameAvailable, PatronNotified
Policies | When CopyBecameAvailable AND HasActiveReservation → NotifyPatron, HoldForDays
Hotspots | Multiple patrons reserving same book - FIFO or priority? What if patron doesn't collect after notification?
Conflicts | Active borrower vs. waiting reservation queue

# Translations of Insights
## Insights 1
_"Patrons sometimes try to borrow books even when they have unpaid fines. We need consistent rules."_

Aspect | Details
-- | --
Source | Librarian interview
Impact | Added invariant in Borrowing Context: "Patron cannot borrow if total fines > €10"
Model Change | Added PatronEligibilityService domain service. Created BorrowingPolicy aggregate with eligibility rules.
Backlog Item | Implement validatePatronEligibility() before loan creation

## Insights 2
_"When a popular book is reserved by multiple patrons, we need to manage the queue fairly."_

Aspect | Details
-- | --
Source | Library manager workshop
Impact | Created Reservation Queue as separate aggregate
Model Change | New ReservationQueue aggregate with FIFO ordering. Domain event ReservationPositionChanged added.
Backlog Item | Implement queue management logic with expiration timers

## Insights 3
_"Librarians want to waive fines in special circumstances (lost books returned, first-time offenders)."_

Aspect | Details
-- | --
Source | Staff feedback session
Impact | Added FineWaived domain event with reason tracking
Model Change | Fine aggregate now includes waivedReason and waivedBy fields. Added WaiveFine command with authorization check.
Backlog Item | Admin UI for fine management with audit log

## Insights 4
_"The system should automatically remind patrons before books are due."_

Aspect | Details
-- | --
Source | User survey
Impact | Created scheduled policy
Model Change | Added policy: DueDateApproaching (3 days before) → SendReminder. Created NotificationService as new domain service.
Backlog Item | Implement batch job for due date reminders

# Domain Storytelling
## Story 1 - Borrowing a Book
A student logs into the E-Library system and browses the book catalogue. The student selects a book and requests to borrow it. The system validates the student’s borrowing limit and checks the availability of the selected book. If the checks pass, the system creates a BorrowRecord, assigns a due date, and marks the book as unavailable. 

## Story 2 - Overdue Fine Processing
At midnight each day, the system automatically checks all active BorrowRecords. If a borrow record has passed its due date, the system marks the book as overdue and triggers a FineCreated event. The student is notified of the outstanding fine and can settle it through the simulated payment gateway. 

## Story 3 - Paying or Waiving a Fine
The student navigates to the My Fines section and selects a fine to pay. The system processes the payment via the PaymentGatewayService, updates the Fine status to PAID, and records the payment details. If an admin or librarian needs to waive a fine, they trigger the waive() command through the administrative interface, updating the Fine status to WAIVED without requiring payment. 

These stories capture the main actor roles, triggers, system responses, and outcomes, reinforcing a consistent ubiquitous language (e.g., borrow, fine, payment, waive) across the system.
