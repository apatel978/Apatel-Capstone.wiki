# User Authentication

# Sign Up

As a new user, I want to be able to create an account so that I can access the communication features.

Acceptance Criteria:

* When logged out, I should see a "Log In" button in the navigation bar.
* Upon clicking the "Log In" button, I should be directed to a Log In form.
* At the bottom of the form, there should be a hyperlink labeled "Register" if I have no account.
* Upon clicking the "Register" hypertext, I should be directed to a "Create an account" form.
* The page should include a field asking for an email.
* The email validation should check for the "@" symbol and a domain.
* There should be an error message under the field if the email does not pass validation or if there is none given.
* The rest of the form should ask for a username and password.
* All fields are required for successful signup.
* There should be error messages for each field if they do not pass validations.
* If there are any validations, the "Sign Up" button should be disabled.
* Upon successful signup, I should be logged in and redirected to the dashboard or home page.

# Log in

As a registered user, I want to be able to log in to my account securely to access my the servers I am a member of.

Acceptance Criteria:
  
* Upon clicking the "Log In" button, I should be directed to a Log In form.
* The page should include a field asking for a username or email to log in as well as a field asking for a password.
* The form should include a "Demo User" button. Upon clicking this button, the user should be logged in to a "demo" account.
* I should be able to use either my username or email alongside my password to log in.
* If the email or username entered does not exist in the database, or the password is entered incorrectly, there should be error text that says "Email/Username and/or password credentials are invalid".
* If email/username or password does not pass validations, the error messages should appear below each incorrect field after user attempts to log in.
* After a successful login, I should be redirected dashboard or home page.

# Log out

As a registered user, I want to be able to log out of my account securely to ensure security of my information.

Acceptance Criteria:
* The user profile should have a "User Settings" button where I am redirected to my account settings.
* The settings page should have my email, username, and a "Log Out" button.
* After logging out, I should be redirected to the landing page.

# Home Page

As a logged in user, I should have a home page that gives me a profile button at the top, an overview of my current goal, a nav bar that can show me workouts I have created, all meals that have been created, and my saved meals.

Acceptance Criteria:
* I should see a navigation bar for workouts and meals at the top just below the profile button.
* I should be able to click on the profile button at the top right to show a greeting with my username and a log out button.
* I should be able to see a button to create a goal if I have not, or edit a current goal.
* I should see a list of workouts I have created.

# Goals

## Create
As a user, I want to create a new goal so that I can keep it in mind to make progress towards it.

Acceptance Criteria:

* There should be a 'Create Goal' button on the home page.
* Clicking the 'Create Goal' button should open a form that asks for the goal name and description.
* A user should not be able to submit an empty form when creating a goal.
* If the goal input field is empty then the 'Create' button should be disabled.
* After creation, I should be redirected to the home page.
* After creation, the goal should now be visible under the 'Goal' section.

## Read
As a user, I want to view my goals.

Acceptance Criteria:
* On the home page, there should be a section labeled 'Goals' with all of my current goals.
* Each goal should have a name and description displayed.
* Each goal should have a button that can be toggled depending on if it was achieved.
* The 'Goals' section should show a button to create a goal.
* Clicking on a goal should expand the goal to show the name, description, achieved status, creation time, and edit and delete buttons.

## Update
As a goal creator, I want the ability to update goal details.

Acceptance Criteria:

* As a user, I should be able to click the ‘Edit’ button from my goal's details.
* There should be a modal with a title of ‘Update Goal’.
* There should be input fields for the goal name, description, and achieved status with the current goal data prepopulating the form.
* The name and description fields should be required.
* There should be red error messages for each input if they do not pass validation.
* When changes are saved, the updated details should be reflected in the goal overview.

## Delete
As the creator of a goal, I want to be able to delete a goal that is no longer needed.

Acceptance Criteria:

* As a user, I should be able to click the ‘Delete’ button from the goal details.
* A modal should pop up with the title 'Confirm Delete'.
* There should be a warning that the goal will be deleted.
* There should be 'Cancel' and 'Delete' buttons.
* Confirming the deletion should permanently remove the goal.
* Upon successful deletion, I should be redirected to the home page.

# Workouts

## Create

As a user, I want to create a new workout so that I can keep track of my exercise routine.

Acceptance Criteria:

* There should be a 'Create Workout' button on the home page.
* Clicking the 'Create Workout' button should open a form that asks for the workout name, exercises, type, and description.
* A user should not be able to submit an empty form when creating a workout.
* If the workout input field is empty, then the 'Create' button should be disabled.
* After creation, I should be redirected to the home page.
* After creation, the workout should now be visible under the 'Workouts' section.

## Read

As a user, I want to view my workouts.

Acceptance Criteria:

