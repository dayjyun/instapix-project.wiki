# InstaPix


## API Documentation

## All endpoints that require authentication

All endpoints that require a current user to be logged in.

* Request: endpoints that require authentication
* Error Response: Require authentication
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Authentication required",
      "statusCode": 401
    }
    ```

## All endpoints that require proper authorization

All endpoints that require authentication and the current user does not have the
correct role(s) or permission(s).

* Request: endpoints that require proper authorization
* Error Response: Require proper authorization
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Forbidden",
      "statusCode": 403
    }
    ```

## Get the Current User

Returns the information about the current user that is logged in.

* Require Authentication: true
* Request
  * Method: GET
  * URL: '/api/users/me'
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
   {
  "bio": "This is about me",
  "email": "demo@aa.io",
  "first_name": "Demo",
  "id": 1,
  "last_name": "Lition",
  "num_followers": 3,
  "num_following": 3,
  "num_posts": 2,
   },
   "Posts": [
	   {
	  "caption": "my first instapix post! #tbh",
      "created_at": "Mon, 12 Sep 2022 20:01:11 GMT",
      "id": 1,
      "num_comments": 1,
      "num_likes": 1,
      "post_url": "",
      "updated_at": "Mon, 12 Sep 2022 20:01:11 GMT",
      "user_id": 1
    },
   ] 
    ```

## Log In a User

Logs in a current user with valid credentials and returns the current user's
information.

* Require Authentication: false
* Request
  * Method: POST
  * URL: '/api/auth/login'
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "email": "john.smith@gmail.com",
      "password": "secret password"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "firstName": "John",
      "lastName": "Smith",
      "email": "john.smith@gmail.com",
      "token": "",
      "username": "johnSmith",
      "num_followers": 1,
      "num_following": 1,
      "num_posts": 1,
      "profile_image": ""
      "posts": []
    }
    ```

* Error Response: Invalid credentials
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Invalid credentials",
      "statusCode": 401
    }
    ```

* Error response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": {
        "email": "Email is required",
        "password": "Password is required"
      }
    }
    ```

## Sign Up a User

Creates a new user, logs them in as the current user, and returns the current
user's information.

* Require Authentication: false
* Request
  * Method: POST
  * URL: '/api/auth/signup'
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "firstName": "John",
      "lastName": "Smith",
      "username": "johnSmith",
      "email": "john.smith@gmail.com",
      "password": "secret password",
      "profile_image": "",
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "firstName": "John",
      "lastName": "Smith",
      "username": "johnSmith",
      "email": "john.smith@gmail.com",
      "profile_image": "",
      "token": ""
    }
    ```

* Error response: User already exists with the specified email
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "User already exists",
      "statusCode": 403,
      "errors": {
        "email": "User with that email already exists"
      }
    }
    ```

* Error response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": {
        "email": "Invalid email",
        "firstName": "First Name is required",
        "lastName": "Last Name is required"
      }
    }
    ```

## Get all Posts (Feed and Explore Page)

Returns all posts

* Require Authentication: True
* Request
  * Method: GET
  * URL: '/api/posts'
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Posts":[
        {
          "id": 1,
          "user_id": 1,
          "caption": "123 Disney Lane",
          "image_url": "San Francisco",
          "num_likes": 1,
          "num_comments": 1,
          "post_url": "",
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36"
        },
        "User": [
	        {
		     "id": 1,
	        "profile_image": "",
	        "username": "johnSmith"
		     }
		   ],
      "Likes" : [
          {
		    "user_id" : 1,
		    "post_id" : 1 
           }
        ],
      "Comments" : [
	      {
	           "user_id": 1,
	           "caption": 1
          }
       ],
    }
    ```

## Get Post by Id

Returns post based on post ID.

