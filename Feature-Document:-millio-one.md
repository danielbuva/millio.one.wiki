This feature document outlines the key features of the millio one project. The project aims to create functionality similar to a journaling application. It focuses on providing two Minimum Viable Product (MVP) features for managing journal check ins and mood check ins.

## MVP Features

1. **User Authentication and Authorization**

- Description: Implement a secure user authentication and authorization system.
- Feature: Log in
  - Description: Implement a secure user authentication and authorization system.
  - User Stories:
    - As a site visitor (when not signed in). I want to be able to sign from the landing page.
    - As an AppAcademy instructor, I want to be able to press a single button to successfully log in to a "demo" account.
    - As an authenticated user, I want to refresh any page I'm on and stay signed in.
  - Acceptance Criteria:
    - During onboarding on the landing page of the site, a "Log in" button must be on the page.
    - Upon clicking the "Log in" button, it opens a modal pop-up that prompts the Username and Password input boxes and a "Log in" button.
    - Within the modal, the "Log in" button must be disabled anytime the username is less than 4 characters or the password is less than 6 characters.
    - Attempting to log in with an invalid username or password must prompt the error message "The provided credentials were invalid".
    - Upon logging in with a valid username and password, it must successfully log-in the user and sets their session cookie.
    - Upon logging in with a valid username and password, the page navigates to the user's view of the app.
    - Upon logging in with a valid username and password, it shows the User Menu Button (see next feature).
    - In the log-in modal, an extra link or button is available with the label "Log in as Demo User". Upon clicking this "Log in as Demo User" button, it will log the user into the "demo" account.
    - Upon closing the log-in modal, it resets errors and clears all data entered. When it reopens it will be in the default state (empty inputs and disabled button).

- Feature: User Menu and Log Out
  - User Stories:
    - As an authenticated user (signed in), I want to be able to sign out from any page.
    - As an authenticated user, I want to be able to view my account information from any page.
  - Acceptance Criteria:
    - On every page of the site, I should be able to see a User Menu Button in the upper-right corner that opens a user drop down menu when clicked.
    - After a user successfully logs in, The user drop down menu contains the logged in user's first name as a greeting: "Hello, "<first name>".
    - After a user successfully logs in, The user drop down menu contains the logged in user's email: <email>.
    - After a user successfully logs in, The user drop down menu contains: a "Log out" Button as a menu option.
    - After a user successfully logs in, the user menu does NOT contain the "Log in" or "Sign up" menu options.
    - Upon clicking anywhere outside the User Menu (including on the User Menu Button), the menu drop down hides.
    - Upon clicking anywhere on the greeting or email inside the user drop down menu, the User Menu remains open.
    - Upon clicking the "Log out" menu option, it performs a log out where it will clear the session/cookie.
    - Upon clicking the "Log out" button, it performs a log out where it will close the user drop down menu.
    - Upon clicking the "Log Out" button, it performs a log out where it will navigate the user to the home page (/).

- Feature: Sign Up
  - User Stories:
    - As a site visitor, I want to be onboarded/ sign up upon entering the landing page.
    - As a new user, I want to be able to automatically sign in when I am onboarded.
  - Acceptance Criteria
    - When logged out and on the landing page, I should go through a multi page form onboarding me and collect my data one at a time and sign me up at the end (see wireframe)
    - The new user account form should show placeholders or labels and input boxes for: "First Name", "Last Name", "Email", "Username", "Password", and "Confirm Password".
    - after a successful sign-up is completed, the user is navigated to the home page

2. **Check Ins CRUD**

- Description: Allow users to create, read, update, and delete check ins.
- Feature: Create a New Check in
  - User Stories:
    - As an authenticated user, I want to create a check in to include in my journey.
    - As an authenticated user, when I successfully create a check in, I want to see its details added to my journey immediately.

  - Acceptance Criteria:
    - There should be a "Morning Check in" button at the home route under daily reflections (see wireframe).
    - There should be a "Evening Check in" button at the home route under daily reflections (see wireframe).
    - Upon clicking the button, the user should be navigated to a blank multi page form to gather the data for a new check in (see wireframe).
    - The first page should include: a heading of "How well did you sleep today?" if it's a morning check in and "How well rested did you feel today", and inputs to select how well rested/sleep you felt (see wireframe)
    - The second page should include: a heading of "How would you motivated are you?"/ "How stressful was your day?", and a selection of radio inputs to check the description of how they are feeling
    - The third page should include: a heading of "What's your main focus for today?"/ "How productive did you feel today?" and some input radio/ check boxes for the user to choose
    - The fourth page for morning reflection should include: a heading of a random prompt relative to their choice of focus for the day/ , and a text area for the user to write the reason why or any notes
    - the fourth page for evening reflection should include: a heading of "How would you describe how you're feeling today?" and a selection of mood descriptors to pick from
    - the fifth page for morning reflection should include: a heading of a second random prompt relative to gratitude and a text area for the user to respond to the prompt
    - the fifth page of evening reflection should include: a heading of "Which of these things are influencing your feelings today?" and check box inputs for the user to select the origin of the feeling
    - the sixth page for morning reflection should be a good job page and a final prompt asking the user if they are ready for the day
    - the sixth page for evening reflection should be a prompt asking for a short summary of the user's day with a caption based on the feeling and origin of the feeling they chose
    - the seventh page for evening reflection should be a good job page and final prompt asking the user if they are ready for the night
    - after completing the check in the user will go back to the journey page where they will see the new entry added to the top without refreshing
    - navigating away and back to the create check in form form clears all data entered, so it displays in the default state (empty inputs)

