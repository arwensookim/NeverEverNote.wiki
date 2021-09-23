## Frontend Routes

**Splash page and User Authentication:**
- `/`
    - `splash`
- `/login`

    - `SessionForm`
- `/signup`

    - `SessionForm`

<br/>
<br/>


**Note Component:**
- `/notes` - Link of all `Notes`

    - `/notes/new`   - create new `Note`

    - `/notes/:noteId` - shows `Note` correspond to `id`
<br/>

- `/notebooks` - List of all `Notebooks`

    - `/notebooks/new` - Create new `Note`

    - `/:notebookId/notes` - shows all `Notes` under specific `Notebook`
<br/>

- `/tags` - List of all `Tags`

    - `/tags/new` - Create new `Tag`

    - `/tagId/notes` - shows all `Notes` under specific `Tag`