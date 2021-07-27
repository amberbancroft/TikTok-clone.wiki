Users

| column name | data type | details |
|-------------|-----------|---------|
| id | integer | not null, primary key |
| display_name | varchar | not null, unique |
| profile_url | varchar | nullable |
| bio | varchar | nullable |
| email | varchar |not null, unique |
| password | hashedPassword |not null, binary string |

Videos

| column name | data type | details |
|-------------|-----------|---------|
| id | integer | not null, primary key |
| video_url | varchar | not null |
| description | varchar | nullable |
| poster_Id | integer | not null, unique |
| created_at | timestamp | not null |
| updated_at | timestamp | not null |

* poster_Id references users table

Comments

| column name | data type | details |
|-------------|-----------|---------|
| id | integer| not null, primary key |
| content | varchar | not null |
| poster_Id | integer | not null, unique |
| video_Id | integer | not null, unique |
| created_at | timestamp | not null |
| updated_at | timestamp | not null |

* poster_Id references users table
* video_Id references videos table