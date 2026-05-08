### Testing Documentation
We tested the code in two ways, unit tests and manual testing.


### Unit Tests
We wrote 38 automated unit tests across four files.


### VerificationStore 
has 8 tests. We checked that codes are generated correctly, that the right code passes, that wrong codes fail, that expired codes are rejected and that empty inputs are handled.
Password hashing has 7 tests. We checked that hashed passwords dont match plain text, that correct passwords pass the BCrypt check, that wrong passwords fail and that special characters work fine.


### ChatMessage 
has 7 tests, We checked that messages store the right sender name, that the staff flag is set correctly and that timestamps are positive.
Input validation has 16 tests. We checked email format, password format, verification code format and made sure SQL injection attempts are handled.
All 38 tests passed.


### Manual Testing
We went through the website manually and tested 20 user journeys split into four groups.
Authentication covers signup, login with correct details, login with wrong password, login with an email that doesnt exist, logout, trying to access a protected page without being logged in and the full forgot password flow. All passed.
Help page covers the live chat, bot replies, FAQ accordion, FAQ search, refund tabs and the contact form. All passed.
Staff side covers logging in as staff and being redirected to the dashboard, viewing customer messages, replying to a customer and the customer seeing the reply. All passed.
Edge cases covers signing up with a duplicate email, submitting the signup form empty and trying to access the staff area as a normal user. All passed.


### Issues Found
All bugs found during testing are documented in the GitHub issues.