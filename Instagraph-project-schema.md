### users
| column name | datatype| description |
|:------|:-----|:-----|
|  id   | int | null: false; unique: true; presence: true|
|user_url| string | null: false; unique: true; presence: true|
|username| string | null: false; unique: true; presence: true|
|session_token| string | null: false; |
|password_digest| string | null: false; |
+ add timestamps
+ index on username, session_token
### posts 
| column name | datatype| description |
|:------|:-----|:-----|
| id | int | null: false; unique: true; presence: true|
|user_id | int | null: false |
| body | string | |
+ add timestamps
+ index on user_id

### post_imgs 
| column name | datatype| description |
|:------|:-----|:-----|
| id | int | null: false; unique: true; presence: true|
| post_id | int | null: false |
| img_url | string | null: false |
+ add timestamps

### follows 
| column name | datatype| description |
|:------|:-----|:-----|
| id | int | null: false; unique: true; presence: true| 
|follower_id | int | null: false| 
|followee_id | int | null: false |
+ index on [ follower_id, followee_id ]; unique: true
+ add timestamps
### likes 
| column name | datatype| description |
|:------|:-----|:-----|
| id | int | null: false; uniq: true; presence: true| 
| post_id | int | null: false |
| liker_id | int | null: false |
+ add timestamps
+ index on [ post_id, liker_id ]; unique: true
### comments
| column name | datatype| description |
|:------|:-----|:-----|
| id | int | null: false; uniq: true; presence: true| 
| body | text/string | null: false |
| post_id | int | null: false | |
| author_id | int | null: false | |
| parent_comment_id | int | |
+ add timestamps
### shares 
| column name | datatype| description |
|:------|:-----|:-----|
| id | int | null: false; uniq: true; presence: true| 
| user_id | int | null: false|
| receiver_id | int | null: false |
| post_id | int | null: false |
| body_messages | text/string | |
+ add timestamps