# Database Schema

## users

| column name  | data type| details  |
|---|---|---|
|  id |  integer |not null, primary key|
|  email|  string | not null, indexed, unique |
|  username | string ||
|  fname | string ||
|  lname | string ||
|  description | string ||
|  location | string ||
|  user_image | ||
|  password_digest | string  |  not null |
|  session_token | string  |  not null, indexed, unique |
| created_at | datetime |  not null |
| updated_at |   datetime |  not null |

* index on `email`, unique: true
* index on `session_token`, unique: true

## pins


|  column name |  data type  |details|
|---|---|---|
|  id | integer  | not null, primary key  |
| title  |  string | not null  |
| body  | string  | not null  |
| pin_image  |   |   |
| board_id  |  integer | |
|  user_id |  integer | not null, indexed, foreign key  |
| created_at | datetime |  not null |
| updated_at |   datetime |  not null |

* `user_id` references users
* index on `user_id`

## boards

|  column name | data type  |  details |
|---|---|---|
|  id	 | integer	  |  not null, primary key |
|  name |  string	 | not null  |
|  body |  string | |
| visibility  |  boolean | |
| category  |  string | |
|  user_id | integer  |  not null, indexed, foreign key |
| created_at | datetime |  not null |
| updated_at |   datetime |  not null |

* `user_id` references users
* index on `user_id`


## likes

|column name|data type|details|
|---|---|---|
| id  |  integer | not null, primary key  |
| likeable_id |  integer |  not null, indexed, foreign key |
| likeable_type  |  string | not null, indexed|
| created_at | datetime |  not null |
| updated_at |   datetime |  not null |

* `likeable_id` and `likeable_type` are polymorphic association
* index on `likeable_id, likeable_type`, unique: true

## comments

|column name|data type|details|
|---|---|---|
| id  |  integer | not null, primary key  |
| commentable_id |  integer | not null, indexed, foreign key  |
| commentable_type |  string | not null, indexed  |
| body  |  string | not null  |
| created_at | datetime |  not null|
| updated_at |   datetime |  not null|


* `commentable_id` and `commentable_type` are polymorphic association
* index on `commentable_id, commentable_type`, unique: true

## follows

|column name|data type|details|
|---|---|---|
| id  |  integer | not null, primary key  |
| follower_id  |  integer |indexed, foreign key |
| following_id  |  integer |indexed, foreign key |

* `follower_id,following_id` references users
* index on `follower_id,following_id`

## savePin
|column name|data type|details|
|---|---|---|
| id  |  integer | not null, primary key  |
| board_id  |  integer |not null, indexed, foreign key |
* `board_id` references boards
* index on `board_id`