* [Use case 1.1.1: Related User Story: US 01.01.01](#1.01.01)  


| TYPE | DESCRIPTION|
| ------------- |---------------------------------------------------------|
| ID |   <a name="1.01.01">**1.01.01**</a>  |
| Name |Owner adds a book  |
| Participating Actors|Owner |
|Goal |As a user I want to add a new book, with book information and (optionally) a photo. |
|Trigger | Owner selects "Add" button. |
| Precondition |Owner has an account, owner wants to add a book. |
| Postcondition|A new book is created with status "Available" |
|Basic Flow| 1. System prompts owner to enter book information<br>2. Owner enters book information into prompts<br>3. Owner selects "save" button<br>4. System saves book to database. System presents previous screen  |
|Alternative Flow|2.1 Owner selects "cancel" button<br>2.2 System reverts to previous screen. System doesn't save book information  |
|Exception Flow|*Essential field exception:*<br>3.1 Owner selects "Save" button without one of the following: Book Title, Book Author.<br>3.2 System refuses to save, prompts owner to fully fill required fields  |
|Includes| [Use Case 2](#01.01.02) and [Use Case 3](#01.01.03)|
