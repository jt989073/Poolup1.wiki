```## `users`

| column name  | data type | details                   |
|--------------|-----------|---------------------------|
| id           | int       | primary key, increment    |
| username     | varchar   | not null                  |
| email        | varchar   | not null, unique          |
| password     | varchar   | not null                  |
| createdAt    | timestamp |                           |
| updatedAt    | timestamp |                           |


##  `events`

| Column Name | Data type | details                          |
|-------------|-----------|----------------------------------|
| id          | integer   | primary key, increment, not null |
| ownerId     | integer   | not null                         |
| poolHallId  | integer   | not null                         |
| name        | varchar   | not null                         |
| date        | datetime  | not null                         |
| playerAmount| integer   | foreign key                      |
| createdAt   | timestamp |                     	     |
| updatedAt   | timestamp |                                  |


##  `RSVP`
| column name    | data type | details                          |
|----------------|-----------|----------------------------------|
| id             | integer   | primary key, increment, not null |
| event_id       | integer   | foreign key                      |
| user_id        | integer   | foreign key                      |
| createdAt      | timestamp |                     		|
| updatedAt      | timestamp |                         		|
* `eventId` references `events` table
* `userId` references `users` table


##  `poolHalls`
| Column Name | Data type | details                          |
|-------------|-----------|----------------------------------|
| id          | integer   | primary key, increment	     |
| name        | varchar   | not null                         |
| address     | varchar   | not null                         |
| city        | varchar   | not null                         |
| state       | varchar   | not null                         |
| createdAt   | timestamp |                      	     |
| updatedAt   | timestamp |                     	     |

##  `groups`
| Column Name | Data type | details                          |
|-------------|-----------|----------------------------------|
| id          | integer   | primary key, increment	     |
| type        | varchar   | not null                         |
| createdAt   | timestamp |                      	     |
| updatedAt   | timestamp |                     	     |```