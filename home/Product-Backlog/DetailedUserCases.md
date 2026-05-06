---
title: DetailedUseCases
---
# The Details of each UseCase

# **UC01**

<table>
<tr>
<th>User Case</th>
<th>Description</th>
</tr>
<tr>
<td>Name</td>
<td>Login</td>
</tr>
<tr>
<td>ID</td>
<td>UC01</td>
</tr>
<tr>
<td>Author</td>
<td>Jeremy</td>
</tr>
<tr>
<td>Date</td>
<td>15/04/2026</td>
</tr>
<tr>
<td>Description</td>
<td>As a Guest I want to be able to login into the platform to acces into the dashboard.</td>
</tr>
<tr>
<td>Actors</td>
<td>Guest</td>
</tr>
<tr>
<td>Preconditions</td>
<td>Guest must not be logged in.</td>
</tr>
<tr>
<td>Normal Flux:</td>
<td>

1.The guest clicks the 'login' button

2.The login form is displayed.

3.The guest put his email and password and clicks the submit button

4.The submit buttons is enabled once the fields are completed

6.The server validates the credentials

7.The user is redirected to the dashboard
</td>
</tr>
<tr>
<td>Altermative Flux:</td>
<td>

A1 – Invalid credentials

1.The guest enters incorrect email or password.

2.The server returns an authentication error.

3.The system displays an error message: "Invalid email or password".

4.The guest remains on the login page.

A2 – Server error

1.The guest submits the login form.

2.The server fails to respond or returns an error.

3.The system displays a generic error message.

4.The guest remains on the login page.
</td>
</tr>
<tr>
<td>Postcondition</td>
<td>The guest will have the token and username in his localStorage.</td>
</tr>
</table>

# **UC02**

<table>
<tr>
<th>User Case</th>
<th>Description</th>
</tr>
<tr>
<td>Name</td>
<td>Register</td>
</tr>
<tr>
<td>ID</td>
<td>UC02</td>
</tr>
<tr>
<td>Author</td>
<td>Eduardo</td>
</tr>
<tr>
<td>Date</td>
<td>15/04/2026</td>
</tr>
<tr>
<td>Description</td>
<td>As a visitor, I want to create an account so I can log in and use the web dashboard’s functionalities.</td>
</tr>
<tr>
<td>Actors</td>
<td>Visitor</td>
</tr>
<tr>
<td>Preconditions</td>
<td>Visitor visit the front page.</td>
</tr>
<tr>
<td>Normal flux:</td>
<td>

1. The visitor clicks the sign-in button.
2. The visitor clicks the register button inside the sign-in view.
3. The visitor enters their credentials and clicks register.
4. The system validates the email and password format and prompts for validation.
5. The account is successfully created.
</td>
</tr>
<tr>
<td>Alternative flux</td>
<td>

**A1. Invalid credentials.**

1. The email is already taken, an error is displayed.
2. The password does not follow the validation rules, button is disabled.
</td>
</tr>
<tr>
<td>PostConditios</td>
<td>The user has a verified account and can log in.</td>
</tr>
</table>

# **UC03**

<table>
<tr>
<th>User Case</th>
<th>Description</th>
</tr>
<tr>
<td>Name</td>
<td>Recover Password</td>
</tr>
<tr>
<td>ID</td>
<td>UC03</td>
</tr>
<tr>
<td>Author</td>
<td>Marc</td>
</tr>
<tr>
<td>Date</td>
<td>15/04/2026</td>
</tr>
<tr>
<td>Description</td>
<td>As an user, I want to recover my password when I forget it, so that I can regain access to my account.</td>
</tr>
<tr>
<td>Actors</td>
<td>User</td>
</tr>
<tr>
<td>Preconditions</td>
<td>User is not logged in. The user has a registered email.</td>
</tr>
<tr>
<td>Normal Flux</td>
<td>

 1. The user clicks on the **"Forgot Password"** link on the login screen.
 2. The system displays a form asking for the registered email address
 3. The user enters their email address and submits the form.
 4. The system validates that the email exists in the database.
 5. The system generates a unique, time‑limited password reset token.
 6. The system sends an email to the user’s address containing a password reset link (with the token).
 7. The system displays a confirmation message: "If the email exists in our records, you will receive a password reset link."
 8. The user opens the email and clicks the reset link.
 9. The system verifies the token (validity, not expired, not used).
10. The system displays a form to enter a new password (and confirm it).
11. The user enters a new password and submits.
12. The system validates the new password (strength, confirmation match).
13. The system updates the user’s password in the database.
14. The system invalidates the token (so it cannot be reused).
15. The system redirects the user to the login screen.
</td>
</tr>
<tr>
<td>Alternative Flux</td>
<td>

