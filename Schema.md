
# `users`

|Column Name | Data Type  |  Details |
|---|---|---|
|id | integer  | not null, primary key  |
|username| string  | not null, indexed, unique  |
|email| string  | not null, indexed, unique |
|password_digest| string  | not null  |
|session_token| string  | not null, indexed, unique  |
|notifications| string  |   |
|messages| text  |   |
|channel_id| integer  | foreign_key  |
|created_at | datetime  | not null  |
|updated_at | datetime  | not null  |

 - index on username, unique: true
 - index on sesssion_token, unique: true
 - index on email, unique: true
 - channel_id references users

***



# `videos`

|Column Name   	| Data Type | Details  	|
|---	        |---	    |---	        |
|   id	        |   integer	|   not null, primary key	|
|   title	    |  string 	|   not null, indexed, unique |
|  description 	|  text 	|   not null 	|
|  length 	    |  integer 	|   not null 	|
|  video key 	|  string 	|   not null	|
|   category	|  string 	|   not null 	|
|   channel_id	|  integer 	|   not null, foreign_key	|
|   created_at	|  datetime |   not null	|
|   updated_at	|  datetime |   not null	|

-  index on title, unique: true
-  index on channel_id

 - channel_id references user
***

# `views (joins) `

|  Column Name 	|   Data Type	|  Details 	|
|---	        |---	    |---	|
|   id	        |  integer	|   not null, primary key	|
|   user_id	|  integer	|   not null foreign_key	|
|   video_id	|  integer	|   not null foreign_key	|
|   created_at	|  datetime |   not null	|
|   updated_at	|  datetime	|   not null	|

- index on user_id, video_id

- user_id refers to user
- video_id refers to video

# `video_likes (joins)`

|  Column Name 	|   Data Type	|  Details 	|
|---	        |---	    |---	|
|   id	        |  integer	|   not null, primary key	|
|   user_id	    |  integer	|   not null foreign_key	|
|   video_id	|  integer	|   not null foreign_key	|
|   created_at	|  datetime |   not null	|
|   updated_at	|  datetime	|   not null	|


-   index on [:user_id, :video_id] unique: true
-   index on :user_id

- user_id references user
- video_id references video
***


# `channels`

|  Column Name 	|   Data Type	|  Details 	|
|---	        |---	    |---	|
|   id	        |  integer	|   not null, primary key	|
|   title	    |  string	|   not null 	|
|   description	|  text	|   not null 	|
|   category	|  string	|   not null 	|
|   video_id	|  integer	|   not null, foreign_key	|
| subscriber_id |  integer	|   not null, foreign_key	|
|   created_at	|  datetime |   not null	|
|   updated_at	|  datetime	|   not null	|

- viewer_id is user_id
- index on [ :id, :video_id ] unique: true
- index on title, unique: true
- index on subscriber_id

- video_id references video
- subscriber_id references user

***


# `comments`

|  Column Name 	|   Data Type	|  Details 	|
|---	        |---	    |---	|
|   id	        |  integer	|   not null, primary key	|
|   body	    |  text	|   not null 	|
|   video_id	|  integer	|   not null, foreign_key	|
|   author_id   |  integer	|   not null, foreign_key	|
|   created_at	|  datetime |   not null	|
|   updated_at	|  datetime	|   not null	|

- author_id is user_id
- index on author_id
- index on video_id

- video_id references videos
- author_id references useres

***


# `comment_likes (joins)`

|  Column Name 	|   Data Type	|  Details 	|
|---	        |---	    |---	|
|   id	        |  integer	|   not null, primary key	|
|   user_id	    |  integer	|   not null, foreign_key 	|
|   liker_id	|  integer	|   not null, foreign_key	|
|   created_at	|  datetime |   not null	|
|   updated_at	|  datetime	|   not null	|

- liker_id is user
- index on [:user_id, :liker_id], unique: true
- index on :user_id
- index on :liker_id

- user_id references user
- liker_id references user
***


# `subscriptions`

|  Column Name 	|   Data Type	|  Details 	|
|---	        |---	    |---	|
|   id	        |  integer	|   not null, primary key	|
|   user_id	    |  integer	|   not null, foreign_key 	|
|   channel_id	|  integer	|   not null, foreign_key	|
|   created_at	|  datetime |   not null	|
|   updated_at	|  datetime	|   not null	|

- index on [:user_id, :channel_id], unique: true
- index on user_id
- index on channel_id

- channel_id references user
- user_id references user

***

# **BONUS...**



