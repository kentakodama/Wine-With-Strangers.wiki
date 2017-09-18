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


Event Memberships Table 

| column   | datatype | details               |
|----------|----------|-----------------------|
| id       | integer  | primary key           |
| user_id  | integer  | not null, foreign key |
| event_id | integer  | not null, foreign key |