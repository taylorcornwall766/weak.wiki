
## Landing Page
* When navigating to the website, I should see a landingpage `/` with an option to click login for already existing users, a demo user login, and a signup form for new users.

## Users (CR)
### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.


### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-in form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.



### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on the landing page to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on the landing page:
    * I can click on a Demo User button for demo profile or  sign up as regular user profile or open a modal to log me in and allow me access the site's functionality.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying the landing page.


## Exercises (CRUD)

### Viewing all exercises
  * I should be able to visit the exercises page `/exercises` of the website which displays all the exercises on the website.
  * On click of an exercise tile, I should be redirected to the exercise creators page
  * I should also be able to view all exercises when adding exercises to a workout

### Adding an exercises
* As a logged in user, I should be able to  click on a button on my page to create a new exercise, this button will open the `/exercises/new` page to create the exercise.
  * after successfully submitting the exercise the modal should close and the my exercises carousel should update
### Deleting an exercise
  * on hover over an exercise in my carousel I should see a delete button, which will open a confirm delete modal, the confirm delete modal will then either cancel the delete or delete the exercise

### Updating an exercise
  * on hover over an exercise in my exercises  carousel I should see an edit button, which will open a form/modal to edit the exercise, I should then be prompted to confirm or cancel changes which will either save the updates or just close the modal.