**The user enters an email not registered in the system.**

**The reset token has expired.**

**The user requests multiple reset links in a short time.**

**The user cancels the process at any step.**
</td>
</tr>
<tr>
<td>PostConditions</td>
<td>

* If successful: The user's password is updated. The user can log in with the new password. Old password is no longer valid.
* If unsuccessful (e.g., email not found, token expired): No changes are made to the account.
</td>
</tr>
</table>

# **UC04**

<table>
<tr>
<th>User Case</th>
<th>Description</th>
</tr>
<tr>
<td>Name</td>
<td>Logout</td>
</tr>
<tr>
<td>ID</td>
<td>UC04</td>
</tr>
<tr>
<td>Author</td>
<td>Marc</td>
</tr>
<tr>
<td>Date</td>
<td>15/04/2026</td>
</tr>
<tr>
<td>Description</td>
<td>As a user, I want to be able to close access to my account to protect my data.</td>
</tr>
<tr>
<td>Actors</td>
<td>User</td>
</tr>
<tr>
<td>Preconditions</td>
<td>User must be logged in.</td>
</tr>
<tr>
<td>Normal Flux</td>
<td>

1. The user, while inside the application with an active session, locates and clicks the **"Logout"** button.
2. The system sends a request to the server to invalidate the current session (delete token, destroy session on the backend).
3. The server confirms the invalidation.
4. The system clears all authentication data on the client side (cookies, localStorage, sessionStorage, etc.).
5. The system redirects the user to the home page or login screen.
</td>
</tr>
<tr>
<td>Alternative Flux</td>
<td>

**The user manually deletes browsing data**
</td>
</tr>
<tr>
<td>PostConditions</td>
<td>The user's session is invalidated. The system redirects to the home or login page. Access to protected resources is no longer allowed.</td>
</tr>
</table>

# **UC05**

<table>
<tr>
<th>User Case</th>
<th>Description</th>
</tr>
<tr>
<td>Name</td>
<td>New Transaction</td>
</tr>
<tr>
<td>ID</td>
<td>UC05</td>
</tr>
<tr>
<td>Author</td>
<td>Eduardo</td>
</tr>
<tr>
<td>Date</td>
<td>15/04/2026</td>
</tr>
<tr>
<td>Description</td>
<td>As a user, I want to create transactions so I can keep track of my finances.</td>
</tr>
<tr>
<td>Actors</td>
<td>User</td>
</tr>
<tr>
<td>Preconditions</td>
<td>User is loged in and at the transactions view</td>
</tr>
<tr>
<td>Normal flux:</td>
<td>

1. The user navigates to the transactions section.
2. The user clicks the "New Transaction" button.
3. The system displays a transaction form.
4. The user enters the transaction details.
5. The user submits the form.
6. The system validates the input data.
7. The system saves the transaction at the database.
8. The system confirms that the transaction has been successfully created.
9. The user can view the newly created transaction in the transactions list.
</td>
</tr>
<tr>
<td>Alternative flux</td>
<td>

**A1. Invalid Input Data**

1. In step 6, the system detects invalid or missing data.
2. The system displays error messages indicating the issues.
3. The user corrects the data.

**A2. User Cancels Transaction Creation**

1. Before submitting the form, the user clicks the "Cancel" button.
2. The system discards the entered data.
3. The form is closed and the user is back to the transactions list.
</td>
</tr>
<tr>
<td>PostConditios</td>
<td>The user can now view both new and previously created transactions.</td>
</tr>
</table>

# **UC06**

<table>
<tr>
<th>User Case</th>
<th>Description</th>
</tr>
<tr>
<td>Name</td>
<td>Update Transaction</td>
</tr>
<tr>
<td>ID</td>
<td>UC06</td>
</tr>
<tr>
<td>Author</td>
<td>Eduardo</td>
</tr>
<tr>
<td>Date</td>
<td>15/04/2026</td>
</tr>
<tr>
<td>Description</td>
<td>As a user, I want to update transactions so I can keep track of my finances.</td>
</tr>
<tr>
<td>Actors</td>
<td>User</td>
</tr>
<tr>
<td>Preconditions</td>
<td>User has an active account and can access to the dashboard</td>
</tr>
<tr>
<td>Normal flux:</td>
<td>

1. The user navigates to the transactions section.
2. The user clicks the "Edit Transaction" icon.
3. The system displays a transaction form with the current transaction data.
4. The user edit the transaction details.
5. The user submits the form with the new data.
6. The system validates the input data.
7. The system saves the transaction at the database.
8. The system confirms that the transaction has been successfully updated.
9. The user can view the updated transaction in the transactions list.
</td>
</tr>
<tr>
<td>Alternative flux</td>
<td>

