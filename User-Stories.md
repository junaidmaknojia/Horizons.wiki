# Logged Out User
## Sign Up
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
    * When I'm on the `/signup` page:
       * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
       * I would like the website to log me in upon successful completion of the sign-up form.
       * So that I can seamlessly access the site's functionality
## Log In
* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
   * When I'm on the `/login` page:
      * I would like to be able to enter my email and password on a clearly laid out form.
      * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality.
   * When I enter invalid data on the sign-up form:
      * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.
   * When I enter invalid data on the log-up form:
      * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password), so that I can try again without needing to refill forms I entered valid data into.

# User Experience
## Log Out 
* As a logged in user, I want to log out via an easy-to-find logout button on the navigation bar.
   * While on any page of the site:
      * I can click the profile icon from the navbar and have the logout button appear
      * I get rerouted to the splash page to be able to log in again

## Requests
* As a mentee, I want to send a request
   * When I'm searching for mentors
      * The page filters mentors based on my filter criteria
      * The mentor icon has a request button that sends a request
   * When I visit a mentor's profile page
      * I can click the request button in their profile
* As a mentor, I want to handle a request
   * When I'm in my dashboard
      * I want to see all pending requests
      * I want to approve or reject requests

## LinkedIn / Gmail Account
* As a user
   * When I'm creating an account
      * I want to be able to link my LinkedIn account
      * I want to be able to link my Gmail account
   * When I'm logging into my account
      * I want to click "log in with LinkedIn" to use those credentials
      * I want to click "log in with Gmail" to use those credentials
* As a mentor or mentee
   * When I populate my profile
      * I want my associated credentials to provide the profile pic, name, email, and password

# Demo User
* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
   * When I'm on either the `/signup` or `/login` pages:
      * I can click on a Demo User button to log me in and allow me access as a normal user (mentor or mentee), so that I can test the site's features and functionality without needing to stop and enter credentials.