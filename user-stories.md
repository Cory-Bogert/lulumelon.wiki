# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/users` page:
    * I would like to be able to enter my email, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/session` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the log-in form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/session` and `/users` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying projects.
      

## 

## Cart

### Create Cart

* As a logged in user, I want to be able to add items to shopping cart.


### Read Cart

* As a logged in, I want to be able to view all of the items in the shopping cart.
* I would like to have easy access to the cart at any point on the website
   

### Update Cart

* As a logged in user, I want to be able to edit my Cart to alter sizes/colors.
* I can click "Edit" to make permanent changes to Cart so I can fix any mistakes made.


### Deleting Cart

* As a logged in user, I want to be able to delete my items in my Cart by clicking a Delete button associated with each item.
* I can click "Delete" to permanently delete an item I have added.


## 

## Reviews

### Create

* As a logged in user, I want to be able to create new reviews to any purchased items.
* So that I can voice my opinion on the item.


### Viewing

* As a logged in/out user, I want to be able to view all of the reviews associated with any item.
* I can view all of the reviews I have written:
* So that I can read and interact with all of the reviews created.
      

### Updating Reviews

* As a logged in user, I want to be able to edit my Reviews by clicking an Edit button associated with the Review.
* I can click "Edit" to make permanent changes to any Review I have posted.
* So that I can fix any errors I make in my Review.

### Deleting Reviews

* As a logged in user, I want to be able to delete my Review
* I can click "Delete" to permanently delete a Review I have posted.


## 

### Create Rewards

* As a Project owner, I want to be able to create Rewards to users that pledge to my Project.
  * When I'm on the `/createreward/:projectId' page:
    * I can create and submit a new reward to the reward page:
      * So that I can incentivise other users to pledge to my project.


### Viewing Rewards

* As a logged in/out user, I want to be able to view all of the Rewards associated with any particular project.
  * When I'm on the `/profile/:rewardId/rewards` page:
    * I can view all of the Rewards:
      * So that I can read all of the tiers for different amounts pledged.
      

### Updating Rewards

* As a logged in user, I want to be able to edit my Rewards by clicking an Edit button .
  * When I'm on the `/profile/:rewardId/rewards`:
    * I can click "Edit" to make permanent changes to the Rewards I have posted.
      * So that I can fix any errors I make in my Rewards.

### Deleting Rewards

* As a logged in user, I want to be able to delete my Rewards by clicking a Delete button associated with the Project.
  * When I'm on the `/profile/:rewardId/rewards`:
    * I can click "Delete" to permanently delete any Rewards I have posted.
      * So that if I realize I dont want a certain tier of Rewards I can remove them.

## 



### Search and Filter

* As a logged in/out user, I want to be able to search for different projects.
  * When I'm on the `/` page:
    * On click I should be able to search for any project :
      * So that I can find particular projects I may be interested in.

* As a logged in/out user, I want to be able to filter projects on predefined categories.
  * When I'm on the `/` page:
    * On click I should be able to filter all projects of a certain category :
      * So that I can find particular projects I may be interested in.

### Profile Page

* As a logged in user, I want to be able to view my profile page.
  * When I'm on the `/profile` page:
    * On click I should be able to see my created projects and pledges associated with other projects :
      * So that I can view or edit all associated projects.
      