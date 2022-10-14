# **`Users`** 
***
| Column Name   | Data Type     | Details       |
| ------------- | ------------- | ------------- |
| id            | INT           | not null, Primary Key  | 
| username      | STRING        | not null, unique  |
| email         | STRING        | not null, unique  |
| hashedPassword| VARCHAR       | not null      |
| createdAt     | TIMESTAMP     | not null      |
| updatedAt     | TIMESTAMP     | not null      |

# **`Playlists`** 
***
| Column Name   | Data Type     | Details       |
| ------------- | ------------- | ------------- |
| id            | INT           | not null, Primary Key  | 
| name          | STRING        | not null, unique  |
| userId        | INT           | not null, Foreign Key  |
| createdAt     | TIMESTAMP     | not null      |
| updatedAt     | TIMESTAMP     | not null      |

# **`Playlist Tracks`** 
***
| Column Name   | Data Type     | Details       |
| ------------- | ------------- | ------------- |
| id            | INT           | not null, Primary Key  | 
| playlistId    | INT           | not null, Foreign Key  |
| userId        | INT           | not null, Foreign Key  |
| createdAt     | TIMESTAMP     | not null      |
| updatedAt     | TIMESTAMP     | not null      |

# **`Tracks`** 
***
| Column Name   | Data Type     | Details       |
| ------------- | ------------- | ------------- |
| id            | INT           | not null, Primary Key  | 
| title         | STRING(100)   | not null      |
| description   | TEXT          |               |
| genre         | STRING        | not null      |
| trackPath     | STRING        | not null      |
| imagePath     | STRING        |               |
| userId        | INT           | not null, Foreign Key  |
| createdAt     | TIMESTAMP     | not null      |
| updatedAt     | TIMESTAMP     | not null      |

# **`Comments`** 
***
| Column Name   | Data Type     | Details       |
| ------------- | ------------- | ------------- |
| id            | INT           | not null, Primary Key  | 
| message       | STRING(280)   | not null      |
| trackId       | INT           | not null, Foreign Key  |
| userId        | INT           | not null, Foreign Key  |
| createdAt     | TIMESTAMP     | not null      |
| updatedAt     | TIMESTAMP     | not null      |

# **`Likes`** 
***
| Column Name   | Data Type     | Details       |
| ------------- | ------------- | ------------- |
| id            | INT           | not null, Primary Key  | 
| trackId       | INT           | not null, Foreign Key  |
| userId        | INT           | not null, Foreign Key  |
| createdAt     | TIMESTAMP     | not null      |
| updatedAt     | TIMESTAMP     | not null      |

# **`Diagram`**
<img width="1125" alt="Screen Shot 2022-10-14 at 4 36 18 PM" src="https://user-images.githubusercontent.com/78316838/195939082-1154e147-8568-4cbf-b86e-00c54ce223e8.png">



