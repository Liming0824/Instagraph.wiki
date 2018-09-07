## HTML 
* `GET /` `StaticPagesController#root`
## API Endpoints

### `users`
* `GET /api/users` -returns the user information of displayed chirps and for the User Search feature
* `POST /api/users` - sign up 
* `POST /api/users/:id` - single user info

### `session`
* `POST /api/users` -log in 
* `DELETE /api/session` -log out
 
### `posts` 
* `GET /api/posts` -return relevant posts(filtered by `data/params` )
* `GET /api/posts/:id` -returns post 
* `POST /api/posts` -create a new post
* `DELETE /api/posts/:id` -remove a post

### `likes`
* `POST /api/posts/:post_id/likes` -like a post 
* `DELETE /api/posts/:post_id/likes` -remove a post 

### `follows`
* `GET /api/users/:follower_id/follows` -return relevant follows(filtered by `data/params`)
* `POST /api/users/:followee_id/follows` -like a post 
* `DELETE /api/users/:followee_id/follows` -remove a post 

### `comments`
* `GET /api/posts/:post_id/comments` -review all comments for a post
* `POST /api/posts/:followee_id/comments` -like a post 
* `DELETE /api/posts/:followee_id/comments` -remove a post 

### `shares`
* `POST /api/posts/:post_id/shares` -share a post



