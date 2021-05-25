# Postgres Database Schema
## `users`
users
column name	data type	details
id	integer	not null, primary key
email	string	not null, indexed, unique
username	string	not null, limit: 16
username_id	integer	not null
password_digest	string	not null
session_token	string	not null, indexed, unique
avatar_url	string	default
created_at	datetime	not null
updated_at	datetime	not null