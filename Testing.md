### Testing Documentation
We tested the code in two ways, unit tests and manual testing. The automated tests cover unit, integration, route tests, template checks, and JS consistency checks.


### Unit Tests
We wrote 115 automated unit tests across several files.


### VerificationStore
has 8 tests. We checked that codes are generated correctly, that the right code passes, that wrong codes fail, that expired codes are rejected and that empty inputs are handled.

Password hashing has 7 tests. We checked that hashed passwords don't match plain text, that correct passwords pass the BCrypt check, that wrong passwords fail and that special characters work fine.

Forgot-password route tests check that reset-code sending requires an email, that verification requires an account key, that verification requires a code, and that password reset requires a new password.

### Route and Integration Tests
Checked that signup rejects missing required fields, catches duplicate emails, creates a session after successful signup, redirects logged-in users away from login and blocks logged-out users from protected pages.

### Help and Ticket Connection
Help and ticket route tests check the help contact form uploads the ticket to the user side of tickets, ticket images appear correctly, tickets can be viewed on the staff side, and the ticket status/reply functionality still renders correctly.

### ChatMessage 
has 7 tests. We checked that messages store the right sender name, that the staff flag is set correctly and that timestamps are positive.
Input validation has 16 tests. We checked the email format, password format, verification code format, and made sure that SQL injection attempts are handled.

###Flight Tests

Flight tests cover flight schedule generation, route helpers, cabin logic, date carousel behaviour and flight status formatting. We checked that expired unbooked (by humans) flights can be removed without deleting booked past flights, duplicate generated flights are avoided, carousel dates disable unavailable dates, route query strings are built correctly, and flight-related information displays correctly.

##Payment
Booking and payment route tests check booking URL helpers, payment fallback, payment summary rendering, and that Stripe payment-related stuff works properly.



### Manual Testing
We went through the website manually and tested 20 user journeys split into four groups.
Authentication covers sign up, log in with correct details, log in with wrong password, log in with an email that doesn't exist, log out, trying to access a protected page without being logged in, and the full forgot password flow. All passed.
The help page covers the live chat, bot replies, FAQ accordion, FAQ search, refund tabs, and the contact form. All passed.
Staff side covers logging in as staff and being redirected to the dashboard, viewing customer messages, replying to a customer, and the customer seeing the reply. All passed.
Edge cases cover signing up with a duplicate email, submitting the signup form empty and trying to access the staff area as a normal user. All passed.


### Issues Found
All bugs found during testing are documented in the GitHub issues.