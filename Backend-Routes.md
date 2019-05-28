Shown below are the **backend routes** user in the VinFlix web application.


### **HTML**
* `GET StaticPagesController#root`

### **API Endpoints**

#### `users`
* `POST /api/users/` - User creates new account
* `DELETE /api/users/:id` - User deletes account
* `PATCH /api/users/:id` - User edits login information

#### `session`
* `POST /api/session` - Signing in
* `DELETE /api/session` - Signing out

#### `videos`
* `GET /api/browse` - See the video index page
* `GET /api/browse/:video_id` - See an individual video