* Require Authentication: True
* Request
  * Method: GET
  * URL: '/api/posts/<post_id>'
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Posts":[
        {
          "id": 1,
          "user_id": 1,
          "caption": "123 Disney Lane",
          "image_url": "San Francisco",
          "num_likes": 1,
          "num_comments": 1,
          "post_url": "",
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36"
        },
        "User": [
	        {
		     "id": 1,
	        "profile_image": "",
	        "username": "johnSmith"
		     }
		   ],
      "Likes" : [
          {
		    "user_id" : 1,
		    "post_id" : 1 
           }
        ],
      "Comments" : [
	      {
	           "user_id": 1,
	           "caption": 1
          }
       ],
    }
    ```
-   Error response: Couldn't find a post with the specified id
    -   Status Code: 404
    -   Headers:
        -   Content-Type: application/json
    -   Body:
        {
          "message": "Post couldn't be found",
          "statusCode": 404
        }

## Get all Comments on a Post

Returns all comments on a specific post by id

* Require Authentication: True
* Request
  * Method: GET
  * URL: '/api/posts/<int:post_id>/comments'
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Comments":[
        {
          "id": 1,
          "user_id": 1,
          "post_id": 4,
          "body": "That was so cool man",
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36"
          "user": {
               "id": 1,
               "username": "bobbie",
               "email": "bobbie@gmail.com",
               "first_name": "bobbie",
               "last_name": "brown",
               "profile_image": "This url",
               "bio": "About bobbie",
          }
        }
    }
    ```

## Get details of a Comment by id

Returns a single comment by id

 * Require Authentication: True
 * Request
 * Method: GET
 * URL: '/api/comments/<int:comment_id>'
 * Body: none

 * Successful Response
 * Status Code: 200
 * Headers:
    * Content-Type: application/json
 * Body:

    ```json
    {
      "id": 1,
      "user_id": 1,
      "post_id": 4,
      "body": "That was so cool man",
      "createdAt": "2021-11-19 20:39:36",
      "updatedAt": "2021-11-19 20:39:36"
      "user": {
          "id": 1,
          "username": "bobbie",
          "email": "bobbie@gmail.com",
          "first_name": "bobbie",
          "last_name": "brown",
          "profile_image": "This url",
          "bio": "About bobbie",
      },
      "posts", {
	      "caption": "went to the local cafe for a coffee. Yum! #omg",
        "created_at": "Mon, 12 Sep 2022 20:01:11 GMT",
        "id": 2,
        "num_comments": 3,
        "num_likes": 3,
        "post_url": "",
        "updated_at": "Mon, 12 Sep 2022 20:01:11 GMT",
        "user_id": 2
		}
    }
    ```
## Edit A Comment
Updates and returns an existing comment.

 * Require Authentication: True
 * Request
	 * Method: PUT
	 * URL: /api/comments/<int:comment_id>
	 * Headers: 
		 * Content-Type: application/json
	* Body:  {
		 "body": "edit",
	}

  * Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:  {
	  "id": 1,
      "user_id" : 1,
      "body": "edit",
      "createdAt": "2021-11-19 20:39:36"
	}
-   Error response: Couldn't find a Post with the specified id    
-   Status Code: 404        
    -   Headers:
        -   Content-Type: application/json
    -   Body:
		        {
		          "message": "Post couldn't be found",
		          "statusCode": 404
		        }
-   Error response: Unnauthorized
-   Status Code: 403        
    -   Headers:
        -   Content-Type: application/json
    -   Body:
		        {
		          "message": "Not authorized",
		          "statusCode": 403
		        }
	
## Get details of a Post from an id

Returns the details of a post specified by its id.

* Require Authentication: True
* Request
  * Method: GET
  * URL: '/api/posts/<post_id>'
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Posts":
        {
          "id": 1,
          "user_id": 1,
          "caption": "123 Disney Lane",
          "image_url": "San Francisco",
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36"
        }
      ,
      "Comments": [
	      "id": 1,
	      "user_id" : 1,
	      "body": "test",
	      "createdAt": "2021-11-19 20:39:36"
      ],
      "Likes" : [
		    "user_id" : 1
			"post_id" : 1 
			]
    }
    ```

* Error response: Couldn't find a Post with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Post couldn't be found",
      "statusCode": 404
    }
    ```

## Create a Post

Creates and returns a new Post

* Require Authentication: true
* Request
  * Method: POST
  * URL: '/api/posts'
  * Headers:
    * Content-Type: application/json
  * Body:


    ```json
        {
          "caption": "123 Disney Lane",
          "image_url": "San Francisco"
        }
      
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
        {
          "id": 1,
          "user_id": 1,
          "caption": "123 Disney Lane",
          "image_url": "San Francisco",
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36"
        }
    
    ```

