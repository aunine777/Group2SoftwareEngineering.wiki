# As a consumer, I should be able to browse and search for books
**Details**: The consumer should be able to view all available books and use a search function to find specific titles or authors.
## Acceptance Criteria
1. View All Books
   * Given that I am on the bookstore's homepage,
   * When I navigate to the "Browse" or "Books" section,
   * Then I should see a list or grid of available books with their titles, authors, and prices.

2. Search for Books:
   * Given that I am on the bookstore's homepage or browsing books,
   * When I enter a title, author, or keyword in the search bar and submit the search,
   * Then I should see a list of books that match the search criteria

3. View Inventory
   *Given that I am on the bookstore's inventory page,
   *When I add a book to cart, it should add it to the cart
   *When I click the "view" button on the books, I should be able to see the books description.

# As a consumer, I should be able to add books to my cart
**Details**: The consumer should be add books to their shopping cart for later purchase
## Acceptance Criteria
1. Add to Cart:
   * Given that I am viewing a book's details,
   * When I click on the "Add to Cart" button,
   * Then the book should be added to my shopping cart, and I should see an updated item count in the cart icon

# As a consumer, I should be able to remove books from my cart
**Details**: The consumer should be able to remove books from their shopping cart if they change their mind
## Acceptance Criteria
1. Remove from Cart:
   * Given that I am viewing my shopping cart,
   * When I click "Remove" or "Delete" button next to a book,
   * Then the book should be removed from my cart, and the total price should be updated

# As a consumer, I should be able to checkout and complete my purchase
**Details**: The consumer should be able to proceed to checkout, enter their payment and shipping information, and complete the purchase.
## Acceptance Criteria:
1. Checkout Process:
   * Given that I have books in my shopping cart,
   * When I click on the "Checkout" button,
   * Then I should be guided through a checkout process where I can enter shipping and payment information


#As a seller, I should be able to mange my book listings
**Details**: The seller should be able to add, edit, and remove books from their listings
## Acceptance Criteria:
1. Add New Book:
   * Given that I am logged in as a seller,
   * When I navigate to the "Manage Listings" section and click on "Add New Book",
   * Then I should be able to enter details for the new book(title, author, price, etc.)  and submit it for listing

2. Edit Book Listing:
   * Given that I am viewing my book listings,
   * When I click the "Edit" button for a specific book,
   * Then I should be able to modify the book's details and save the changes.

3. Remove Book Listing:
   * Given that I am viewing my book listings,
   * When I click on the "Delete" or "Remove" button for a specific book,
   * Then the book should be removed from my listings, and I should receive a confirmation message.

# As an admin, I should be able to manage user accounts and book listings:
**Details**: The admin should have the ability to view, edit, and delete user accounts and book listings.
## Acceptance Criteria:
1. View User Accounts:
   * Given that I am logged in as an admin,
   * When I navigate to the "User Management" section,
   * Then I should list a  list of all user accounts with options to view, edit, or delete each account.

2. Manage Book Listings:
  * Given that I am logged in as an admin,
  * When I navigate to the "Book Management" section,
  * Then I should see a list of all user book listings with options to edit or delete each listing

# As a user(consumer/seller), I should be to create an account and log in
**Details**: Both consumers and sellers should be able to register for an account with the bookstore and log in to access personalized features.
## Acceptance Criteria:
1. Registration Form:
   * Given that I am on the registration page,
   * When I provide valid information in all required fields(such as username, email, and password),
   * Then I should be able to submit the registration form successfully,
   * And I should receive a confirmation message indicating my account has been created.
   * Upon registering I should be redirected to the login page.

2. Login Process:
   * Given that I have an account,
   * When I enter my username and password on the login page,
   * Then I should be logged into my account successfully,
   * And redirected to the homepage or dashboard.

# As a user(consumer/seller/admin), I should be able to logout
**Details**: Users should be able to logout once logged in.
1. Acceptance Criteria:
   * Given that I am logged into my account,
   * I should be able to click to the "logout" button
   * Then I should be redirected to the homepage.

# As a user(consumer/seller), I should be able to manage my account settings.
**Details**: Users should be able to update their profile information, change their password, and manage other account settings.
## Acceptance Criteria:
1. Access Account Settings:
   * Given that I am logged into my account,
   * When I navigate to my account settings or profile page,
   * Then I should be see options to update my profile information and change my password

2. Update Profile Information:
   * Given that I am in the account settings section,
   * When I update fields such as my name, email, or address and save the changes,
   * Then my profile information should be updated successfully

3. Change Password:
   * Given that I am in the account settings sections,
   * When I enter my current password, a new password, and confirm the new password,
   * Then my password should be changed successfully
   * And I should receive a confirmation message

# As a user(consumer), I should be able to view my order history
**Details**: Consumers should be able to view a list of their past orders.
## Acceptance Criteria:
1. View Order History:
   * Given that I am logged into my account,
   * When I navigate to "Order History" or "My Orders" section,
   * Then I should see a list of my past orders with details such as order date, items ordered, total amount, and order status.

# As a seller, I should be able to view and manage orders related to my books.
**Details**:
## Acceptance Criteria:
1. View Orders:
   * Given that I am logged in as a seller,
   * When I navigate to the "Orders" section,
   * Then I should see a list of orders that include my listed books, with details such as order date, and buyer's information.


# As a consumer, I should be able to rate and review books I have purchased.
**Details**: Consumers should be able to leave ratings and reviews for books they have bought, providing feedback for other potential buyers.
## Acceptance Criteria:
1. Access Review Section:
   * Given that I have purchased a book,
   * When I navigate to the book's detail page or my order history,
   * Then I should see option to write a review and rate the book.

2. Submit Review:
   * Given that I am writing a review,
   * When I enter my rating and review text and submit it,
   * Then my review should be saved and displayed on the book's detail page for other users to see

# As a seller, I should be able to add/remove books
**Details**: Sellers should be able to add/remove books to website
## Acceptance Criteria:
1. * Given that I am logged in as a seller,
   * When I navigate to seller dashboard,
   * I should be able to add and remove books 

# As a seller, I should be notified when my book is bought
**Details**: Sellers should be able to see notifications when their book is bought
## Acceptance Criteria:
1. View Notifications
   * Given that I am logged in as a seller,
   * When I navigate to seller dashboard,
   * Then I should see what book was bought
2. Clear notifications:
   * Given that I'm on the seller dashboard, I should be able to click on the "clear button"

# As a seller, I should be able to respond to reviews on my book listings.
**Details**: Sellers should have the ability to respond to  reviews left by consumers on their book listings to engage with their audience and address any concerns
## Acceptance Criteria:
1. View Reviews:
   * Given that I am logged in as a seller,
   * When I navigate to my book listings,
   * Then I should see reviews left by consumers along with their ratings.
2. Respond to Reviews:
   * Given that I am viewing a review on one of my book listings,
   * When I click on the "Respond" button and submit my response,
   * Then my response should be displayed alongside the consumer's review


# As a consumer, I should be able to filter and sort books based on various criteria
**Details**: Consumers should be able to filter books based on categories, price, author, and other criteria as well as sort them according to relevance, popularity, price, etc.
## Acceptance Criteria:
1. Filter Books:
   * Given that I am browsing or searching for books,
   * When I apply filter such as category, price range, or author,
   * then I should see a list of books that match the selected criteria.

2. Sort Books:
   * Given that I have a list of books,
   * When I select a sorting option
   * Then the list of books should be reordered according to the selected sorting criteria
