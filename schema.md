### **`USERS`**
|      Column     |   Data Type   |          Details          |
|  -------------  |:-------------:|  :-------------------:    |
|       `id`      |    integer    | not null, **primary key** |
|    `username`   |     string    | not null, indexed, unique |
|`password_digest`|     string    |         not null          |
| `session_token` |     string    | not null, indexed, unique |
|  `created_at`   |    datetime   |         not null          |
|  `updated_at`   |    datetime   |         not null          |
- index on `username, unique:true`
- index on `session_tokien, unique: true`

<br/>



### **`NOTES`**
|      Column     |   Data Type   |          Details          |
|  -------------  |:-------------:|  :-------------------:    |
|  `id`           |    integer    | not null, **primary key** |
|  `title`        |     string    | not null                  |
|   `body`        |     text      |                           |
| `user_id`     | integer       | not null, indexed, **foreign_key** |
| `notebook_id`   | integer       | not null, indexed, **foreign_key** |
| `tag_id`        | integer       | indexed, **foreign_key** |
|  `created_at`   |    datetime   |         not null          |
|  `updated_at`   |    datetime   |         not null          |
-  index on `user_id, notebook_id`
- `user_id` references the `user`
- `notbook_id` references the `notebook`

<br/>

### **`NOTEBOOKS`**
|      Column     |   Data Type   |          Details          |
|  -------------  |:-------------:|  :-------------------:    |
|  `id`           |    integer    | not null, **primary key** |
|  `title`        |     string    | not null                  |
| `user_id`     | integer       | not null, indexed, **foreign_key** |
|  `created_at`   |    datetime   |         not null          |
|  `updated_at`   |    datetime   |         not null          |
- index on `user_id`
- `user_id` references the `user`


<br/>

### **`TAGS`**
|      Column     |   Data Type   |          Details          |
|  -------------  |:-------------:|  :-------------------:    |
|  `id`           |    integer    | not null, **primary key** |
|  `title`        |     string    | not null                  |
| `note_id`       | integer       | not null, indexed, **foreign_key** |
|  `created_at`   |    datetime   |         not null          |
|  `updated_at`   |    datetime   |         not null          |