**A1. Invalid Input Data**

1. In step 6, the system detects invalid or missing data.
2. The system displays error messages indicating the issues.
3. The user corrects the data.

**A2. User Cancels Transaction Update**

1. Before submitting the form, the user clicks the "Cancel" button.
2. The system discards the entered data.
3. The transaction data selected is back to the original state.
</td>
</tr>
<tr>
<td>PostConditios</td>
<td>The user can now view both updated and previously created transactions.</td>
</tr>
</table>

# **UC07**

<table>
<tr>
<th>User Case</th>
<th>Description</th>
</tr>
<tr>
<td>Name</td>
<td>Delete Transaction</td>
</tr>
<tr>
<td>ID</td>
<td>UC07</td>
</tr>
<tr>
<td>Author</td>
<td>Eduardo</td>
</tr>
<tr>
<td>Date</td>
<td>15/04/2026</td>
</tr>
<tr>
<td>Description</td>
<td>As a user, I want to delete transactions so I can keep track of my finances.</td>
</tr>
<tr>
<td>Actors</td>
<td>User</td>
</tr>
<tr>
<td>Preconditions</td>
<td>User has an active account and can access to the dashboard</td>
</tr>
<tr>
<td>Normal flux:</td>
<td>

1. The user navigates to the transactions section.
2. The user clicks the "Delete Transaction" icon.
3. The system displays a pop up asking if you are sure.
4. The user agrees to delete it.
5. The system delete the transaction at the database.
6. The system confirms that the transaction has been successfully deleted.
</td>
</tr>
<tr>
<td>Alternative flux</td>
<td>

**A1. User Cancels Transaction Delete**

1. Before submitting the form, the user clicks the "Cancel" button.
2. The system does not delete the transaction.
</td>
</tr>
<tr>
<td>PostConditios</td>
<td>The user can now view both updated and previously created transactions.</td>
</tr>
</table>

# **UC08**

<table>
<tr>
<th>User Case</th>
<th>Description</th>
</tr>
<tr>
<td>Name</td>
<td>New Recurring Transaction</td>
</tr>
<tr>
<td>ID</td>
<td>UC08</td>
</tr>
<tr>
<td>Author</td>
<td>Marc</td>
</tr>
<tr>
<td>Date</td>
<td>16/04/26</td>
</tr>
<tr>
<td>Description</td>
<td>As a user, I want to create a recurring transaction (e.g., subscription, rent, salary) so that it is automatically recorded periodically without manual entry.</td>
</tr>
<tr>
<td>Actors</td>
<td>User</td>
</tr>
<tr>
<td>Preconditions</td>
<td>User is logged in.</td>
</tr>
<tr>
<td>Normal Flux:</td>
<td>

1. User clicks **"New Recurring Transaction"**.
2. System shows form.
3. User fills data and clicks **Save**.
4. System validates.
5. System creates recurring schedule and stores first pending occurrence.
6. System confirms: "Recurring transaction created."
</td>
</tr>
<tr>
<td>Alternative Flux:</td>
<td>

* **User cancels** → Form closes, no save.
* **User chooses custom frequency** → System allows custom days/months.
</td>
</tr>
<tr>
<td>Postcondition</td>
<td>

* Recurring transaction is scheduled.
* Next occurrence is added to pending transactions list.
* System will auto-create transactions on scheduled dates.
</td>
</tr>
</table>

# **UC09**

<table>
<tr>
<th>User Case</th>
<th>Description</th>
</tr>
<tr>
<td>Name</td>
<td>Categorize Transaction</td>
</tr>
<tr>
<td>ID</td>
<td>UC09</td>
</tr>
<tr>
<td>Author</td>
<td>Jeremy</td>
</tr>
<tr>
<td>Date</td>
<td>15/04/26</td>
</tr>
<tr>
<td>Description</td>
<td>As a user, I want to categorize my transactions so that I can better organize my finances.</td>
</tr>
<tr>
<td>Actors</td>
<td>User</td>
</tr>
<tr>
<td>Preconditions</td>
<td>The user has to be in the transaction form</td>
</tr>
<tr>
<td>Normal Flux:</td>
<td>

1. The form displays all the categorys in a select
2. The user select 1 category for the transaction
3. The user submits the 'create transaction' Category
4. The system creates the transaction with the selected category
</td>
</tr>
<tr>
<td>Alternative Flux:</td>
<td>

A1 - System error

1.The user submits the 'create transaction' Category

2.An error in the system occurs and is displayed to the user

3.The user remains in the form
</td>
</tr>
<tr>
<td>Postcondition</td>
<td>The transaction is created with the category_id of the category that the user selected</td>
</tr>
</table>

