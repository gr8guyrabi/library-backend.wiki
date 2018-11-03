# Library App

## Models

### Book
| Field   | Example                           |
| --------|---------------------------------- |
| Name    | Love Does                         |
| Author  | Bob Goff                          |
| Image   |                                   |
| Tags    | Sci-fi, Adventure, Kids           |
| Status  | Checked Out, Available, Missing   |

### User
| Field     | Example                           |
| ----------|---------------------------------- |
| Name      | Lauren                            |
| Surname   | Herrington                        |
| Photo     |                                   |
| DOB       | 23/01/1987 (dd/mm/yyyy)           |
| Status    | Active, Inactive                  |
| Interests | Sci-fi, Adventure (tags + more)   |

### Relationships
* *User* has a *Role*
* *Role* has many *Permissions*
* *User* has 1 *Book*

## Roles and Permissions

### Student
* can register
* can edit own user
* can see available book in library
* can search list of books
* can mark book as "to read"
* can mark a book as "read"

### Teacher
* can create a new book
* can delete a book
* can edit a book
* can create a new student
* can delete a student
* can edit a student
* can checkout a book
* can checkin a book
* can mark a book as overdue
* can see who has what book
* can see a book's checkin/checkout history

### Admin
* can create teachers

### Optional Permissions
* Student can who has what book
* Student can rate/review a book
* Teacher can moderate reviews
* Teacher cannot checkout their own books
* Teacher can verify registration
* Student location