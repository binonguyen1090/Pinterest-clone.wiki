# Backend Routes

## HTML
* `GET / StaticPagesController#root`
## API Endpoints
### **users**
* `GET /api/users/:id` - returns the user's information
* `POST /api/users` - sign up
### **session**
* `POST /api/session` - log in
* `DELETE /api/session` - log out
### **pins**
* `GET /api/pins` - returns relevant pins (filtered by data/params)
* `GET /api/pins/:id` - returns pin
* `POST /api/pins` - creates a pin
* `PATCH /api/pins/:id` - edit a pin
* `DELETE /api/pin/:id` - remove a pin
### **boards**
* `GET /api/boards` - returns relevant board (filtered by data/params)
* `GET /api/boards/:id` - returns board
* `POST /api/boards` - creates a board
* `PATCH /api/boards/:id` - edit a board
* `DELETE /api/boards/:id` - remove a board
### **comments**
* `GET /api/pins/comments` - returns relevant comments (filtered by data/params)
* `GET /api/pins/pin_id/comments/:id` - returns comment
* `POST /api/pins/comments` - creates a comment
* `PATCH /api/pins/:pin_id/comments/:id` - edit a comment
* `DELETE /api/pins/:pin_id/comments/:id` - remove a comment
### **likes**
* `POST /api/comments/:comment_id/likes` - like a comment
* `DELETE /api/comments/:comment_id/likes` - unlike a comment
### **follows**
* `POST /api/follows` - follow a user
* `DELETE /api/follows/:id` - unfollow a user