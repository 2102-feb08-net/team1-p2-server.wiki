* # Communal Book Sharing Library aka “Loose Leaf Community”

A website that allows users to loan books to other members of their community, much like the entire community is one interconnected library system. The users will be able to set their own books up for borrow which other users can search for and request to borrow. 

## Database Tables:
* Users
   * id
   * username
   * password
   * email
   * addressId
* OwnedBook
   * id
   * userId
   * condition (e.g. Like New, Good, etc.)
   * bookId
   * available
* Book
   * id
   * title
   * author
   * ISBN CHECK(len(ISBN)=13)
   * datePublished
* BookLoan
   * id
   * lenderId
   * borrowerId
   * pickupDate
   * returnDate
   * exchangeLocation
* LoanedBooks (allow for multiple books to be loaned at once)
   * id
   * bookLoanId
   * ownedBookId
* LoanRequest
   * bookLoanId
   * message
   * acceptanceStatus (Accepted, Denied, Waiting for Response)
* Address
   * id
   * address1
   * address2
   * city
   * state
   * country
   * zipCode
* Wishlist
   * id
   * userId
   * bookId

## User Stories:
A link to the user stories on our project board can be located [here](https://github.com/2102-feb08-net/team1-p2-server/projects/1).

## MVP:
* Create an account
* User Login/Logout
* Add books
* Create Loan Request
* Accept/Deny Request 
* Search for books
* Add Books to Wishlist to borrow
* View borrowing history
* Recommend books to users based on their history.
* Retrieve photos of respective books from public internet APIs.

## Stretch goals:
* Recommendation system based on previously borrowed books.
* Optional Secure dropoff using rental lockers with a specified locker and lock code.
* Adding photos of the books to the listing (due to difficulty of validation).
* Notify user when a book on their wishlist is available to be borrowed.
* UserReview
   * id
   * reviewerId
   * revieweeId
   * reviewScore (0 - 1 and converted to out of 5 stars)
   * reviewText
* User Avatars