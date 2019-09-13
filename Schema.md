**Database Schema**
------
### `users`
**Column Name** | **Data Type** | **Details**
--- | --- | ---
`id` | integer | not null, primary key
`username` | string | not null, unique
`email` | string | not null, unique
`password_digest` | string | not null
`session_token` | string | not null, unique
`default_notebook` | integer | 
`created_at` | datetime | not null
`updated_at` | datetime | not null

* index on `username`, unique: true
* index on `email`, unique: true
* index on `session_token`, unique: true
* default_notebook will be created on default and linked to user upon user create


------
### `notebooks`
**Column Name** | **Data Type** | **Details**
--- | --- | ---
`id` | integer | not null, primary key
`title` | string | not null
`user_id` | integer | not null, indexed
`created_at` | datetime | not null
`updated_at` | datetime | not null

* `user_id` references `users` table
* index on `user_id`
* index on `user_id`/`title`, joint uniqueness
* default_notebook (linked from users) cannot be deleted

------
### `notes`
**Column Name** | **Data Type** | **Details**
--- | --- | ---
`id` | integer | not null, primary key
`title` | string | not null
`body` | text | (maybe default = "")
`user_id` | integer | not null, indexed
`notebook_id` | integer | not null, indexed
`created_at` | datetime | not null
`updated_at` | datetime | not null

* `user_id` references `users` table
* index on `user_id`
* `notebook_id` references `notebooks` table
* index on `notebook_id`
* `notebook_id` defaults to first notebook by user
* index on `notebook_id`/`title`, joint uniqueness???

------
### `notebook_notes`
**Column Name** | **Data Type** | **Details**
--- | --- | ---
`id` | integer | not null, primary key
`notebook_id` | integer | not_null, indexed
`note_id` | integer | not_null, indexed
`created_at` | datetime | not null
`updated_at` | datetime | not null

* `note_id` references `notes` table
* index on `note_id`
* `notebook_id` references `notebooks` table
* index on `notebook_id`
* index on `note_id`/`notebook_id`, joint uniqueness

------
### `tags`
**Column Name** | **Data Type** | **Details**
--- | --- | ---
`id` | integer | not null, primary key
`title` | string | not null, unique
`user_id`??? | integer | not null, indexed
`created_at` | datetime | not null
`updated_at` | datetime | not null

* `user_id` references `users` table
* index on `user_id`
* index on `title`, unique: true
* index on `user_id`/`title`, joint uniqueness

------
### `note_tags`
**Column Name** | **Data Type** | **Details**
--- | --- | ---
`id` | integer | not null, primary key
`note_id` | integer | not null, indexed
`tag_id` | integer | not null, indexed
`created_at` | datetime | not null
`updated_at` | datetime | not null

* `note_id` references `notes` table
* index on `note_id`
* `tag_id` references `tags` table
* index on `tags_id`
* index on `note_id`/`tag_id`, joint uniqueness

------
### `note_shares`
**Column Name** | **Data Type** | **Details**
--- | --- | ---
`id` | integer | not null, primary key
`author_id` | integer | not null, indexed
`reader_id` | integer | not null, indexed

* `author_id` references `users` table
* index on `author_id`
* `reader_id` references `users` table
* index on `reader_id`
* index on `author_id`/`reader_id`, joint uniqueness

------
### `trash_notes`
**Column Name** | **Data Type** | **Details**
--- | --- | ---
`id` | integer | not null, primary key
`title` | string | not null
`body` | text | (maybe default = "")
`user_id` | integer | not null, indexed
`notebook_id` | integer | null???
`created_at` | datetime | not null
`updated_at` | datetime | not null

* `user_id` references `users` table
* index on `user_id`
* notes in trash lose reference to their notebooks

------
### `starred_notes`
**Column Name** | **Data Type** | **Details**
--- | --- | ---
`id` | integer | not null, primary key
`note_id` | integer | not null, indexed
`user_id` | integer | not null, indexed

* `user_id` references `users` table
* index on `user_id`
* `note_id` references `notes` table
* index on `note_id`
* index on `user_id`/`note_id`, joint uniqueness