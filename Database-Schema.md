Schema

Users Table 

| column name     | datatype | details               |
|-----------------|----------|-----------------------|
| id              | integer  | not null, primary key |
| username        | string   | not null              |
| email           | string   | not null              |
| password_digest | string   | not null              |
| img_url         | string   |                       |
| created_at      | datetime |                       |
| updated_at      | datetime |                       |

* has_many events
* has_many hosted_events

Events Table 

| column      | datetype | details               |
|-------------|----------|-----------------------|
| id          | integer  | not null, primary key |
| created_at  | datetime |                       |
| updated_at  | datetime |                       |
| host_id     | integer  | not null, foreign key |
| address     | string   | not null              |
| time        | datetime | not null              |
| city        | string   | not null              |
| information | text     | not null              |

* belongs_to host, (host_id references users)
* has_many attendees, (through event memberships table)

Cities Table

| column       | datatype | details               |   |
|--------------|----------|-----------------------|---|
| id           | integer  | not null, primary key |   |
| date_created | datetime |                       |   |
| date_updated | datetime |                       |   |


Event Memberships Table 

| column   | datatype | details               |
|----------|----------|-----------------------|
| id       | integer  | primary key           |
| attendee_id  | integer  | not null, foreign key |
| event_id | integer  | not null, foreign key |

belongs_to attendee (users)
belongs_to event (events)
