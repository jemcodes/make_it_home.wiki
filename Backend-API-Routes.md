## Rooms

A logged-in user should be able to do the following:

* See a list of all rooms: GET/api/rooms

* See a single room at a time: GET/api/room/:id

* Submit a form to create a new room: POST/api/rooms

* Submit a form to update an existing room: PUT/api/room/:id

* Delete a single room: DELETE/api/room/:id

## Tasks

A logged-in user should be able to do the following:

* See a list of all tasks for a single room: GET/api/rooms/:id/tasks

* Submit a form to create a new task: POST/api/rooms/:id/tasks

* Submit a form to update an existing task: PUT/api/rooms/:id/tasks/:id

* Delete a single task: DELETE/api/rooms/:id/tasks/:id