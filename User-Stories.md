### Sign up

As an unregistered user, I want to be able to sign up for the website via a sign-up form.

* When I'm on the `/signup` page:
  * I want to be able to enter my credentials (first name, last name, username, email, and password) on a form.
    * The website will log me in upon successful completion of the sign-up form.
    * So that I can access the site's functionality

* When invalid data is entered on the sign-up form:
  * I would like the website to display the validations I failed to pass. This prevents me from submitting the form until all fields pass validation.
  * So that I can enter the data into the input fields and attempt to submit again.


### Log in

As a registered user I want to be able to log in to the website via a log-in form.

* When I'm on the `/login` page:
  * I would like to be able to enter my email, and password on a form.
    * I would like the website to log me in upon successful completion of the log-in form.
    * So that I can seamlessly access the website and all its functionality
  * When invalid data is entered on the log-in form:
    * The website will inform me of the validations I failed to pass, and prevent me from submitting the form until all fields pass validation.
    * So that I can fix the invalid fields and attempt to submit again.

### Demo User

As an unregistered user, I would like to have a button next to the `/signup` and `/login` pages to allow me to sign in as a guest user and checkout the site without needing to sign up or log in.

* When I'm on either the `/signup` or `/login` pages:
  * I can click on a Demo User button to log me in as a guest and allow me access as a registered user.
  * So that I can test the site's features and functionality without needing to submit any credentials.

### Log Out

As a logged in user I want to end my session by logging out using a log out button on the navigation bar.

* While on any page of the site:
  * I can log out of my account and be redirected to the website's homepage.
  * So that I can end my session.

## Posts
### Create Posts
* As a logged in user I want to be able to upload image files.
  * When I'm on any page I can click a button on the nav bar to upload an image:
    * I can submit a form that includes a link to upload an image and write a caption.
    * I can preview my post before submitting to confirm the content before I upload it to the website.
      * So I can share a post along with a caption to my feed
### Viewing Posts
* As a logged in user I want to be able to view the most recent posts from the users I follow, sorted by most recent posts uploaded.
  * When I'm on the main page `/`:
    * I can view the recent posts from users I follow.
      * So that I can view and interact with the posts of users I follow. 
* As a logged in user I want to be able to view posts shared across the database along with its respective likes and comments.
    * When I'm on the explore page `/explore`:
      * I can view the content of the post as well as its associated likes and comments.
      * So that I can read and interact with other users, and add my own thoughts in the comments.
### Updating Posts
* As a logged in user, I want to be able to edit my post by clicking an Edit button anywhere that post appears.
  * When I'm on the main page `/`, or my profile page `/users/<id>`:
    * I can click the "Edit" button to submit any changes to post's caption.
      * So that I can fix or update the post's caption.
### Deleting Posts
* As a logged in user, I want to be able to delete my posts by clicking a Delete button anywhere that post appears.
  * When I have the post desired selected:
    * I can click the "Delete" button to permanently delete a post I have uploaded.
      *  I can remove a post if I no longer desire displaying that post on my profile.

## Comments
### Create Comments
* As a logged in user I want to be able to post new comments on posts.
  * When I'm on the main page `/`, a profile page `/users/<id>`, or the explore page `/explore`:
    * I can submit a form that will upload my comment to a post.
    * I can preview my post and confirm its content before submitting the content to website.
      * Allows me to interact with the post and users.
### Viewing Comments
* As a logged in user I want to be able to view a post's comments.
  * When I'm on the main page `/`, a profile page `/users/<id>`, or the explore page `/explore`:
      * I can view a post's comments by clicking on the image.
      * So that I can read and interact with other users' comments and add my own thoughts if desired.
### Updating Comments
* As a logged in user I want to be able to edit my comments by clicking an Edit button associated with the content anywhere that the content appears.
  * When I'm on the main page `/`, a profile page `/users/<id>`, or the explore page `/explore`:
    * I can click the "Edit" button to make changes to the comment I submitted.
      * In order to fix or update any comments I submit.
### Deleting Comments
* As a logged in user I want to be able to delete my comments by clicking the menu button "..." anywhere that the content appears.
  * When I'm on the main page `/`, a profile page `/users/<id>`, or the explore page `/explore`:
    * I can click the "Delete" button to permanently delete a comment I have posted.
      * I can easily remove a comment if I no longer desire to have it posted on a post.

## Likes
### Create Likes
* As a logged in user I want to be able to like a post.
  * When I'm on the main page `/`, a profile page `/users/<id>`, or the explore page `/explore`:
    * I can click a "Like" button to add a like to a post.
      * So that I can commend my interest on that post.
### View Likes 
* As a logged in user I want to be able to view all the users who have liked the post
### Deleting Likes
* As a logged in user I want to be able to unlike a post.
  * When I'm on the main page `/`, a profile page `/users/<id>`, or the explore page `/explore`:
    * I can re-click the "Like" button to remove the like I previously posted.
      * In case I no longer desire to like the post or if it was clicked on by mistake.

## Following
### Create Follows
* As a logged in user I want to be able to follow another user.
  * When I'm on the user's page at `/users/<id>`:
    * I can click a "Follow" button to subscribe to a user.
      * In order for that user's content to show up on my personal feed.
### View Followers
* As a logged in user I want to be able to view a user's followers.
  * When I'm on the user's page, `/users/<id>`:
    * I can click a button to view the user's followers list.
      * So that I can view other users that share the same interests.
### View Following
* As a logged in user I want to be able to view a user's following.
  * When I'm on the user's page, `/users/<id>`:
    * I can click a button to view the user's following list.
      * So that I can view the interests of the user of who they follow.
### Delete Follows
* As a logged in user I want to be able to unfollow a user I follow.
  * When I'm on the user's page, `/users/<id>`:
    * I can click a button to unfollow the post's original poster.
      * So that I can opt out of viewing their content on my personal feed.

## Search
### Search Bar
* As a logged in user I want to be able to look up users in the database.
  * When I click on the search bar and begin typing text.
    * The search bar will display users by their username that matches the initial keystrokes entered.
      * So I can easily look up other users to view and interact with their profile page.

## Hashtags
### Add Hashtags
* As a logged in user I want to be able to add hashtags to my posts.
  * When I'm am creating a caption or updating the caption for my post at `/posts/<id>`
    * I can click add text with the `#` symbol in front of the text.
      * So there can be a theme amongst all users whom use related content
### Get Hashtags
* As a logged in user I want to be able to see all hashtags in the database.
  * When I search using the search bar:
    * I type in the word related to the hashtag using the `#` symbol at the start of the text.
      * So I can see other posts related to that hashtag's theme.