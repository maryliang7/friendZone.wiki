## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints
### **`users`**
* `GET /api/users` - returns user information for User Search
* `GET /api/users/:id` - returns a users profile page
* `POST /api/users` - sign up

### **`session`**
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### **`posts`**
* `GET /api/posts` - returns filtered posts 
* `GET /api/posts/:post_id` - views a single post
* `POST /api/posts` - create a new post
* `PATCH /api/posts/:post_id` - edit a post
* `DELETE /api/posts/:post_id` - delete a post

### **`comments`**
* `GET /api/comments` - returns filtered comments
* `POST /api/comments` - create a new comment
* `PATCH /api/comments/:comment_id` - edit a comment
* `DELETE /api/comments/:comment_id` - delete a comment

### **`likes`**
* `POST /api/posts/:post_id/likes` - like a post
* `DELETE /api/posts/:post_id/likes` - unlike a post
* `POST /api/comments/:comment_id/likes` - like a comment
* `DELETE /api/comments/:comment_id/likes` - unlike a comment
