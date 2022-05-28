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
![Aurora Database Schema](https://user-images.githubusercontent.com/78316838/170834748-4ea20a8e-617d-42ea-b2ed-3d7fc4ec9004.png)




