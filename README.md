## Project Name:
library-management-system
## Introduction:
libarray management system is a software application used to manage library records it helps to maintain book details ,student details and book issue and returning records.it reduces manual work.
## stakeholders:
1) Admin:
2) librarian:
3) students:
4) teachers:
5) staff:
6) management:

## user story:
|US-1| As an student i want to reg on the system so that i can access library services|
|US-2| As an student i want to search for books so that i can find required books|
||US-3| As an librarian i want to add new books so that can student can boorrow them |
|US-4| As an student i want to borrow books so i can can read them|
|US-5| As an librarian i want to update book details so that record remain correct|
|US-6| As an management i want to monitor library activities so that i can manage library properly|

## Acceptance Criteria
US-1:Student Reg
**Given** The student is on reg page
**When** Valid details are entered
**Then** The system should create a new student account
US-2: Student Login
**Given** The student has reg account
**When** correct details are entered 
**Then** Student login successfully
US-3: Manage books
**Given** The admin is login
**When** Admin adds book details
**Then** system saves that details
US-4: Return books
**Given** Book is issued students
**When** Librarian accept return books
**Then** The books status is updated is available
US-5: Issue books
**Given** Student is reg 
**When** librarian issues a books
**Then** the book issued is record
US-6: Add books
**Given** Librarian is login
**When** The book details are entered
**Then** The system add a new book

## Definition of Ready(DoR)
 -Description is clear 
 -Acceptance criteria are Defined.
 -Story is estimated
 -Dependencies are identified.
 -story is prioritized
 
 ## Definition of Done(DOD)
 -Coding is completed.
 -code is reviewed
 -Unit testing is completed
 -Quality testing is passed
 -Documentation is updated
 -Feature is deployed to staging






