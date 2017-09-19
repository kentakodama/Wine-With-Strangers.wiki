# Routes

## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
+ `POST /api/users` - sign up

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `cities`
+ `GET /api/cities` - returns relevant cities (filtered by `data`/`params`)
+ `GET /api/cities/:id` - returns city

`NB: all events and their information will be fetched from the database when the cities show page is requested in order to avoid requesting data to the server multiple times.`

### `events`
+ `GET /api/events/:id` - returns event
+ `POST /api/events` - creates an event
+ `PATCH /api/events/:id` - edit an event
+ `DELETE /api/events/:id` - remove a event

### `rsvps`
+ `POST /api/rsvp` - rsvp to an event
+ `DELETE /api/rsvp` - cancel event attendance


---

## Frontend Routes
+ `/login`
+ `/signup`
+ `/cities` - list of cities
+ `/cities/:cityId/events` - shows events for a particular city
+ `/users/:userId` - user dashboard
+ `/users/:userId` - user's hosted events
+ `/cities/:cityId/events/new` - create a event(when in a particular city)
+ `/events/:eventId` - event show
+ `/events/:eventId/edit` - update an event
