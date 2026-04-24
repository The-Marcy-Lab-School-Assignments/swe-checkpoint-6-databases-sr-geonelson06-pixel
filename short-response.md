# Short Response: Databases Checkpoint

Answer each question below in complete sentences. Aim for 3–5 sentences per answer — enough to show that you understand the concept, not just that you memorized a definition. Use the exact terms and concepts from the lessons, but write in your own words. Specific examples and analogies are encouraged.

---

## Question 1

What is the difference between **authentication** and **authorization**? Give a concrete example of how a user would encounter each in the context of a fullstack web application.

**Your answer:**

Authentication and authorization are related but serve different purposes. Authentication is the process of verifying who a user is, usually by checking their credentials like a username and password during login. Authorization, on the other hand, determines what that authenticated user is allowed to do within the application. For example, when a user logs into a fullstack app, entering the correct password is authentication. After logging in, if they try to access an admin dashboard, the server checks their role to decide if they have permission—that is authorization.

## Question 2

Why should passwords **never** be stored as plaintext in a database? Explain what hashing is and its key properties that allow a server to verify a password without ever storing the original?

**Your answer:**

Passwords should never be stored as plaintext because if the database is compromised, attackers would instantly have access to every user's actual password. Hashing is a process that converts a password into a fixed-length string of characters using a one-way algorithm. A key property of hashing is that it is irreversible, meaning you cannot derive the original password from the hash. Another important property is that the same input always produces the same output, allowing the server to compare hashes during login. This way, when a user logs in, the server hashes the entered password and compares it to the stored hash without ever needing to store or reveal the original password.

## Question 3

Explain what it means when we say that "HTTP is stateless"? Explain why cookies are necessary in order to keep users logged-in across multiple sessions and how a server and a client work together to achieve this functionality.

**Your answer:**

When we say HTTP is stateless, we mean that each request from a client to a server is independent and the server does not automatically remember previous requests. This becomes a problem for things like login sessions, because the server would otherwise forget who the user is after each request. Cookies solve this by storing a small piece of data (like a session ID or token) in the user's browser. The browser automatically sends this cookie with every request, allowing the server to recognize the user across multiple interactions. Together, the client stores and sends the cookie, and the server uses it to maintain a continuous logged-in experience.

## Question 4

A frontend can hide a "Delete Account" button from users who aren't logged in. Why isn't that enough to protect the `DELETE /api/users/:id` route on the server? What are the two layers of protection that the backend implements to protect against this?

**Your answer:**

Hiding a "Delete Account" button on the frontend is not enough because users can still manually send requests to the server using tools like Postman or the browser console. The frontend only controls the user interface, not actual security. The backend must enforce security using two layers of protection: authentication and authorization. First, authentication ensures the user is logged in by verifying their identity, usually through a session or token. Second, authorization ensures that the user has permission to perform the action, such as only allowing a user to delete their own account or restricting certain actions to admins.

## Question 5

What is **SQL injection**? Explain what makes the code below unsafe, then describe how parameterized queries fix the problem.

```js
// Unsafe — never do this!
pool.query(`SELECT * FROM users WHERE username = '${username}'`);
```

**Your answer:**

SQL injection is a security vulnerability where an attacker manipulates a SQL query by injecting malicious input. The provided code is unsafe because it directly inserts user input into the query string, allowing someone to alter the query's logic. For example, a user could input something like ' OR 1=1 -- to bypass authentication or access unintended data. Parameterized queries fix this problem by separating the SQL code from the user input, treating the input strictly as data rather than executable SQL. This ensures that even if the input contains malicious characters, it cannot change the structure or intent of the query.

## Question 6

What problem does the **`/api/auth/me`** endpoint pattern solve? When does the frontend call it and what does it return?

**Your answer:**

The /api/auth/me endpoint solves the problem of determining the currently logged-in user when the frontend first loads or refreshes. Since HTTP is stateless, the frontend does not automatically know who the user is after a page reload. The frontend calls this endpoint on app startup to check if a valid session or token exists. The server reads the cookie or token, verifies it, and returns the user's data if they are authenticated. This allows the frontend to restore the user's session and update the UI accordingly, such as showing their profile or protected content.
