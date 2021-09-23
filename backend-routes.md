##  Backend Routes

## HTML
- `GET /` `StaticPagesController#root`
<br/>
<br/>

## API Endpoints
### **`users`**
- `GET /api/users` - returns the user information of displayed chirps and for the User Search Feature
- `POST /api/users` - Sign up


### **`session`**
- `POST /api/session` - Log In
- `DELETE /api/session` - Log Out


### **`Notes`**
- `GET /api/notes` - returns relevant notes (filtered by `data`/`params`)
- `GET /api/notes/:id` - returns a note
- `POST /api/notes` - creates a note
- `PATCH /api/notes/:id` - edit a note
- `DELETE /api/notes/:id` - remove a note


###  **`notebooks`**
- `GET /api/notebooks` - returns all of notebooks(filtered by `data`/`params`)
- `POST /api/notebooks/` - creates a new notebook
- `GET /api/notebooks/:id` - returns a notebook
- `GET /api/notebooks/:id/notes` - returns all `Notes` of specific `Notebook`
- `DELETE /api/notebook/:id` - remove a notebook


###  **`tags`**
- `GET /api/tags` - returns all of tags (filtered by `data`/`params`)
- `POST /api/tags/` - creates a new tag
- `GET /api/tags/:id` - returns specific tag
- `GET /api/tags/:id/notes` - returns all `Notes` with a specific `Tag`
- `PATCH /api/tags/:id` - edit a tag
- `DELETE /api/tags/:id` - remove a tag