User Story for Login
Title: User Login

As a: registered user

I want: to be able to log into my account using my email and password

So that: I can access my personal profile, view my cart, and interact with the businesses listed on the platform.

Acceptance Criteria:

When I visit the homepage, I can find a login button that opens the login modal.
I can enter my email and password into the fields in the login modal.
If my credentials are correct, I am redirected to my dashboard.
If my credentials are incorrect, I see an error message indicating either the email does not exist or the password is incorrect.
After a successful login, my session is maintained, and I do not need to log in again on the same device unless I log out.
There should be an option to log in as a demo user to explore the site's features without creating an account.
User Story for Sign Up
Title: User Registration

As a: visitor

I want: to be able to sign up for an account by providing my email, username, password, and optionally, my name, address, phone number, and a profile image

So that: I can create a personal profile, add items to my cart, and place orders from businesses.

Acceptance Criteria:

When I visit the homepage, I can find a sign-up button that takes me to the sign-up page or opens a sign-up modal.
I can enter my email, username, password, and optionally, additional information such as my name, address, phone number, and upload a profile image.
The system should validate my input and provide feedback (e.g., password strength, email format, required fields).
If my chosen username or email is already in use, I receive an error message indicating such.
Once I have successfully signed up, I am either automatically logged in or directed to the login page to access my new account.
After signing up, I receive a confirmation email with a verification link to ensure my email is valid.
These user stories focus on the core functionality required for users to successfully log in and sign up, based on the database schema provided. They can be expanded with more details or broken down into smaller stories if needed for development purposes.

Business Management
Create Business

As a business owner,
I want to be able to create a listing for my business,
So that customers can find my establishment and learn about the services we offer.
Acceptance Criteria:

Business owners can access a "Create Business" form after logging in.
The form requires details such as business name, description, address, contact information, and an optional logo.
Upon submission, the business is listed on the platform and visible to users.
Owners receive confirmation that the listing is live.
Update Business

As a business owner,
I want to be able to update my business information,
So that I can keep customers informed about changes or new offerings.
Acceptance Criteria:

Business owners can find and select their business listing to edit.
Owners can update information such as the business description, contact details, and logo.
Changes are reflected immediately upon submission.
Delete Business

As a business owner,
I want to have the option to delete my business listing,
So that it no longer appears on the platform if the business is closed or for any other reason.
Acceptance Criteria:

Business owners can select their business listing and initiate a delete operation.
They are prompted to confirm the deletion to prevent accidental removal.
Upon confirmation, the business is removed from the platform.
Dish Management
Create Dish

As a business owner,
I want to be able to add new dishes to my business's menu,
So that customers can see our offerings and prices.
Acceptance Criteria:

Owners can access a "Create Dish" feature from their business dashboard.
They can input dish name, description, price, and an optional image.
New dishes appear on the business's menu page upon submission.
Update Dish

As a business owner,
I want to be able to update details of the dishes on the menu,
So that I can modify items based on availability or new recipes.
Acceptance Criteria:

Owners can select a dish from their menu to edit.
They can change the dish's name, description, price, and image.
Updates are saved and displayed to customers immediately.
Delete Dish

As a business owner,
I want to remove dishes from my menu,
So that I can keep the menu current and remove items that are no longer available.
Acceptance Criteria:

Owners can select a dish and choose to delete it from the menu.
They must confirm the deletion action.
Once confirmed, the dish is no longer displayed or available for order.
Review Management
Create Review

As a customer,
I want to be able to leave reviews for dishes I’ve tried,
So that I can share my experience with other customers.
Acceptance Criteria:

Customers can find the dish they want to review and access a "Leave Review" option.
They can rate the dish and write a text comment.
Submitted reviews are displayed under the dish for other users to see.
Update Review

As a customer,
I want to be able to edit my review,
So that I can correct mistakes or update my opinion if it changes.
Acceptance Criteria:

Customers can access their previously submitted reviews and edit them.
Customers can change their rating and comment text.
Updated reviews are immediately reflected on the dish's page.
Delete Review

As a customer,
I want to be able to delete my review,
So that I can remove my feedback if I choose to.
Acceptance Criteria:

Customers can delete their reviews through an option on the review itself.
They must confirm the deletion to prevent accidental removal.
Once deleted, the review is no longer visible to other users.
Cart Management
Add to Cart

As a customer,
I want to be able to add dishes to my cart,
So that I can prepare for checkout and purchase.
Acceptance Criteria:

Customers can browse dishes and add them to their cart with a specified quantity.
The cart updates in real-time to reflect added items.
Update Cart

As a customer,
I want to change the quantity or remove items from my cart,
So that I can adjust my order before checkout.
Acceptance Criteria:

Customers can modify the quantities of items in their cart or remove items entirely.
Changes to the cart are saved immediately.
Checkout

As a customer,
I want to be able to proceed to checkout from my cart,
So that I can complete my purchase and arrange for delivery or pick-up.
Acceptance Criteria:

Customers can review their cart items and proceed to checkout.
At checkout, they provide delivery information and payment details.
Customers receive confirmation of their order with an estimated delivery or pick-up time.
These user stories provide a clear understanding of the functionalities expected for each aspect of the platform, aligning with the user's needs and the business's requirements. They serve as a guideline for the development team to ensure the features are user-centric and meet the platform's objectives.
