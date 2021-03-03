## Login

As an **unauthorized user**, I want to **be able to login to the website via
a form**, so that I can **access my private information**. While not logged in, I should be able to still search and view posts.

### Questions

- Will the user enter a username or an email address to login?
  - User will login via username and password
- What routes should we use for login?
  - User will login via `/login` route
- Where should the user be redirected after login?
  - User will be redirected to the `/characters` Character Dashboard
- What happens if the user doesn't exist yet?
  - login form will fail and throw an error.
- What happens if the user enters the wrong password?
  - login form will fail and throw an error.

### Acceptance Criteria

1. **Given** that I'm a logged-out user and
   - **When** I'm on the `/login` route
   - **Then** there will be a login form with an username and password field and a
     "Login" button to submit the form.
2. **When** I try to fill out the form with an invalid username and password
   combination and press Enter or press the "Login" button
   - **Then** I will see an error with the form.
3. **When** I try to fill out the form with a username that doesn't exist in the
   system and press Enter or press the "Login" button
   - **Then** I will see an error with the form.
4. **When** I try to fill out the form with a valid username and password and press
   press Enter or press the "Login" button
   - **Then** I will be redirected to the Character Dashboard at the `/characters` route.
5. **Given** that I am a logged-in user
   - **When** I refresh the page
   - **Then** I will still be logged in.


## Signup

As an **unauthorized user**, I want to **be able to sign up for the website
via a signup form**, so that I can **access DnD Spell Tracker**.

### Questions

- Will the user enter a username and an email address to signup?
  - User will set a username and enter their email address.
- Will we confirm their password during signup?
  - Yes
- What routes should we use for signup?
  - We'll use `/signup`
- Where should the user be redirected after signup?
  - After signing up they should be redirected to the Character Dashboard page
- What happens if the user with the username or email already exists?
 - An error will appear on the form indicating those credentials are in use.
- What happens if the user enters the wrong password confirmation?
  - An error will appear on the form indicating the password confirmation didn't match the set password.

### Acceptance Criteria

1. **Given** that I'm a user who has not signed up yet and
   - **When** I'm on the `/signup` route
   - **Then** there will be a signup form with an email, username, and password
     field and a "Sign Up" button to submit the form.
2. **When** I try to fill out the form with an email or username that already
   exists with a valid password and press Enter or press the "Sign Up" button
   - **Then** at the top of the form, I will see a red message
     `User with that email or username already exists.`
3. **When** I try to fill out the form with a valid email, username, and
   password and press Enter or press the "Sign Up" button
   - **Then** I will be redirected to the Character Dashboard.
4. **Given** that I am a user that just signed up
   - **When** I refresh the Character Dashboard
   - **Then** I will still be logged in

## Demo User

As a **first-time user who just wants to demo DnD Spell Tracker**, I want to **be able to
try out the site with a demo user login via a single button click on the login
and signup form**, so that I can **access the site without having to go through
the trouble of creating a new account**.

### Questions
- Will you need any personal information
  - No, the demo user button will act without any specific data

### Acceptance Criteria
1. **Given** That I'm an unauthorized user
**When** I click on the demo user button
**Then** I should be able to view and use the site using the Demo User credentials

## Logout

As a **logged-in user**, I want to **logout via a button on the navigation
bar**, so that I can **hide my account information to the rest of the users
on this device**.

### Questions
- Will the button be available in the navbar
  - Yes
- When the user logs out, where will they be directed?
  - Back to the login page at `/login`

### Acceptance Criteria
1. **Given** That I am a logged in user
**When** I click the logout button
**Then** I will be redirected back to the login page and my credentials won't be in use anymore

## Character Dashboard
As a **logged in user** I want to be able to view the character dashboard where I can **create a new character** or **select an existing character**.

### Questions
- What will the user see when navigating to the page?
  - The user will see a navbar which includes the logout and spell browser buttons.
- What if a user doesn't have any characters?
  - The user will see a button allowing them to add a new character.
- What if the user already has a character?
  - The user will be able to select that character to view their spells and slots. They will also have to option to add a new character.

### Acceptance Criteria

1. **Given** that I'm a user who has logged in
   - **When** I navigate to the character dashboard
   - **Then** I will see my existing characters and the option to add new characters
2. **When** I click on a character
   - **Then** I will be directed to that character's spells
3. **When** I click on add a character
   - **Then** then I will be directed into the add a character form.

