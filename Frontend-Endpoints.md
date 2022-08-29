## Home
GET `/` - Home page/following feed.

## Users
* GET `/login` - Display user login form.
* POST `/login` - Login user.
* GET `/signup` - Display sign-up form.
* POST `/signup` - Sign-up.
* GET `/users/<user_id>` - User profile
* GET `/me` - Get my details
* GET `/me/edit` - Display user edit form
* PUT `/me/edit` - Update user details
* POST `/me/posts` - Get my posts
* GET `/me/following` - Get users I am following
* GET `/me/followers` - Get users following me

## Post (Images)
* GET `/posts` - Feed page displaying followings' posts
* GET `/posts/<post_id>` - Get post detail for a user's post.
* GET `/posts/<post_id>/edit` - Get the post edit-form.
* PUT `/posts/<post_id>` - Update a post.
* POST `/posts` - Create a post.
* DELETE `/posts/<post_id>` - Delete a post.

## Comments
* GET `/posts/<post_id>/comments` - Get all the comments of a post by post_id.
* GET `/comments/<comment_id>/edit` - Get the edit comment form.
* POST `/comments` - Create a comment.
* PUT `/comments/<comment_id>` - Update a comment.
* DELETE `/comments/<comment_id>` - Delete a comment.

## Likes
* GET `/posts/<post_id>/likes` - Get all likes of a post.
* POST `/posts/<post_id>/likes` - Like a post.
* DELETE `/posts/<post_id>/likes/<like_id>` - Unlike a post.

## Follow
* GET `/users/<user_id>/followers` - Get all followers of a users
* GET `/users/<user_id>/following` - Get all following of a user
* POST `/users/<user_id>/followers` - Follow a user
* DELETE `/users/<user_id>/followers` - Unfollow a user