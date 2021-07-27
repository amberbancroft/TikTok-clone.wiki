Users

| column name | data type | details |
|-------------|-----------|---------|
|id|integer|not null, primary key|
|display_name| varchar|not null, unique|
|profile_url| text|nullable|
|bio| text|nullable|
|email|varchar|not null, unique|
|password|hashedPassword|not null, binary string|
|created_at|timestamp|not null|
|updated_at|timestamp|not null|

Videos

| column name | data type | details |
|-------------|-----------|---------|
| id | integer|not null, primary key|
|video_url| text|not null,unique|
|description| text|not null,unique|
|poster_Id|integer|not null, unique|
|created_at|timestamp|not null|
|updated_at|timestamp|not null|

* poster_Id references users table

Comments

| column name | data type | details |
|-------------|-----------|---------|
| id | integer|not null, primary key|
|content| text |not null|
|poster_Id|integer|not null, unique|
|video_Id|integer|not null, unique|
|created_at|timestamp|not null|
|updated_at|timestamp|not null|

* poster_Id references users table
* video_Id references videos table