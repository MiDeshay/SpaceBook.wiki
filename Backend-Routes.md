## HTML
* `GET /StaticPagesController#root` - splash page

## API Endpoints
### `users`
* `POST /api/users` - creates a new user
* `DELETE /api/users/:id` - deletes a user
* `PATCH /api/users/:id` - edits a user
* `GET /api/users/:id` - returns a specific user
* `GET /api/users` - returns all users

### `session`
* `POST /api/session` - logs in 
* `DELETE /api/session` - logs out 


### `friends`
* `POST /api/friends` - adds a friend to user's friends
* `GET /api/friends` - returns all the friends of the a user
* `GET /api/friends/:id` - returns a specific friend of a user
* `DELETE /api/friends/:id` - deletes a specific friend from the user's friend 

### `posts`
* `POST /api/posts` - adds a new post to a user's profile 
* `GET /api/posts` - returns all of a user's posts
* `GET /api/posts/:id` - returns a specific post of a user 
* `PATCH /api/posts/:id` - edits a post on user's profile 
* `DELETE /api/posts/:id` - deletes a specific post from a user's profile 

### `comments`
* `POST /api/comments` - adds a new comment to a post
* `GET /api/comments` - returns all comments of a post
* `GET /api/comments/:id` - returns a specific comment of a post
* `PATCH /api/comments/:id` - edits a comment of a post
* `DELETE /api/comments/:id` - deletes a comment of a post

### `likes`
* `POST /api/likes` - adds a new like to a post or comment
* `GET /api/likes` - returns all likes of a post or comment
* `DELETE /api/likes/:id` - deletes a like of a post or comment

### `friend requests`
* `POST /api/friend_request` - creates a new friend request 
* `GET /api/friend_request` - returns all friend requests of a user
* `GET /api/friend_request/:id` - returns a specific friend request of a user
* `DELETE /api/friend_request/:id` - deletes a friend request


