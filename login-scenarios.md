# Login Scenarios

## Scenario 1: Successful Login
- **Given** a registered user is on the login page with a valid email and password
- **When** the user enters their credentials and clicks the "Log In" button
- **Then** the system authenticates the user and redirects them to their dashboard

## Scenario 2: Failed Login (Invalid Password)
- **Given** a registered user is on the login page with a valid email and an incorrect password
- **When** the user submits the login form
- **Then** the system denies access, keeps the user on the login page, and displays an error message indicating invalid credentials