* Error Response: Body validation error
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation Error",
      "statusCode": 400,
      "errors": {
         "caption": "Caption is required",
         "image_url": "Content is required"
      }
    }
    ```

## Edit a Post

Updates the caption only and returns an updated Post.

* Require Authentication: true
* Require proper authorization: Post must belong to the current user
* Request
  * Method: PUT
  * URL: '/posts/<postId>'
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
        {
          "caption": "#springbreak",
        }
     
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

      ```json
        {
          "id": 1,
          "user_id": 1,
          "caption": "#springbreak",
          "image_url": "www.image.com",
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36"
        }
    
    ```

* Error Response: Body validation error
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

  ```json
    {
      "message": "Validation Error",
      "statusCode": 400,
      "errors": {
         "caption": "Caption is required",
      }
    }
    ```

* Error response: Couldn't find a Post with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Post couldn't be found",
      "statusCode": 404
    }
    ```

## Delete a Post

Deletes an existing post.

* Require Authentication: true
* Require proper authorization: Post must belong to the current user
* Request
  * Method: DELETE
  * URL: '/api/posts/<post_id>'
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successfully deleted",
      "statusCode": 200
    }
    ```

* Error response: Couldn't find a Post with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Post couldn't be found",
      "statusCode": 404
    }
    ```


## Create a Comment for a Post based on the Post's id

Create and return a new Comment for a Post specified by id.

* Require Authentication: true
* Request
  * Method: POST
  * URL: '/api/posts/<post_id>/comment'
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "comment": "Wow! Cool instapix!"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "post_id": 1,
      "user_id": 2,
      "body": "Wow! Cool instapix!",
      "createdAt": "2021-11-19 20:39:36",
      "updatedAt": "2021-11-19 20:39:36"
    }
    ```

* Error Response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": {
	      "body": "Body comment is required",
      }
    }
    ```

* Error response: Couldn't find a post with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Post couldn't be found",
      "statusCode": 404
    }
    ```

## Get all Comments on a post

Returns all comments in a post.

* Require Authentication: true
* Require proper authorization: Comment must belong to the current user
* Request
  * Method: GET
  * URL: '/api/posts/<posts_id>/comments'
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
  "Comments": [
    {
      "body": "super cool post!",
      "createdAt": "Mon, 12 Sep 2022 20:01:11 GMT",
      "id": 1,
      "post_id": 1,
      "updatedAt": "Mon, 12 Sep 2022 20:01:11 GMT",
      "user": {
        "bio": "This is about me",
        "email": "marnie@aa.io",
        "first_name": "Marnie",
        "id": 2,
        "last_name": "Last",
        "num_followers": 3,
        "num_following": 2,
        "num_posts": 4,
        "posts": [
          {
            "caption": "went to the local cafe for a coffee. Yum! #omg",
            "created_at": "Mon, 12 Sep 2022 20:01:11 GMT",
            "id": 2,
            "num_comments": 3,
            "num_likes": 3,
            "post_url": "",
            "updated_at": "Mon, 12 Sep 2022 20:01:11 GMT",
            "user_id": 2
          },
         ]
        }
       }
	  ]
	}
    ```

## Edit a Comment

Update and return an existing comment.

* Require Authentication: true
* Require proper authorization: Comment must belong to the current user
* Request
  * Method: PUT
  * URL: '/api/comments/<comment_id>'
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "comment": "Still a cool instapix!",
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "post_id": 1,
      "user_id": 2,
      "body": "Wow! Cool instapix!",
      "createdAt": "2021-11-19 20:39:36",
      "updatedAt": "2021-11-19 20:39:36"
    }
    ```

* Error Response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": {
        "body": "Body comment is required",
      }
    }
    ```

* Error response: Couldn't find a Comment with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Comment couldn't be found",
      "statusCode": 404
    }
    ```

## Delete a Comment

Delete an existing comment.

* Require Authentication: true
* Require proper authorization: Comment must belong to the current user
* Request
  * Method: DELETE
  * URL: '/api/comments/<comment_id>'
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successfully deleted",
      "statusCode": 200
    }
    ```

* Error response: Couldn't find a Comment with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Comment couldn't be found",
      "statusCode": 404
    }
    ```
   
## Get all Likes 

Return all the likes of a post
* Require Authentication: true
* Request
  * Method: GET
  * URL: '/api/likes'
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Likes": [
        {
          "id": 1,
          "user_id": 1,
          "post_id": 1
        }
      ]
    }
    ```