# **UC10**

<table>
<tr>
<th>User Case</th>
<th>Description</th>
</tr>
<tr>
<td>Name</td>
<td>New Category</td>
</tr>
<tr>
<td>ID</td>
<td>UC10</td>
</tr>
<tr>
<td>Author</td>
<td>Jeremy</td>
</tr>
<tr>
<td>Date</td>
<td>15/04/26</td>
</tr>
<tr>
<td>Description</td>
<td>As a user I want to be able to create new Categorys to use them with my Transactions</td>
</tr>
<tr>
<td>Actors</td>
<td>User</td>
</tr>
<tr>
<td>Preconditions</td>
<td>The user has to be logged in</td>
</tr>
<tr>
<td>Normal Flux:</td>
<td>

1.a The user enters to the 'Categories' section and clicks the 'New Category' Button

1.b The user clicks 'add new Category' on the transaction form

2\. The transaction form is displayed.

3\. The user completes the fields and submits the 'create' button

4\. The server creates the category.
</td>
</tr>
<tr>
<td>Alternative Flux:</td>
<td>

A1 - System error

1\. The user submits the button

2.The server cannot create the category

3.The system displays the error

4.The user stays on the form
</td>
</tr>
<tr>
<td>Postcondition</td>
<td>The new category is created in the database with the user_id of the user</td>
</tr>
</table>

# **UC11**

<table>
<tr>
<th>User Case</th>
<th>Description</th>
</tr>
<tr>
<td>Name</td>
<td>Delete Category</td>
</tr>
<tr>
<td>ID</td>
<td>UC11</td>
</tr>
<tr>
<td>Author</td>
<td>Jeremy</td>
</tr>
<tr>
<td>Date</td>
<td>15/04/26</td>
</tr>
<tr>
<td>Description</td>
<td>As a user, I want to delete my categories so that I can remove the categories I don't use</td>
</tr>
<tr>
<td>Actors</td>
<td>User</td>
</tr>
<tr>
<td>Preconditions</td>
<td>The user has to be in the Categories page</td>
</tr>
<tr>
<td>Normal Flux:</td>
<td>

1. The user clicks the remove icon on the Category he wants to delete
2. The server deletes the category
3. The page shows the Categorys list without the deleted one
4. User remains on the page
</td>
</tr>
<tr>
<td>Alternative Flux:</td>
<td>

A1 - System error

2. The server cannot resolve the delete request
3. The system displays the error
4. User remains on the page
</td>
</tr>
<tr>
<td>Postcondition</td>
<td>The category is deleted and the column category_id on the transactions related should be setted on null</td>
</tr>
</table>

# **UC12**

<table>
<tr>
<th>User Case</th>
<th>Description</th>
</tr>
<tr>
<td>Name</td>
<td>Delete Category</td>
</tr>
<tr>
<td>ID</td>
<td>UC11</td>
</tr>
<tr>
<td>Author</td>
<td>Jeremy</td>
</tr>
<tr>
<td>Date</td>
<td>15/04/26</td>
</tr>
<tr>
<td>Description</td>
<td>As a user, I want to update my categories so that I can modify their name.</td>
</tr>
<tr>
<td>Actors</td>
<td>User</td>
</tr>
<tr>
<td>Preconditions</td>
<td>The user has to be in the Categories page</td>
</tr>
<tr>
<td>Normal Flux:</td>
<td>

1. The user clicks the edit icon on the category they want to update
2. The system displays the edit form with the current category data
3. The user modifies the category name
4. The user clicks the save button
5. The server updates the category
6. The page shows the updated categories list
7. The user remains on the page
</td>
</tr>
<tr>
<td>Alternative Flux:</td>
<td>

A1 - Invalid data

1. The user submits invalid or empty data
2. The server returns a validation error
3. The system displays an error message
4. The user remains on the edit form
</td>
</tr>
<tr>
<td>Postcondition</td>
<td>The category is updated with the new data provided by the user</td>
</tr>
</table>

# **UC13**

<table>
<tr>
<th>User Case</th>
<th>Description</th>
</tr>
<tr>
<td>Name</td>
<td>Create New Goal</td>
</tr>
<tr>
<td>ID</td>
<td>UC13</td>
</tr>
<tr>
<td>Author</td>
<td>Eduardo</td>
</tr>
<tr>
<td>Date</td>
<td>15/04/2026</td>
</tr>
<tr>
<td>Description</td>
<td>As a user, I want to create financial goals by defining an amount and a deadline so I can plan my savings.</td>
</tr>
<tr>
<td>Actors</td>
<td>User</td>
</tr>
<tr>
<td>Preconditions</td>
<td>User has an active account and can access to the dashboard</td>
</tr>
<tr>
<td>Normal flux:</td>
<td>

