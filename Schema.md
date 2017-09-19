Schema

Users Table

| column name     | datatype | details                   |
|-----------------|----------|-------------------------- |
| id              | integer  | not null, unique, indexed |
| username        | string   | not null, unique, indexed |
| email           | string   | not null, unique, indexed |
| password_digest | string   | not null                  |
| session_token   | string   | not null, unique, indexed |
| img_url         | string   |                           |
| created_at      | datetime | not null                  |
| updated_at      | datetime | not null                  |

*
* has_many events
* has_many hosted_events

Events Table

| column      | datetype | details                                |
|-------------|----------|----------------------------------------|
| id          | integer  | not null, unique, indexed              |
| name        |  string  | not null                               |
| host_id     | integer  | not null, unique, indexed, foreign key |
| address     | string   | not null                               |
| time        | datetime | not null                               |
| city_id     | integer  | not null, unique, indexed              |
| information | text     | not null                               |
| occurred    | boolean  | not null                               |
| created_at  | datetime | not null                               |
| updated_at  | datetime | not null                               |

* belongs_to host, (host_id references users)
* has_many attendees, (through event memberships table)
* has_many events

Cities Table

| column       | datatype | details                                |
|--------------|----------|----------------------------------------|
| id           | integer  | not null, primary key, unique, indexed |
| name         | string   | not null, primary key                  |
| date_created | datetime | not null                               |
| date_updated | datetime | not null                               |

has_many events

RSVP Table (joins table)

| column       | datatype | details                                |
|--------------|----------|----------------------------------------|
| id           | integer  | not null, primary key, unique, indexed |
| attendee_id  | integer  | not null, foreign key, unique, indexed |
| event_id     | integer  | not null, foreign key, unique, indexed |

belongs_to attendee (users)
belongs_to event (events)
