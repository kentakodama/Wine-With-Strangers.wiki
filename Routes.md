# Routes

## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
+ `POST /api/users` - sign up

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `city`
+ `GET /api/cities` - returns relevant cities (filtered by `data`/`params`)
+ `GET /api/city/:id` - returns city

### `event`
+ `GET /api/event` - returns relevant events (filtered by `data`/`params`)
+ `GET /api/event/:id` - returns event
+ `POST /api/event` - creates an event
+ `PATCH /api/event/:id` - edit an event
+ `DELETE /api/event/:id` - remove a event

### `rsvp`
+ `POST /api/rsvp` - rsvp to an event
+ `DELETE /api/rsvp` - cancel event attendance

Note: likes does not include a `GET` route because we will have these routes render the `api/chirps/show.json.jbuilder` view. See [Sample State](sample-state).

---

## Frontend Routes
+ `/login`
+ `/signup`
+ `/cities` - list of cities
+ `/city/:cityId/events` - shows events for a particular city
+ `/users/:userId` - user dashboard
+ `/users/:userId/event/eventId` - user's hosted events
+ `/event/new` - create a event
+ `/event/:eventId` - event show
+ `/event/:eventId/edit` - update a chirp