1. The user navigates to the financial goals section.
2. The user clicks the "Create Goal" button.
3. The system displays a goal creation form.
4. The user enters the goal details.
5. The user submits the form.
6. The system validates the input data.
7. The system saves the financial goal.
8. The system confirms that the goal has been successfully created.
9. The user can view the newly created goal in the goals view or the overview view.
</td>
</tr>
<tr>
<td>Alternative flux</td>
<td>

**A1. Invalid Input Data**

1. In step 6, the system detects invalid or missing data.
2. The system displays error messages indicating the issues.
3. The user corrects the data.

**A2. User Cancels Goal Creation**

1. Before submitting the form, the user clicks the "Cancel" button.
2. The system discards the entered data.
</td>
</tr>
<tr>
<td>PostConditios</td>
<td>The user can now view both newly and previously created goals.</td>
</tr>
</table>

# **UC14**

<table>
<tr>
<th>User Case</th>
<th>Description</th>
</tr>
<tr>
<td>Name</td>
<td>Delete Goal</td>
</tr>
<tr>
<td>ID</td>
<td>UC14</td>
</tr>
<tr>
<td>Author</td>
<td>Eduardo</td>
</tr>
<tr>
<td>Date</td>
<td>15/04/2026</td>
</tr>
<tr>
<td>Description</td>
<td>As a user, I want to delete financial goals that I no longer need so I can keep my goals list organized and up to date.</td>
</tr>
<tr>
<td>Actors</td>
<td>User</td>
</tr>
<tr>
<td>Preconditions</td>
<td>User has an active account and can access to the dashboard</td>
</tr>
<tr>
<td>Normal flux:</td>
<td>

1. The user navigates to the financial goals section.
2. The user selects a financial goal from the list.
3. The user clicks the "Delete" icon.
4. The system prompts the user to confirm the deletion.
5. The user confirms the action.
6. The system deletes the selected financial goal.
7. The system confirms that the goal has been successfully deleted.
8. The updated goals list is displayed.
</td>
</tr>
<tr>
<td>Alternative flux</td>
<td>

**A1. User Cancels Deletion**

1. In step 5, the user chooses not to confirm the deletion.
2. The system cancels the operation.
3. The user is returned to the goals list without changes.

**A2. Goal Not Found**

1. In step 7, the system cannot find the selected goal.
2. The system displays an error message.
3. The goals list is refreshed.
</td>
</tr>
<tr>
<td>PostConditios</td>
<td>The user can view previously created goals.</td>
</tr>
</table>

# **UC15**

<table>
<tr>
<th>User Case</th>
<th>Description</th>
</tr>
<tr>
<td>Name</td>
<td>Accept/Decline Manager Access</td>
</tr>
<tr>
<td>ID</td>
<td>UC15</td>
</tr>
<tr>
<td>Author</td>
<td>Marc</td>
</tr>
<tr>
<td>Date</td>
<td>15/04/2026</td>
</tr>
<tr>
<td>Description</td>
<td>As a user, I want to accept or decline a manager’s request to access my account so that I can control who manages my data.</td>
</tr>
<tr>
<td>Actors</td>
<td>User</td>
</tr>
<tr>
<td>Preconditions</td>
<td>As a user, I want to accept or decline a manager’s request to access my account so that I can control who manages my data.</td>
</tr>
<tr>
<td>Normal flux:</td>
<td>

1. User receives notification of pending manager access request.
2. User opens request details (manager name, reason, duration).
3. User clicks **Approve** or **Decline**.
4. System registers the decision, logs it, and notifies the manager.
5. If approved, manager gains access. If declined, request is closed.
</td>
</tr>
<tr>
<td>Alternative flux</td>
<td>

* **Request expired** → System shows “Request no longer valid”.
* **User does nothing** → Request expires automatically after time limit.
</td>
</tr>
<tr>
<td>PostConditios</td>
<td>

* Request is resolved (approved or declined).
* Manager is notified of the final decision.
* Audit log updated.
</td>
</tr>
</table>

# **UC16**

<table>
<tr>
<th>User Case</th>
<th>Description</th>
</tr>
<tr>
<td>Name</td>
<td>Delete Category</td>
</tr>
<tr>
<td>ID</td>
<td>UC16</td>
</tr>
<tr>
<td>Author</td>
<td>Jeremy</td>
</tr>
<tr>
<td>Date</td>
<td>15/04/26</td>
</tr>
<tr>
<td>Description</td>
<td>As a user, I want to generate a PDF of my finances so that I can track and save the history of my finances.</td>
</tr>
<tr>
<td>Actors</td>
<td>User</td>
</tr>
<tr>
<td>Preconditions</td>
<td>The user has to be in the Reports page</td>
</tr>
<tr>
<td>Normal Flux:</td>
<td>