## Get all Likes of a Post by Post id

Return all the likes of a post
* Require Authentication: true
* Request
  * Method: GET
  * URL: '/api/posts/<post_id>/likes'
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Likes": [
        {
          "id": 1,
          "user_id": 1,
          "post_id": 1
        }
      ]
    }
    ```


## Like a post based on the post's id

Like (Create) and return a post from a post specified by id.

* Require Authentication: true
* Request
  * Method: POST
  * URL: '/api/posts/<post_id>/likes'
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Likes": [
        {
          "id": 1,
          "user_id": 1,
          "post_id": 1
        }
      ]
    }
    ```

* Error response: Couldn't find a Post with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Post couldn't be found",
      "statusCode": 404
    }
    ```


## Delete a Like (unlike)

Delete an existing like

* Require Authentication: true
* Require proper authorization: Like must belong to the current 'Like' on the post
* Request
  * Method: DELETE
  * URL: '/api/posts/:<post_id>'
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successfully unliked",
      "statusCode": 200
    }
    ```
-   Error Response: Body validation error
    -   Status Code: 404
        
    -   Headers:
        
        -   Content-Type: application/json
    -   Body:
        
        {
	          "message": "Validation Error",
	          "statusCode": 404,
	          "errors": {
	          "message": "Like doesn't exist",
        }
* Error response: Couldn't find a Post with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Post couldn't be found",
      "statusCode": 404
    }
    ```


## Get all accounts that follow the user

Gets all the followers for the user

* Require Authentication: true
* Request
  * Method: GET
  * URL: '/api/follows/users/<user_id>'/followers
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Followers": [
        {  
          "user_id": 1,
          "follower_id": 1,
          "Users": {
	        "id": 1,
	        "username": "skimby"
           }
        }
      ]
    }
    ```

## Get all of the User's Followed accounts ***

Gets all accounts the user is following

* Require Authentication: true
* Request
  * Method: GET
  * URL: '/api/follows/users/<user_id>/followId'
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Following": [
        {
          "user_id": 1,
          "follower_id": 1,
          "Users": {
	        "id": 1,
	        "username": "skimby"
           }
        }
      ]
    }
    ```





## Follow a User (Post)

Follow (POST) a user by user id. 

* Require Authentication: true
* Request
  * Method: POST
  * URL: '/api/follows/users/<user_id>/post'
  * Body: none

    ```json
        {
          "user_id": 1,
          "follower_id": 1
        }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "user_id": 2,
      "follower_id": 1,
      "createdAt": "2021-11-19 20:39:36",
      "updatedAt": "2021-11-19 20:39:36"
    }
    ```

* Error response: Couldn't find a User with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "User couldn't be found",
      "statusCode": 404
    }
    ```


## Unfollow a user (Delete)

Delete a follow

* Require Authentication: true
* Require proper authorization: User must already be following the other user
* Request
  * Method: DELETE
  * URL: '/api/follows/users/<user_id>/delete'
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successfully unfollowed",
      "statusCode": 200
    }
    ```

* Error response: Couldn't find a User with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "User couldn't be found",
      "statusCode": 404
    }
    ```
## Get all hashtags ***

Gets all hashtags

* Require Authentication: true
* Request
  * Method: GET
  * URL: '/api/hashtags'
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Following": [
        {
          "user_id": 1,
          "follower_id": 1,
          "Users": {
	        "id": 1,
	        "hashtag_value": "tbh"
           }
        }
      ]
    }
    ```

## Get all hashtags of a post

Gets all hashtags of a post 

* Require Authentication: true
* Request
  * Method: GET
  * URL: '/api/posts/<post_id>/hashtags'
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Hashtags": [
          {
          "id": 1,
          "hashtag_value": '#tbt"
          }
      ]
    }
    ```

## Create a hashtag

Create a hashtag for a post

* Require Authentication: true
* Request
  * Method: POST
  * URL: '/api/posts/<post_id>/hashtags/new'
  * Body: {
		"hashtag": "tbh",
	}

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Hashtags": [
          {
          "id": 1,
          "hashtag_value": '#tbt"
          }
      ]
    }
    `