- Feature: Journey Page - List of All Entries (including Morning/Evening check ins and mood check ins)
  - User Stories:
    - As a site visitor or authenticated user, I want to see a list of entries I made with the type as the title and some more info describing the entry (see wireframe)
  - Acceptance Criteria:
    - on the Journey page of the site, I should see a tile list of all the entries
    - each entry tile in the tile list should have a icon, a title, and the description (see wireframe)
 the spot as a decimal.
    - each entry tile should have a timestamp (00:00PM format)
    - Clicking any part of the entry tile should navigate to that entry's detail page.

- Feature: View Entry Details
  - User Stories:
    - As a site visitor or authenticated user, I want to see a minimum of 1 image (preview image) on the spot's details page with:
      - The prompts and answers underneath (see wireframe)
      - The day and time of the entry
      - The type of the entry
      - A more button that opens a menu (see wireframe)
    - NOTE: More button will be covered in a separate feature.
  - Acceptance Criteria:
    - On the check in's detail page, the following information should be present: a Heading <entry type>, date time: <day>, <time>, 
Each prompt from the entry and answers to the prompts
    - The more button

- Feature: Update Check ins
  - User Stories:
    - As an authenticated user, I want to be able to view the check ins I have posted in one place.
    - As an authenticated user, I want to be able to update a check ins I posted.
    - As an authenticated user, I want to be able to delete a check ins I posted.
  
  - Acceptance Criteria:
    - When on a check in detail page clicking the more button should open a drop down menu (see wireframe) and clicking on "Edit", it should navigate the user to the create check in form first page with pre-populated choices based off the entry being edited by the user.

- Feature: Delete a Check in
  - User Stories:
    - As an authenticated user, I want to delete a check in I created.
    - As an authenticated user, I want to be prompted to confirm deleting a spot before it happens.

  - Acceptance Criteria:
    - Clicking "Delete" on one of the check in detail page more dropdown menu opens a confirmation modal popup that should contain: a prompt: "Are you sure you want to delete this <type> check in?", a button: "delete" in red, and another button: "cancel" in black/white
    - After a check in is deleted, it should be removed from the entry list in the journey page. No refresh should be necessary

3. **Mood CRUD**

- Description: Provide users the ability to read, create, update, and delete Mood entries.

- Feature: Create a Mood entry
  - User Stories:
    - As an authenticated user, when on the home page I want to be able to create a mood entry to include in the journey page.

  - Acceptance Criteria:
    - There should be a "Mood entry +" button at the home route under daily reflection's buttons (see wireframe).
    - Upon clicking the button, the user should be navigated to a blank multi page form to gather the data for a new mood entry (see wireframe).
    - The first page should include: a heading of "How are you feeling?", a caption of "Date: <today's date and time>", and inputs to select how you are feeling (see wireframe)
    - The second page should include: a heading of "How would you describe how you're feeling", a sub header display what mood they chose, and a selection of check box inputs to check the description of how they are feeling.
    - The third page should include: a heading of "What's going on. what's making you feel <describer user chose>", more check box like inputs to choose the origin of the mood.
    - The fourth page should include: a heading of "Why do you think <mood origin> is making you feel this way?", and a text area for the user to write the reason why or any notes.
    - The fifth page should include: a heading of the mood descriptor chosen, and a body text giving some insight on the feeling/ mood.
    - The sixth page should include: a heading of a prompt specific to the type of mood chosen, a caption asking a follow up prompt and a text area for the user to respond to the prompt.
    - The last page should ask if the user would like to do a breathing exercise with yes or no options.
      - clicking yes would open a modal to another form for breathing (not required for MVP/ see wireframe/ next feature)
      - clicking no would go to a "good job" screen
    - after completing the check in the user will go back to the journey page where they will see the new entry added to the top without refreshing
    - navigating away and back to the create check in form form clears all data entered, so it displays in the default state (empty inputs)

- Feature: View Mood entries
  - User Stories:
    - As a site visitor or authenticated user, when viewing the journey page, I want to all of my mood entries

  - Acceptance Criteria:
    - On the check in's detail page, the following information should be present: a Heading <entry type>, date time: <day>, <time>, 
Each prompt from the entry and answers to the prompts
    - The more button

- Feature: Update a Mood entry
  - User Stores:
    - As an authenticated user, I want to be able to edit a mood entry I created.
  
  - Acceptance Criteria:
    - On a mood entry details page, there is an more button that opens a drop down menu with a button of "Edit"
    - Clicking the edit button will open the create mood entry form that has the user's mood data
    - The user can change the each answer to each prompt
    - after editing the mood, the mood is displayed in the journey page

- Feature: Delete a Mood entry
  - User Stories:
    - As an authenticated user, I want to be able to delete a mood entry I made.

  - Acceptance Criteria:
    - Clicking "delete" on one of the check in detail page more dropdown menu opens a confirmation modal popup that should contain: a prompt: "Are you sure you want to delete this <type> check in?", a button: "delete" in red, and another button: "cancel" in black/white
    - After a check in is deleted, it should be removed from the entry list in the journey page. No refresh should be necessary