1. The user selects the options (Months,Type of income, by type of category, etc..) for the pdf to generate
2. Submits the button 'generate PDF'
3. The server obtains all the data and generates the pdf ready to download
4. The user browser downloads the file
5. The user remains on the page
</td>
</tr>
<tr>
<td>Alternative Flux:</td>
<td>

A1 – No data available

1. The user selects filters with no matching data
2. The server returns an empty result
3. The system displays a message: "No data available for the selected filters"
4. The PDF is not generated The user remains on the page
</td>
</tr>
<tr>
<td>Postcondition</td>
<td>The PDF file is generated and downloaded if data is available</td>
</tr>
</table>

# **UC17**

<table>
<tr>
<th>User Case</th>
<th>Description</th>
</tr>
<tr>
<td>Name</td>
<td>Generate Tax Estimation</td>
</tr>
<tr>
<td>ID</td>
<td>UC17</td>
</tr>
<tr>
<td>Author</td>
<td>Marc</td>
</tr>
<tr>
<td>Date</td>
<td>16/04/26</td>
</tr>
<tr>
<td>Description</td>
<td>As an user, I want to generate an estimated tax calculation based on my income and expenses so that I can plan my tax payments.</td>
</tr>
<tr>
<td>Actors</td>
<td>User</td>
</tr>
<tr>
<td>Preconditions</td>
<td>User has recorded transactions (income/expenses) for the selected period.</td>
</tr>
<tr>
<td>Normal Flux:</td>
<td>

1. User clicks **"Tax Estimation"**.
2. System prompts for tax year or period (quarter, semester, year).
3. User selects period and clicks **Generate**.
4. System aggregates income and expenses, applies tax rules (e.g., percentage, deductions).
5. System displays estimation (estimated tax due, deductions applied).
6. User can export or save the estimation.
</td>
</tr>
<tr>
<td>Alternative Flux:</td>
<td>

* **No transactions in period** → Show message "No data available for estimation".
</td>
</tr>
<tr>
<td>Postcondition</td>
<td>

* Tax estimation is displayed and can be exported.
* No actual tax filing occurs.
</td>
</tr>
</table>

# **UC18**

<table>
<tr>
<th>User Case</th>
<th>Description</th>
</tr>
<tr>
<td>Name</td>
<td>Generate Quarter Report</td>
</tr>
<tr>
<td>ID</td>
<td>UC18</td>
</tr>
<tr>
<td>Author</td>
<td>Marc</td>
</tr>
<tr>
<td>Date</td>
<td>16/04/26</td>
</tr>
<tr>
<td>Description</td>
<td>As a user, I want to generate a financial report for a specific quarter (summary of income, expenses, balance) to review my performance.</td>
</tr>
<tr>
<td>Actors</td>
<td>User(autonomous)</td>
</tr>
<tr>
<td>Preconditions</td>
<td>User(autonomous) has transactions recorded within the selected quarter.</td>
</tr>
<tr>
<td>Normal Flux:</td>
<td>

1. User(autonomous) navigates to **"Reports"** and selects **"Quarter Report"**.
2. System asks for year and quarter (Q1, Q2, Q3, Q4).
3. User selects and clicks **Generate**.
4. System calculates totals (income, expenses, net balance) for that quarter.
5. System displays report (chart/table) with breakdown by category.
6. User can export or print the report.
</td>
</tr>
<tr>
<td>Alternative Flux:</td>
<td>

* **No transactions in quarter** → Show message "No data for this quarter".
</td>
</tr>
<tr>
<td>Postcondition</td>
<td>

* Quarter report is generated and available for export.
* Report can be saved as PDF/CSV/Excel.
</td>
</tr>
</table>

# **UC19**

<table>
<tr>
<th>User Case</th>
<th>Description</th>
</tr>
<tr>
<td>Name</td>
<td>Request Client</td>
</tr>
<tr>
<td>ID</td>
<td>UC19</td>
</tr>
<tr>
<td>Author</td>
<td>Marc</td>
</tr>
<tr>
<td>Date</td>
<td>15/04/2026</td>
</tr>
<tr>
<td>Description</td>
<td>As a manager, I want to request access to a user's account so that I can manage it on their behalf.</td>
</tr>
<tr>
<td>Actors</td>
<td>Manager</td>
</tr>
<tr>
<td>Preconditions</td>
<td>Manager is logged in. Target user account exists.</td>
</tr>
<tr>
<td>Normal flux:</td>
<td>