* On the home page, there should be a section labeled 'Workouts' with all of my current workouts.
* Each workout should have a name, exercises, and a type.
* Each workout should have a button that can be toggled depending on if it was completed.
* The 'Workouts' section should show a button to create a workout.
* Clicking on a workout should expand the workout to show the name, exercises, type, description, and edit and delete buttons.

## Update

As a workout creator, I want the ability to update workout details.

Acceptance Criteria:

* As a user, I should be able to click the ‘Edit’ button from my workout's details.
* There should be a modal with a title of ‘Update Workout’.
* There should be fields for the workout name, exercises, type, and description with the current workout data prepopulating the form.
* The name, exercises, and type fields should be required.
* There should be red error messages for each input if they do not pass validation.
* When changes are saved, the updated details should be reflected in the workout overview.

## Delete

As a workout creator, I want to be able to delete a workout that is no longer needed.

Acceptance Criteria:

* As a user, I should be able to click the ‘Delete’ button from the workout details.
* A modal should pop up with the title 'Confirm Delete'.
* There should be a warning that all workout data will be deleted.
* There should be 'Cancel' and 'Delete' buttons.
* Confirming the deletion should permanently remove the workout.
* Upon successful deletion, I should be redirected to the home page.

# Meals

## Create

As a user, I want to create a new meal so that I can keep track of what I eat.

Acceptance Criteria:

* There should be a 'Create Meal' button on the home page.
* Clicking the 'Create Meal' button should open a form that asks for the meal name, description, recipe, calories, and protein.
* A user should not be able to submit an empty form when creating a meal.
* If the meal name, recipe, calories, or serving size field is empty, then the 'Create' button should be disabled.
* After creation, I should be redirected to the home page.
* After creation, the meal should now be visible under the 'Meals' section.

## Read

As a user, I want to view my meals.

Acceptance Criteria:

* On the home page, there should be a section labeled 'Meals' with all of my created and saved meals.
* Each meal should have a name, calories and serving size displayed, as well as a rating if any reviews exist.
* The 'Meals' section should show a button to create a meal.
* Clicking on a meal should expand the meal to show the name, recipe, calories, protein, serving size, as well as edit and delete buttons if I created the meal, or a 'Post Review' button if I did not create the meal.

## Update

As a meal creator, I want the ability to update meal details.

Acceptance Criteria:

* As a user, I should be able to click the ‘Edit’ button from my meal's details.
* There should be a modal with a title of ‘Update Meal’.
* There should be input fields for the meal name, description, ingredients, and date with the current meal data prepopulating the form.
* The name and description fields should be required.
* There should be red error messages for each input if they do not pass validation.
* When changes are saved, the updated details should be reflected in the meal overview.

## Delete
As a meal creator, I want to be able to delete a meal that is no longer needed.

Acceptance Criteria:

* As a user, I should be able to click the ‘Delete’ button from the meal details.
* A modal should pop up with the title 'Confirm Delete'.
* There should be a warning that the meal will be deleted.
* There should be 'Cancel' and 'Delete' buttons.
* Confirming the deletion should permanently remove the meal.
* Upon successful deletion, I should be redirected to the home page.

# Meal Reviews

## Create

As a user, I want to create a meal review so that I can share my thoughts on a meal.

Acceptance Criteria:

* There should be a 'Create Meal Review' button on the meal details page if I am not the creator of a meal.
* Clicking the 'Post Review' button should open a modal that asks for the review text and rating.
* A user should not be able to submit an empty form when creating a meal review.
* If the review input field is empty, then the 'Create' button should be disabled.
* After creation, I should be redirected to the meal details page.
* After creation, the review should now be visible under the 'Reviews' section of the meal.

## Read

As a user, I want to view meal reviews.

Acceptance Criteria:

* On the meal details page, there should be a section labeled 'Reviews' with all current reviews for that meal.
* Each review should have the name of the user who made the review, review text, and rating displayed.
* An 'Edit Review' button should be displayed if I am the creator of a review.
* The 'Reviews' section should show a button to create a review.

## Update

As a review creator, I want the ability to update my meal review.

Acceptance Criteria:

* As a user, I should be able to click the ‘Edit’ button from my review's details.
* There should be a modal with a title of ‘Update Review’.
* There should be input fields for the review text and rating with the current review data prepopulating the form.
* The review text and rating fields should be required.
* There should be red error messages for each input if they do not pass validation.
* When changes are saved, the updated details should be reflected in the review overview.


## Delete

As a review creator, I want to be able to delete a meal review that is no longer needed.

Acceptance Criteria:

* As a review owner, I should be able to click the ‘Delete’ button from my review's details.
* A modal should pop up with the title 'Confirm Delete'.
* There should be a warning that the review will be deleted.
* There should be 'Cancel' and 'Delete' buttons.
* Confirming the deletion should permanently remove the review.
* Upon successful deletion, I should be redirected to the meal details page.
* Upon successful deletion, the meal should have its rating updated.