* [Use case 1.1.1: Related User Story: US 01.01.01](#1.01.01): Owner adds a book
* [Use case 1.2.1: Related User Story: US 01.02.01](#1.02.01): Scanfill Book Description
* [Use case 1.3.1: Related User Story: US 01.03.01](#1.03.01): Book status
* [Use case 1.4.1: Related User Story: US 01.04.01](#1.04.01): View books
* [Use case 1.5.1: Related User Story: US 01.05.01](#1.05.01): View books by status(Available)
* [Use case 1.5.2: Related User Story: US 01.05.02](#1.05.01): View books by status(Requested)
* [Use case 1.5.3: Related User Story: US 01.05.03](#1.05.01): View books by status(Accepted)
* [Use case 1.5.4: Related User Story: US 01.05.04](#1.05.01): View books by status(Borrowed)
* [Use case 1.6.1: Related User Story: US 01.06.01](#1.06.01): Edit book
* [Use case 1.7.1: Related User Story: US 01.07.01](#1.07.01): Delete book
* [Use case 2.1.1: Related User Story: US 02.01.01](#2.01.01): Account creation
* [Use case 2.1.2: Related User Story: US 02.01.02](#2.01.01): Account login
* [Use case 2.2.1: Related User Story: US 02.02.01](#2.02.01): View my profile
* [Use case 2.2.2: Related User Story: US 02.02.02](#2.02.01): Edit my profile
* [Use case 2.3.1: Related User Story: US 02.03.01](#2.03.01): View any profile
* [Use case 2.3.2: Related User Story: US 02.03.02](#2.03.01): Search for user
* [Use case 3.1.1: Related User Story: US 03.01.01](#3.01.01): Search for books
* [Use case 3.2.1: Related User Story: US 03.02.01](#3.02.01): View Available books as Borrower
* [Use case 3.2.2: Related User Story: US 03.02.01](#3.02.02): View Requested books as Borrower
* [Use case 4.1.1: Related User Story: US 04.01.01](#4.01.01): borrower request a book 
* [Use case 4.2.1: Related User Story: US 04.02.01](#4.02.01): Borrower view requested books
* [Use case 4.3.1: Related User Story: US 04.03.01](#4.03.01): Owner get notified of request
* [Use case 4.4.1: Related User Story: US 04.04.01](#4.04.01): Owner view requests of a book 
* [Use case 5.1.1: Related User Story: US 05.01.01](#5.01.01):Owner accept a request
* [Use case 5.2.1: Related User Story: US 05.02.01](#5.02.01): Owner decline a request
* [Use case 5.3.1: Related User Story: US 05.03.01](#5.03.01): borrower gets notified for a accept
* [Use case 5.4.1: Related User Story: US 05.04.01](#5.04.01): Borrower view  books of accepted books 
* [Use case 6.1.1: Related User Story: US 06.01.01](#6.01.01): Owner lends book to borrower
* [Use case 6.2.1: Related User Story: US 06.02.01](#6.02.01): Borrower accept book
* [Use case 6.3.1: Related User Story: US 06.03.01](#6.03.01): View borrowed books
* [Use case 7.1.1: Related User Story: US 07.01.01](#7.01.01): Borrower hands over books
* [Use case 7.2.1: Related User Story: US 07.02.01](#7.02.01): Owner receives the book
* [Use case 8.1.1: Related User Story: US 08.01.01](#8.01.01): offering_attach_photo
* [Use case 8.2.1: Related User Story: US 08.02.01](#8.02.01): offering_delete_photo
* [Use case 8.3.1: Related User Story: US 08.03.01](#8.03.01): View photo
* [Use case 9.1.1: Related User Story: US 09.01.01](#9.01.01): Specify_location
* [Use case 9.2.1: Related User Story: US 09.02.01](#9.02.01): View_location
* [Use case 10.1.1: Related User Story: Wow](#10.01.01): User Review
* [Use case 10.2.1: Related User Story: Wow](#10.02.01): Owner Reviews Borrower
* [Use case 10.3.1: Related User Story: Wow](#10.03.01): Borrower Reviews Owner



| TYPE | DESCRIPTION|
| ------------- |---------------------------------------------------------|
| ID |   <a name="1.01.01">**1.01.01**</a>  |
| Name |Owner adds a book  |
| Participating Actors|Owner |
|Goal |As a user I want to add a new book, with book information and (optionally) a photo, so that this book can be borrowed by other users.|
|Trigger | Owner selects "Add" button. |
| Precondition |Owner has an account, owner wants to add a book. |
| Postcondition|A new book is created with status "Available" |
|Basic Flow| 1. System prompts owner to enter book information<br>2. Owner enters book information into prompts<br>3. Owner selects "save" button<br>4. System saves book to database. System presents previous screen  |
|Alternative Flow|2.1 Owner selects "cancel" button<br>2.2 System reverts to previous screen. System doesn't save book information  |
|Exception Flow|*Essential field exception:*<br>3.1 Owner selects "Save" button without one of the following: Book Title, Book Author.<br>3.2 System refuses to save, prompts owner to fully fill required fields  |
|Includes| [Use Case 1.2.1](#1.02.01) and [Use Case 1.3.1](#1.03.01)|

 
| TYPE | DESCRIPTION|
| ------------- |---------------------------------------------------------|
| ID |   <a name="1.02.01">**1.02.01**</a>  |
| Name |Scanfill Book Description  |
| participating Actors| Owner |
| Goal |  As an owner, I want to be able to scan a book's barcode and have it fill in the book, so that others can access to the information of book.|
| Trigger |Owner selects the scanned book option (during add or edit book)  |
| Precondition |Barcode is valid, Owner is adding or editing a book |
| Postcondition |Book information is filled in  |
| Basicflow |1. Owner selects scan book option<br>2. System presents a screen for the owner to scan a barcode with camera<br>3. Owner hovers over barcode<br>4. When the system detects barcode, it notifies the owner and fills in book description (minimum ISBN)<br>  |
| Alternative flow |2.1 Owner selects back during barcode scan<br>2.2 System reverts to the previous screen, with no information filled<br>  |
| Exception flow |3.1 Barcode information hash can't be found in database<br>3.2 System notifies the user that barcode read was barcode<br>  |
|Includes|  |

| TYPE | DESCRIPTION|
| ------------- |---------------------------------------------------------|
| ID |   <a name="1.03.01">**1.03.01**</a>  |
| Name |Book status  |
| Participating Actors| Owner, Borrower  |
| Goal |As a user, I want to be able to view the status of a book, so that I can clearly to see my properties.|
| Trigger |User selects a book  |
| Precondition |book exists, the user has a valid account |
| Postcondition | |
| Basicflow |1. User selects for more book information<br>2. System presents more book information<br>3. User can read the status of a book<br>4. The user presses back<br>5. System reverts to previous screen<br>  |
| Alternative flow |  |
| Exception flow |  |
|Includes|  |

| TYPE | DESCRIPTION|
| ------------- |---------------------------------------------------------|
| ID |   <a name="1.04.01">**1.04.01**</a>  |
| Name |View books  |
|Participating Actors |Owner |
| Goal |As an owner, I want to be able to view summarized information of all my books,so that other user and I can clearly know the information of each available book|
| Trigger |Owner selects "view books" panel|
| Precondition  |Owner has books, Owner is logged in  |
| Postcondition |Summarized information of all owner's books is presented |
| Basicflow |1. Owner selects view books<br>2. System presents a list of owned books, with an image (blank), title, author, status, and whose currently borrowing it (empty)<br>  |
| Alternative flow |  |
| Exception flow |3.1 Owner has no books<br>3.2 System notifies user has no books<br>  |
|Includes|  |


| TYPE | DESCRIPTION|
| ------------- |---------------------------------------------------------|
| ID |   <a name="1.05.01">**1.05.01**</a>  |
| Name |View books by status (Available)  |
| Participating Actors| Owner  |
| Goal |As an owner, I want to be able to view my books that are available, so that I know whether books are available or not|
| Trigger |Owner has books
| Precondition |Owner has available books|
| Postcondition |List of available books with description are presented |
| Basicflow |1. Owner selects the available button in his books<br>2. System presents a list of owner's available books<br>3. Owner selects back button<br>4. System reverts to previous screen.<br>  |
| Alternative flow |  |
| Exception flow |  |
|Includes|  |


| TYPE | DESCRIPTION|
| ------------- |---------------------------------------------------------|
| ID |   <a name="1.05.02">**1.05.02**</a>  |
| Name |View books by status (Requested)  |
|Participating Actors| Owner  |
| Goal |As an owner, I want to be able to view my books that are available  |
| Trigger |Owner tap "Requested" icon on the screen   |
| Precondition |Owner has requested books |
| Postcondition |List of requested books with description are presented |
| Basicflow |1. Owner selects the Requested button in their books<br>2. System presents a list of owner's available books<br>3. Owner slects back button<br>4. System reverts to previous screen.<br>  |
| Alternative flow |  |
| Exception flow |  |
|Includes|  |

 
| TYPE | DESCRIPTION|
| ------------- |---------------------------------------------------------|
| ID |   <a name="1.05.03">**1.05.03**</a>  |
| Name |View books by status (Accepted)  |
|Participating Actors| Owner|
| Goal |As an owner, I want to be able to view my books that are accepted, so that I can know which books I accepte the borrowing request.|
| Trigger |Owner tap "accepted" icon on the screen   |
| Precondition |Owner has accepted books |
| Postcondition |List of Accepted books with description are presented |
| Basicflow |1. Owner selects the Accepted button in his books<br>2. System presents a list of owner's available books<br>3. Owner selects back button<br>4. System reverts to previous screen.<br>  |
| Alternative flow |  |
| Exception flow |  |
|Includes|  |

| TYPE | DESCRIPTION|
| ------------- |---------------------------------------------------------|
| ID |   <a name="1.05.04">**1.05.04**</a>  |
| Name |View books by status (Borrowed)  |
|Participating Actors| Owner|
| Goal |As an owner, I want to be able to view my books that are borrowed, so that I can know what book are borrowed away|
| Trigger |Owner tap "Borrowed" icon on the screen   |
| Precondition |Owner has borrowed books |
| Postcondition |List of borrowed books are presented |
| Basicflow |1. Owner selects the Borrowed button in his books<br>2. System presents a list of owner's available books<br>3. Owner selects back button<br>4. System reverts to previous screen.<br>  |
| Alternative flow |  |
| Exception flow |  |
|Includes|  |

 
| TYPE | DESCRIPTION|
| ------------- |---------------------------------------------------------|
| ID |   <a name="1.06.01">**1.06.01**</a>  |
| Name |Edit Book  |
|Participating Actors| Owner|
| Goal |As an owner, I want to be able to edit a previously existing book, so that I can change the existed book information |
| Trigger |Book Owner selects the book from the owner’s book list (see 01.03.01, 1.05.xx)|
| Precondition |Book Owner has a book to edit.  |
| Postcondition |System saves changes to the owner’s book and returns them to book view page|
| Basicflow |1. Owner selects edit option after viewing a book<br>2. System sends owner to a book editor page.<br>3. Owner fills or edits in fields<br>4. Book owner selects save changes option.<br>5. System saves and updates changes and book owner is returned to previous screen.<br>  |
| Alternative flow |  |
| Exception flow |1. Owner presses saved with empty essential fields<br>2. System refuses to save and notifies owner that required fields must be filled.<br>  |
|Includes|  |


| TYPE | DESCRIPTION|
| ------------- |---------------------------------------------------------|
| ID |   <a name="1.07.01">**1.07.01**</a>  |
| Name |Delete Book  |
|Participating Actors| Owner|
| Goal |As an owner, I want to be able to delete one of my books, so that other users would no longer see this book |
| Trigger |Owner selects delete book from edit menu (1.06.01)
| Precondition |Owner owns selected book, owner has a book  |
| Postcondition |Book is deleted, all people that requested book are notified|
| Basicflow |1. Owner selects a book<br>2. Owner selects delete book<br>3. system deletes the book<br>4. System notifies all affected requesting users<br>5. System returns owner to previous screen<br>  |
| Alternative flow |  |
| Exception flow |3.1 Book is "accepted" or "borrowed"<br>3.2 system notifies owner that book can not be deleted for above reason<br>3.3 System returns to edit book screen.<br>  |
|Includes|  |

| TYPE | DESCRIPTION|
| ------------- |---------------------------------------------------------|
| ID |   <a name="2.01.01">**02.01.01**</a>  |
| Name |Account creation  |
| Participating Actors| User|
| Goal |As a new user, I want to be able to create a new account with a unique username and some information, so that user information is stored and can be retrieved later.  |
| Trigger |User opens the app|
| Precondition |User is not already logged in|
| Postcondition |new user now has a viable account|
| Basicflow |1. User clicks "register new user"<br> 2. System prompts user to fill in information<br> 3. User enters information<br> 4. User presses "register"  |
| Alternative flow |  |
| Exception flow |  |
|Includes|  |

| TYPE | DESCRIPTION|
| ------------- |---------------------------------------------------------|
| ID |   <a name="2.01.02">**02.01.02**</a>  |
| Name |Account Login  |
| Participating Actors| User|
| Goal |As an existing user, I want to be able to log into my account. Authorize this user to retrieve and change data for this account.  |
| Trigger |User opens the app|
| Precondition |user is not already logged in  |
| Postcondition |user is now logged in|
| Basicflow |1. User enters the username and password.<br>2. User select “Login” button.<br>3. User is logged in and the user profile is displayed<br>Alternative flow:<br>  |
| Alternative flow |  |
| Exception flow |3.2 System notifies user to try again<br>3.3 after repeated failures, system locks out login for a period of time.<br>Includes:<br>  |
|Includes|  |

| TYPE | DESCRIPTION|
| ------------- |---------------------------------------------------------|
| ID |   <a name="2.02.01">**02.02.01**</a>  |
| Name |View My Profile  |
| Participating Actors| User|
| Goal |As a user, I want to be able to view my profile. So user can see the profile.  |
| Trigger |User selects “Profile” option(button)|
| Precondition |User have an account and is logged in.  |
| Postcondition |The user profile updated |
| Basicflow |1. User selects “Profile” button.<br>2. User profile, search bar and edit profile button are displayed.<br>  |
| Alternative flow |  |
| Exception flow |  |
|Includes|  |

| TYPE | DESCRIPTION|
| ------------- |---------------------------------------------------------|
| ID |   <a name="2.02.02">**02.02.02**</a>  |
| Name |Edit Profile  |
| Participating Actors| User|
| Goal |As a user, I want to be able to edit and update my profile. So user can change his profile information and store it.  |
| Trigger |User selects edit profile button.|
| Precondition |User has a valid account  |
| Postcondition |User profile is edited and updated.|
| Basicflow |1. User selects the edit profile.<br>2. User edits contact information in the text box.<br>3. User edits profile picture by selecting profile picture<br>4. User select “Save” Button to save the edited profile.<br>  |
| Alternative flow |  |
| Exception flow |  |
|Includes|  |

| TYPE | DESCRIPTION|
| ------------- |---------------------------------------------------------|
| ID |   <a name="2.03.01">**02.03.01**</a>  |
| Name |View Any Profile  |
| Participating Actors| User, User2|
| Goal |As a user, I want to be able view a profile of a given username. So user can see other's profile information.  |
| Trigger |User selects a profile.|
| Precondition |user2 is a valid user  |
| Postcondition |??? |
| Basicflow |1. User selects a profile<br>2. System presents user with profile information<br>  |
| Alternative flow |  |
| Exception flow |  |
|Includes| [Use Case 2.1.1](#2.01.01)|

| TYPE | DESCRIPTION|
| ------------- |---------------------------------------------------------|
| ID |   <a name="2.03.02">**02.03.02**</a>  |
| Name |Search for user  |
| Participating Actors| User, User2|
| Goal |User typw in keyword to search other user. So user can search other users.  |
| Trigger |As a user, I want to be able to search for a user of a given username  |
| Precondition |User selects the search bar in profile screen.
| Postcondition |user2 is a valid user  |
| Basicflow |1. User selects search bar<br>2. System prompts user to enter in information<br>3. User enters in a user Name<br>4. System shows all profiles matching that database<br>  |
| Alternative flow |  |
| Exception flow |  |
|Includes|  |

| TYPE | DESCRIPTION|
| ------------- |---------------------------------------------------------|
| ID |   <a name="3.01.01">**03.01.01**</a>  |
| Name |Search Books|
|participating actor| User |
| Goal |Display a list of book titles that contains the keyword. So user can select from this list of books.|
| Trigger |User types in the keyword and hit enter.|
| Precondition |User selected “Borrow Books”.|
| Postcondition |A list title of book that are not currently accepted or borrowed is displayed.|
| Basicflow |1. User enters the keyword.<br>2. User hit enter.<br>3. A list of book titles that their descriptions contain the key words are displayed |
| Alternative flow | None |
| Exception flow | None |
|Includes| [Use Case 6.2.1](#6.02.01) and [Use Case 1.5.1](#1.05.01)|

| TYPE | DESCRIPTION|
| ------------- |---------------------------------------------------------|
| ID |   <a name="3.02.01">**03.02.01**</a>  |
| Name |View Available books as borrower|
|participating actor| Borrower |
| Goal |As a borrower, I want to be able to view all the books are available|
| Trigger | |
| Precondition |Inside Borrower tab|
| Postcondition |A list view of possible books to be borrowed are displayed|
| Basicflow |1. Borrower taps "available" tab <br>2. System presents books that are available. |
| Alternative flow | None |
| Exception flow | None |
|Includes| |

| TYPE | DESCRIPTION|
| ------------- |---------------------------------------------------------|
| ID |   <a name="3.02.02">**03.02.02**</a>  |
| Name |View requested books as borrower|
|participating actor| Borrower |
| Goal |As a borrower, I want to be able to view all the books that are requested|
| Trigger | |
| Precondition |Inside Borrower tab|
| Postcondition |A list view of possible books to be borrowed are displayed|
| Basicflow |1. Borrower taps "requested" tab <br>2. System presents books that are available. |
| Alternative flow | None |
| Exception flow | None |
|Includes| |


| TYPE | DESCRIPTION|
| ------------- |---------------------------------------------------------|
| ID |   <a name="4.01.01">**04.01.01**</a>  |
| Name |borrower request a book  |
| Participating Actors | Owner , Book , borrower |
| Goal |As a borrower, I want to request a book that is not currently accepted or borrowed, So user could know if he or she could borrow this book.|
| Trigger | click on “books available”  to view books available |
| Precondition |This book is available for borrower<br>a borrower wants to send a request for a book|
| Postcondition |For owner, the book in Owner list has one more request from others.<br>For borrower, this book will appear in his requested book list and disappear in available list.<br>For owner, A request from this borrower would appear in a request list of the book<br>For owner, the notification number in the red button adds one<br>|
| Basicflow |1.	a borrower wants request a book and that book is available<br>2.	Borrower click “available”  to view books available in library<br>3.	Click the request button to send a request<br>  |
| Alternative flow |  |
| Exception flow |Borrower cannot request a book whose status is borrowed or accepted<br>  |
|Includes| [Use Case 1.5.1](#1.05.01) and [Use Case 3.2.1](#3.02.01) |

| TYPE | DESCRIPTION|
| ------------- |---------------------------------------------------------|
| ID |  <a name="4.02.01">**04.02.01**</a>  |
| Name |Borrower view requested books  |
| Participating Actors|Book , borrower |
| Goal |As a borrower, I want to view a list of books I have requested, each book with its description, and owner username, So borrower could know which books he or she has requested already. |
| Trigger |Borrower click on the requested book button to view the books requested by himself or herself |
| Precondition |A borrower wants to view requested books|
| Postcondition |No change  |
| Basicflow |1.	Borrower wants to view that book list includes all books requested by him or herself<br>2.Borrower click on “requested books” button<br>3. All the books will appear in the requested list<br>  |
| Alternative flow | Borrower could click on swap button in this interface |
| Exception flow | No |
|Includes| [Use Case 1.5.1](#1.05.01) and [Use Case 1.4.1](#1.04.01) |

| TYPE | DESCRIPTION|
| ------------- |---------------------------------------------------------|
| ID |   <a name="4.03.01">**04.03.01**</a>  |
| Name |Owner get notified of request  |
| Participating Actors|Borrower, Owner, book |
| Goal |As an owner, I want to be notified of a request, So I could decide to accept this request in time.  |
| Trigger |borrower click on  button to request a book from books available |
| Precondition |Owner has at least a book in the  library which is available|
| Postcondition |For owner, the notification number in the red button adds one<br>For borrower, The book requested appears in the requested book list<br>For owner, A request appear in the request list of the book<br>|
| Basicflow |1.	a borrow request a book of a owner<br> 2.owner received a message of this request action<br>3.	click on this notification<br>4.	show all the info of this action<br>  |
| Alternative flow |No<br>  |
| Exception flow |The notification may not be the notification of request<br>  |
|Includes| [Use Case 1.3.1](#1.03.01) and [Use Case 1.5.1](#1.05.01) |

| TYPE | DESCRIPTION|
| ------------- |---------------------------------------------------------|
| ID |   <a name="4.04.01">**04.04.01**</a>  |
| Name |Owner view requests of a book  |
| Participating Actor| Owner, book  |
| Goal |As an owner, I want to view all the requests on one of my books, So owner could know which request he or she could decide to accept. |
| Trigger |on “available” to view all his or her books  |
| Precondition |A Owner wants to view requests of his or her books|
| Postcondition |nothing changes  |
| Basicflow |1.	Owner click on “available” button to get the list of all his books first<br>2.	choose one book that he or her concerns<br>3.	click on it to view all the requests<br>  |
| Alternative flow | You could decline or accept a request on the interface |
| Exception flow | NO|
|Includes| [Use Case 1.3.1](#1.03.01) |

| TYPE | DESCRIPTION|
| ------------- |---------------------------------------------------------|
| ID |   <a name="5.01.01">**05.01.01**</a>  |
| Name |Owner accept a request
| Participating Actor| Owner, book, borrower
| Goal |As an owner, I want to accept a request on one of my books. (Any other requests are declined.), So owner could finally decide which borrower he or she is willing to give this book to.
| Trigger |Owner click on “available” to view all his or her books
| Precondition |A owner wants to accept a request<br> There are at least one request for this book|
| Postcondition |For owner, one of requests is accepted.|
| Basicflow |1.	Owner view all his or her books in library<br><br>2.Owner click on book image<br>3.Owner finds there are some requests with all the info<br>4.	choose one request <br>5.click on “accept” button ace |
| Alternative  flow | You could also decline a request on this interface|
| Exception Flow | |
|Includes| [Use Case 1.3.1](#1.03.01) ， [Use Case 1.4.1](#1.04.01) |

| TYPE | DESCRIPTION|
| ------------- |---------------------------------------------------------|
| ID |   <a name="5.02.01">**05.02.01**</a>  |
| Name |Owner decline a request|
| Participating Actor| Owner, book, borrower
| Goal |As an owner, I want to decline a request on one of my books, so owner could have the right not to give the book to a specific person.|
| Trigger |Owner click on “my books“  to view all his or her books|
| Precondition |A owner wants to decline a request<br>This book has at least a request|
| Postcondition |For owner, the request disappear|
| Basicflow |1.Owner click on button “available” to open  his books list <br>2.choose the book he or she wants to view<br>3.choose one request to decline |
| Alternative  flow | You could also decline a request on this interface|
| Exception Flow | |
|Includes| [Use Case 1.3.1](#1.03.01) and [Use Case 1.4.1](#1.05.01) |

| TYPE | DESCRIPTION|
| ------------- |---------------------------------------------------------|
| ID |   <a name="5.03.01">**05.03.01**</a>  |
| Name |borrower gets notified for a accept|
| Participating Actor| Owner, book, borrower
| Goal |As a borrower, I want to be notified of an accepted request, So borrower could know if he or she could get this book in time.|
| Trigger |Owner accept a request and the borrower get notification of this action|
| Precondition |For borrower, the request is not accepted<br>For owner, the request is not accepted|
| Postcondition |For borrower, the notification number adds one in the red button<br>For borrower, the request is accepted<br>For owner, the request for book is accepted and other requests for this book is declined.
| Basicflow |1.Owner click on accept for a request<br>2.borrower receive one more notification<br>3.borrower click on this notification and could see the info |
| Alternative flow | No|
| Exception Flow | The notification may due to swap instead of accept|
|Includes| [Use Case 1.3.1](#1.03.01) and [Use Case 4.3.1](#4.03.01) |

| TYPE | DESCRIPTION|
| ------------- |---------------------------------------------------------|
| ID |   <a name="5.04.01">**05.04.01**</a>  |
| Name |Borrower view  books of accepted books|
| Participating Actor| book, borrower|
| Goal |As a borrower, I want to view a list of books I have requested that are accepted<br> each book with its description, and owner username, So borrower could know which books he or she could get.|
| Trigger |borrower view all the requested books|
| Precondition |A borrower wants to view accepted books|
| Postcondition |Nothing changes|
| Basicflow |1. Borrower click on book requested<br>2. those with status “accepted”  show up|
| Alternative flow | You could click on swap button on this interface|
| Exception Flow | |
|Includes| [Use Case 4.2.1](#4.02.01) |


| TYPE | DESCRIPTION|
| ------------- |---------------------------------------------------------|
| ID |   <a name="6.01.01">**06.01.01**</a>  |
| Name |Owner lends book to borrower  |
| Participating Actors| Owner, Book, Borrower|
| Goal |As an owner, I want to hand over a book by scanning the book ISBN code and denoting the book<br> as borrowed. So that the book can be borrowed by borrower.  |
| Trigger |Owner initiates trade|
| Precondition |This book accepted |
| Postcondition |Book is labeled "borrowed" |
| Basicflow |1. Owner initiates swap<br>2. Owner clicks on scan button in swap menu<br>3. Owner scans ISBN code for this book<br>4. System asks for confirmation of code, and swap<br>5. Owner clicks confirm<br>6. System waits for confirmation from borrower<br>7. Book is updated to "borrowed" and given to the borrower.<br>  |
| Alternative flow | 1. Owner can clicks cancel during scan <br> 2. System presents previous swap screen.|
| Exception flow | 1. System can't read barcode.<br> 2. System presents previous swap screen.<br>  |
|Includes| [Use Case 5.1.1](#5.01.01) |



| TYPE | DESCRIPTION|
| ------------- |---------------------------------------------------------|
| ID |   <a name="6.02.01">**06.02.01**</a>  |
| Name |borrower accept book  |
| Participating actor |Book, borrower  |
| Goal |As a borrower, I want to receive an accepted book by scanning the book ISBN code <br> to confirm I have borrowed it. So that the book is belong to borrower, and appear in borrower’s borrow list. |
| Trigger |Borrower click the menu in the top right, select scan to borrow.  |
| Precondition |Owner has initiated swap, owner has confirmed swap
| Postcondition |book is now in the possession of borrower, book is now labeled as borrowed  |
| Basicflow |2. Borrower scans the book<br>3. System presents swap, and asks for confirmation.<br>4. Borrower confirms the selections<br>5. Book is now borrowed.<br>Alternative Flow:<br>  |
| Alternative flow |1. Borrower can clicks cancel during scan<br> 2. System presents previous screen.<br>  |
| Exception flow |  1. System can't read barcode.<br>2. System notifies user, returns to previous screen. |
|Includes| [Use Case 5.3.1](#5.03.01) |

| TYPE | DESCRIPTION|
| ------------- |---------------------------------------------------------|
| ID |   <a name="6.03.01">**06.03.01**</a>  |
| Name |View Borrowed Books  |
| Participating actor |Book, borrower  |
| Goal |As a borrower, I want to be able to view a list of books I am borrowing, each book with its description and owner username.  |
| Trigger |Borrower is in borrower tab|
| Precondition |Borrower has borrowed some books  |
| Postcondition |the list of borrowing books with information are presented |
| Basicflow |1. Borrower selects the "borrowed books" button<br>2. System presents a view of borrowed books<br>3. The borrower can select any book for more information (see 1.04.01)<br>  |
| Alternative flow |  |
| Exception flow |  |
|Includes| [Use Case 1.5.4](#1.05.04)and [Use Case 5.4.1](#5.04.01) |

| TYPE | DESCRIPTION|
| ------------- |---------------------------------------------------------|
| ID |   <a name="7.01.01">**07.01.01**</a>  |
| Name |Borrower hands over book  |
| participating Actor|Borrower, book |
| Goal |As a borrower, I want to hand over a book I borrowed by scanning the book ISBN code to denote the book as available.So that the owner can receive the book. |
| Trigger |Borrower can click the menu on the activity top right. And click the Scan to return .Borrower scan the ISBN code for return book .|
| Precondition | This book in borrowing list with status “accepted”|
| Postcondition |For borrower, The book status will be “returning” |
| Basicflow |1. user click the menu in the top right in activity “borrowing list”<br>2. click “scan to return”<br>3. scan the ISBN code for the book<br>4. The book in borrowing list status will become “returning”<br>  |
| Alternative flow |1. Borrower can click the menu on the activity top right to scan to borrow.<br>2.Borrower can click the list item in borrowing list to view the detail for the book.<br>  |
| Exception flow |1. Can not hand over book for the status is not “accepted”<br>  |
|Includes| [Use Case 7.2.1](#7.02.01) |

| TYPE | DESCRIPTION|
| ------------- |---------------------------------------------------------|
| ID |   <a name="7.02.01">**07.02.01**</a>  |
| Name |Owner receives the book  |
| participating Actor|Owner, book |
| Goal |As an owner, I want to receive a returned book by scanning the book ISBN code to confirm I have it available .So that other borrower can borrow this book.|
| Trigger |Owner click the menu on the top right, click the choice scan to return<br>owner scan the ISBN code for get back the book  |
| Precondition |This book in borrowing list with status “returning”|
| Postcondition |This book in borrowing list with status “available” |
| Basicflow |1. Owner find that the book with status “returning”<br>2. Owner click the menu on the top right<br>3. Owner click the choice “scan to return”<br>4. Owner scan the book ISBN code<br>5. The status for the book become “available”<br> |
| Alternative flow |Owner can click the menu on the top right to choose scan to borrow.<br>  |
| Exception flow |Owner cannot receive the book for the status is not “returning”<br>  |
|Includes|  |

| TYPE | DESCRIPTION|
| ------------- |---------------------------------------------------------|
| ID |   <a name="8.01.01">**8.01.01**</a>  |
| Name |Offering_attach_photo  |
| participating Actor |Owner  |
| Goal |As an owner, I want to attach a photo to a book so that another person can view a picture of the book  |
| Trigger |User taps on a photo in a book they own  |
| Precondition |Owner has an account, owner owns specific book |
| Postcondition |Owner adds a photo to their book  |
| Basicflow |1. Owner selects their photoframe<br>2. Owner taps “add photo” button<br>3. System presents owner with android gallery<br>4. Owner taps one photo to select<br>5. Owner taps “Save”<br>6. Owner taps “Save” again<br>7. System notifies that photo has been successfully updated<br>  |
| Alternative flow | 2.1 Owner selects “cancel” <br> 2.2 System escapes photo saving activity, photo is unchanged <br> |
| Exception flow | [Use Case 1.6.1](#1.06.01) |
|Includes|  |

| TYPE | DESCRIPTION|
| ------------- |---------------------------------------------------------|
| ID |   <a name="8.02.01">**8.02.01**</a>  |
| Name |Offering_delete_photo  |
| participating Actor |Owner  |
| Goal |As an owner, I want to delete a photo from a book I own because I want to be able to replace it, or remove a bad photo |
| Trigger |User taps on a photo in a book they own  |
| Precondition |Owner has an account, owner owns specific book, book has a photo attached|
| Postcondition |Book’s photo is deleted  |
| Basicflow |1. Owner selects his photoframe<br>2. Owner selects “delete photo”<br>3. Photo is deleted from system<br>  |
| Alternative flow | 2.1 Owner selects “cancel”<br> 2.2 System escapes photo saving activity, photo is unchanged<br> |
| Exception flow | |
|Includes| [Use Case 1.6.1](#1.06.01) |

| TYPE | DESCRIPTION|
| ------------- |---------------------------------------------------------|
| ID |   <a name="8.03.01">**8.03.01**</a>  |
| Name |Phone_View Photo  |
| participating Actor |Owner /Borrower |
| Goal |As an owner or as a borrower, I want to be able to view the full image of a book in order to have a high resolution view for small details|
| Trigger |  User taps the photo from a book.|
| Precondition |User taps the photo from a book.|
| Postcondition |  |
| Basicflow |1.  User taps on the photoframe<br>2.  User taps on the photo in the photo activity<br>3.  System presents full size image view<br>  |
| Alternative flow | 2.1 User selects “cancel”<br> 2.2 System escapes photo activity<br>|
| Exception flow ||
|Includes| [Use Case 1.6.1](#1.06.01) |

| TYPE | DESCRIPTION|
| ------------- |---------------------------------------------------------|
| ID |   <a name="9.01.01">**9.01.01**</a>  |
| Name |Specify_Location  |
| participating Actor |Owner  |
| Goal |As an owner, I want to attach the GPS location to show where to meet up for a book swap because I want there to be less time wasted looking for the other person |
| Trigger | Owner taps “set location” |
| Precondition |Owner has an account, owner owns specific book, specific book has been requested by a borrower, owner accepts the swap request.|
| Postcondition |Owner adds a gps tag to their booking. |
| Basicflow |1.  Owner accepts the swap request<br>2.  Owner taps on the map<br>3.  System presents owner with google maps using api<br>4.  Owner uses google maps to specifiy a location<br>5.  Owner (optionally) adds taps on comment box<br>6.  Android presents keyboard<br>7. 	Owner types in any comments<br>8. 	Owner presses save<br>  |
| Alternative flow |2.1 Owner selects “cancel”<br>2.2 System escapes gps tag. No gps tag is saved for the swap request<br>  |
| Exception flow | None |
|Includes|  |

| TYPE | DESCRIPTION|
| ------------- |---------------------------------------------------------|
| ID |   <a name="9.02.01">**9.02.01**</a>  |
| Name |View_location  |
| participating Actor |Borrower |
| Goal |As a borrower, I want to view the gps location specified by the owner for the swap location in order to quickly find them without confusion.|
| Trigger |Borrower taps on a swap request that has been accepted |
| Precondition |Owner and borrower has an account, owner has accept swap request, owner has created a gps tag.  |
| Postcondition |Borrower views a detailed map |
| Basicflow |1.  Borrower taps on an accepted swap request<br>2. 	Borrower taps on location details<br>3. 	System presents borrower with a map and comments<br>4. 	Borrower taps on map<br>5.  System presents google maps with tagged location<br>6. 	Borrower taps back<br>7. 	System presents main location details screen<br>8. 	Borrower taps back<br>9. 	System shows swap details screen<br>  |
| Alternative flow |  |
| Exception flow | None |
|Includes| [Use Case 1.6.1](#1.06.01) |


|TYPE | DESCRIPTION|
| ------------- |---------------------------------------------------------|
| ID |   <a name="10.01.01">**10.01.01**</a>  |
| Name |User Review |
| participating actor | User |
| Goal |A user wants to view the rating of a specific user. Enables a user to review the other user so the review can be viewed by others. |
| Trigger |User selects “Review” option(button). |
| Precondition |Owner and borrower confirms a book is returned|
| Postcondition |The user review is displayed. |
| Basicflow | 1. User selects “View review” button.<br>2. User review is displayed. |
| Alternative flow |None|
| Exception flow |None|
|Includes|  |

| TYPE | DESCRIPTION|
| ------------- |---------------------------------------------------------|
| ID |   <a name="10.02.01">**10.02.01**</a>  |
| Name |Owner Reviews Borrower|
| participating actor | Owner |
| Goal |Owner reviews and comments a borrower who borrows a book. So the borrower can be reviewed for others to consider. |
| Trigger |Owner confirms returning a book from a borrower. |
| Precondition |Borrower returns a book. |
| Postcondition |A review is saved. |
| Basicflow |	1. Owner confirms receiving a book.<br>2. Owner rates the borrower by selecting the score.<br>3. Owner comments on  the borrower.<br>4.User select “save” button to save the review. |
| Alternative flow |Owner select “Cancel” to cancel the rating.|
| Exception flow |Owner did not select a rating<br> Owner did not leave a comment|
|Includes| |

| TYPE | DESCRIPTION|
| ------------- |---------------------------------------------------------|
| ID |   <a name="10.03.01">**10.03.01**</a>  |
| Name |Borrower Reviews Owner |
| participating actor | Borrower |
| Goal |Borrower reviews and comments a owner that lends a book. So the owner can be reviewed for other to consider.  |
| Trigger |Owner confirms returning a book from a borrower. |
| Precondition |Borrower returns a book. |
| Postcondition |A review is saved.  |
| Basicflow |	1. Owner confirms receiving a book.<br>2. Borrower rates the owner by selecting the score.<br>3.Borrower comments on  the owner<br>4.User select “save” button to save the review. |
| Alternative flow |Borrower select “Cancel” to cancel the rating.|
| Exception flow |Borrower did not select a rating<br> Borrower did not leave a comment|
|Includes| |