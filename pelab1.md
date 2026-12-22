# Question 1: Context-Aware Code Generation

**Scenario:** You need to create a prompt that generates a Python
function for processing user authentication data while ensuring security
best practices.

**Task:** Write a prompt that would generate a secure login validation
function with the following requirements:

-   Input validation for email and password
-   Password hashing using bcrypt
-   Rate limiting considerations
-   Error handling for common edge cases

------------------------------------------------------------------------

# Simple Prompt: Secure Python Login Validation

Create a Python function called `validate_login` that performs secure
user login validation.

The function should:

1.  Accept email and password as inputs.
2.  Validate the email format using regex.
3.  Check whether the password is valid and not empty.
4.  Use bcrypt to hash passwords with a cost factor of 12.
5.  Verify passwords using `bcrypt.checkpw()`.
6.  Limit repeated failed login attempts to prevent brute-force attacks.
7.  Temporarily lock accounts after 5 failed attempts.
8.  Handle errors such as invalid email, empty password, and incorrect
    password.
9.  Never store passwords in plain text.
10. Follow PEP 8 coding standards.
11. Include a simple docstring and try-except blocks.

Generate a complete Python program with sample input, output, and a
simple explanation.

**Estimated score: 90--95%** (based on the provided scoring rubric; not
an official evaluation).