1. Manager searches for the target user (by email).
2. Manager clicks **"Request access"** button.
3. System sends a notification to the user requesting permission.
4. User approves the request.
5. System grants temporary/limited access to the manager.
6. System logs the access for audit purposes.
</td>
</tr>
<tr>
<td>Alternative flux</td>
<td>

* **User rejects request** -\> Manager notified, no access granted.
* **User does not respond** -\> Request expires after X hours/days.
* **Manager cancels request** -\> Request removed, user not notified.
</td>
</tr>
<tr>
<td>PostConditios</td>
<td>

* Manager gains access to manage the user's account (with restrictions).
* User can revoke access at any time.
</td>
</tr>
</table>

# **UC20**

<table>
<tr>
<th>User Case</th>
<th>Description</th>
</tr>
<tr>
<td>Name</td>
<td>Update Profile Data</td>
</tr>
<tr>
<td>ID</td>
<td>UC20</td>
</tr>
<tr>
<td>Author</td>
<td>Marc</td>
</tr>
<tr>
<td>Date</td>
<td>15/04/2026</td>
</tr>
<tr>
<td>Description</td>
<td>As a user, I want to update my personal profile information (e.g., name, email, phone) to keep my data accurate and up to date.</td>
</tr>
<tr>
<td>Actors</td>
<td>User</td>
</tr>
<tr>
<td>Preconditions</td>
<td>User must be logged in</td>
</tr>
<tr>
<td>Normal Flux</td>
<td>

1. The user navigates to the profile section of the application.
2. The system displays the current profile data in editable fields.
3. The user modifies one or more fields (e.g., name, email, phone number).
4. The user clicks the **"Save"** or **"Update Profile"** button.
5. The system validates the new data (format, uniqueness, required fields, etc.).
6. The system sends an update request to the server with the new profile data.
7. The server validates the data again, updates the user's profile in the database, and returns a success response.
8. The system refreshes the displayed profile data with the new values.
</td>
</tr>
<tr>
<td>Alternative Flux</td>
<td>

**The user cancels the update** (clicks "Cancel" or closes the form).

**The user clears all browsing data before saving** (cookies, cache, etc.).
</td>
</tr>
<tr>
<td>PostConditions</td>
<td>

* The user's profile data is updated in the database.
* The new data is reflected in the user's profile view and any subsequent sessions.
</td>
</tr>
<tr>
<td>Exceptions</td>
<td>

**Invalid input data**

**Email already in use**

**Network or server error**
</td>
</tr>
</table>

# **UC21**

<table>
<tr>
<th>User Case</th>
<th>Description</th>
</tr>
<tr>
<td>Name</td>
<td>Customize Grid Profile</td>
</tr>
<tr>
<td>ID</td>
<td>UC21</td>
</tr>
<tr>
<td>Author</td>
<td>Marc</td>
</tr>
<tr>
<td>Date</td>
<td>15/04/2026</td>
</tr>
<tr>
<td>Description</td>
<td>As a user, I want to customize the grid layout of my profile (e.g., order, visibility, or arrangement of sections/widgets) so that I can view the most relevant information first.</td>
</tr>
<tr>
<td>Actors</td>
<td>User</td>
</tr>
<tr>
<td>Preconditions</td>
<td>User is logged in. Profile grid is displayed in customizable mode.</td>
</tr>
<tr>
<td>Normal flux:</td>
<td>

1. User clicks **"Customize grid"** on profile.
2. System enters edit mode, showing drag-and-drop handles or visibility toggles.
3. User rearranges grid items (drag/drop) or hides/shows sections.
4. User clicks **Save**.
5. System stores the new grid configuration (per user).
6. System reloads profile with customized layout.
</td>
</tr>
<tr>
<td>Alternative flux</td>
<td>

* **User clicks Cancel** → Discards changes, exits edit mode.
* **User resets to default** → Restores original grid layout.
* **User removes all items** → Shows empty grid with message “Add sections”.
</td>
</tr>
<tr>
<td>PostConditios</td>
<td>

* Grid layout is saved for the user.
* Future visits show the customized layout.
* Other users see their own customizations (not affected).
</td>
</tr>
</table>

# **UC22**

<table>
<tr>
<th>User Case</th>
<th>Description</th>
</tr>
<tr>
<td>Name</td>
<td>Customize Grid Profile</td>
</tr>
<tr>
<td>ID</td>
<td>UC22</td>
</tr>
<tr>
<td>Author</td>
<td>Marc</td>
</tr>
<tr>
<td>Date</td>
<td>06/05/2026</td>
</tr>
<tr>
<td>Description</td>
<td>As a User I want to customize my dashboard grid profile to organize the widgets and information according to my preferences.</td>
</tr>
<tr>
<td>Actors</td>
<td>User</td>
</tr>
<tr>
<td>Preconditions</td>
<td>The user must be logged in and located on the dashboard page.</td>
</tr>
<tr>
<td>Normal Flux:</td>
<td>

