# Backend Routes For Note

## HTML/ROOT

+ `GET /` `StaticPagesController#root`

## API

### `users`
+ `POST /api/users` - Posts a user to the database and logs them in on the backend. Returns a user to input to session.

### `session`
+ `POST /api/session` - Logs In User. Returns a user to input to session.
+ `DELETE /api/session` - Logs Out User. Resets session token and destroys session|session_token. Returns null user to session.

### `notebooks`
+ `GET /api/notebooks` - Returns all notebooks that are owned by a particular user.
+ `GET /api/notebooks/:id` - Returns a notebook with a particular id.
+ `POST /api/notebooks` - Posts a notebook to the database.
+ `PATCH /api/notebooks/:id` - Updates the name of a notebook.
+ `DELETE /api/notebooks/:id` - Removes a notebook from the database. Puts all associated notes into the trash.

### `notes`
+ `GET /api/notes` - Returns all notes that belong to a particular notebook.
+ `GET /api/notes/:id` - Retures a single note with a particular id.
+ `POST /api/notes` - Posts a note to the database.
+ `PATCH /api/notes/:id` - Updates the note. Title and body can change.
+ `DELETE /api/notes/:id` - Moves a note to the trash.

### `tags`
+ `GET /api/tags` - Returns all tags that belong to a particular user.
+ `POST /api/tags` - Creates and adds a tag to the database. Returns a tag for the state.
+ `PATCH /api/tags/:id` - Updates the name of the tag.
+ `DELETE /api/tags/:id` - Removes the tag from the database.

### `trash_notes`
+ `GET /api/trash_notes` - Returns all trash_notes that belong to a particular user.
+ `POST /api/trash_notes/` - Adds a note to the database. Removes note from notes table.
+ `DELETE /api/trash_notes/:id` - Removes a note from the trash. Adds note back the notes table.
+ `DELETE /api/trash_notes/` - Removes all notes in the table that belong to a particular user. //Not sure what to name this, non-restful.
