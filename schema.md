### **`USERS`**
|      Column     |   Data Type   |          Details          |
|  -------------  |:-------------:|  :-------------------:    |
|       `id`      |    integer    | not null, **primary key** |
|    `username`   |     string    | not null, indexed, unique |
|`password_digest`|     string    |         not null          |
| `session_token` |     string    | not null, indexed, unique |
|  `created_at`   |    datetime   |         not null          |
|  `updated_at`   |    datetime   |         not null          |

<br/>



### **`NOTES`**
|      Column     |   Data Type   |          Details          |
|  -------------  |:-------------:|  :-------------------:    |
|  `id`           |    integer    | not null, **primary key** |
|  `title`        |     string    | not null                  |
|   `body`        |     text      |                           |
| `author_id`     | integer       | not null, indexed, **foreign_key** |
| `notebook_id`   | integer       | not null, indexed, **foreign_key** |
|  `created_at`   |    datetime   |         not null          |
|  `updated_at`   |    datetime   |         not null          |