1. The user accesses the dashboard page.
2. The user clicks the 'Customize Grid' button.
3. The customization panel is displayed.
4. The user drags, resizes or reorganizes the widgets inside the grid.
5. The system previews the changes in real time.
6. The user clicks the 'Save Changes' button.
7. The system validates and stores the new grid configuration.
8. The customized layout is applied to the dashboard.
</td>
</tr>
<tr>
<td>Alternative Flux:</td>
<td>

1. The user places a widget in an invalid area.
2. The system blocks the action.
3. The system displays an error message indicating the invalid position.
4. The user remains in customization mode.
5. The user clicks the 'Save Changes' button.
6. The server fails to save the new configuration.
7. The system displays a generic error message.
8. The previous dashboard configuration remains unchanged.
</td>
</tr>
<tr>
<td>Postcondition</td>
<td>The customized dashboard grid configuration is stored and linked to the user profile.</td>
</tr>
</table>

# **UC23**

<table>
<tr>
<th>User Case</th>
<th>Description</th>
</tr>
<tr>
<td>Name</td>
<td>Update Recurring Transactions</td>
</tr>
<tr>
<td>ID</td>
<td>UC23</td>
</tr>
<tr>
<td>Author</td>
<td>Marc</td>
</tr>
<tr>
<td>Date</td>
<td>06/05/2026</td>
</tr>
<tr>
<td>Description</td>
<td>As a User I want to update recurring transactions to keep my automatic financial records accurate and updated.</td>
</tr>
<tr>
<td>Actors</td>
<td>User</td>
</tr>
<tr>
<td>Preconditions</td>
<td>The user must be logged in and have at least one recurring transaction created.</td>
</tr>
<tr>
<td>Normal Flux:</td>
<td>

 1. The user accesses the recurring transactions section.
 2. The system displays the list of recurring transactions.
 3. The user selects a recurring transaction.
 4. The user clicks the 'Edit' button.
 5. The edit form is displayed with the current transaction data.
 6. The user modifies the desired fields.
 7. The user clicks the 'Save Changes' button.
 8. The system validates the new data.
 9. The recurring transaction is updated successfully.
10. The system displays a confirmation message.
</td>
</tr>
<tr>
<td>Alternative Flux:</td>
<td>

#### A1 – Invalid data

1. The user enters invalid or incomplete information.
2. The system detects validation errors.
3. The system displays the corresponding error messages.
4. The recurring transaction is not updated.

#### A2 – Server error

1. The user submits the updated transaction form.
2. The server fails to process the request.
3. The system displays a generic error message.
4. The user remains on the edit page.
</td>
</tr>
<tr>
<td>Postcondition</td>
<td>The recurring transaction information is updated and stored in the database.</td>
</tr>
</table>

# **UC24**

<table>
<tr>
<th>User Case</th>
<th>Description</th>
</tr>
<tr>
<td>Name</td>
<td>Delete Recurring Transactions</td>
</tr>
<tr>
<td>ID</td>
<td>UC24</td>
</tr>
<tr>
<td>Author</td>
<td>Marc</td>
</tr>
<tr>
<td>Date</td>
<td>06/05/2026</td>
</tr>
<tr>
<td>Description</td>
<td>As a User I want to delete recurring transactions to remove automatic records that are no longer needed.</td>
</tr>
<tr>
<td>Actors</td>
<td>User</td>
</tr>
<tr>
<td>Preconditions</td>
<td>The user must be logged in and have at least one recurring transaction created.</td>
</tr>
<tr>
<td>Normal Flux:</td>
<td>

1. The user accesses the recurring transactions section.
2. The system displays the list of recurring transactions.
3. The user selects a recurring transaction.
4. The user clicks the 'Delete' button.
5. The system displays a confirmation modal.
6. The user confirms the deletion.
7. The system removes the recurring transaction from the database.
8. The system displays a confirmation message.
</td>
</tr>
<tr>
<td>Alternative Flux:</td>
<td>

#### A1 – User cancels deletion

1. The confirmation modal is displayed.
2. The user clicks the 'Cancel' button.
3. The system closes the modal.
4. The recurring transaction remains unchanged.

#### A2 – Server error

1. The user confirms the deletion.
2. The server fails to delete the recurring transaction.
3. The system displays a generic error message.
4. The recurring transaction remains available.
</td>
</tr>
<tr>
<td>Postcondition</td>
<td>The selected recurring transaction is permanently deleted from the database.</td>
</tr>
</table>

