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

# **UC04**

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

# **UC09**

# **UC10**

# **UC11**

# **UC12**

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

# **UC15**

# **UC16**

# **UC17**

# **UC18**

# **UC19**

# **UC20**

# **UC21**

# **UC22**
