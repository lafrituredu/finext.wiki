---
title: DetailedUseCases
---
# The Details of each UserCase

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
<td>Uc04</td>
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
<td>User must be logged in</td>
</tr>
<tr>
<td>Normal Flux</td>
<td>

1. The user, while inside the application with an active session, locates and clicks the **"Logout"** button (or equivalent icon).
2. The system optionally shows a confirmation message or proceeds directly.
3. The system sends a request to the server to invalidate the current session (delete token, destroy session on the backend).
4. The server confirms the invalidation.
5. The system clears all authentication data on the client side (cookies, localStorage, sessionStorage, etc.).
6. The system redirects the user to the home page or login screen.
</td>
</tr>
<tr>
<td>Alternative Flux</td>
<td>

* The system detects that the session is no longer valid (e.g., missing token).
</td>
</tr>
<tr>
<td>PostConditions</td>
<td>The user's session is invalidated. The system redirects to the home or login page. Access to protected resources is no longer allowed.</td>
</tr>
<tr>
<td>Exceptions</td>
<td>

**Session already expired or invalid**

**Network or server error**

**Token already revoked**
</td>
</tr>
</table>

