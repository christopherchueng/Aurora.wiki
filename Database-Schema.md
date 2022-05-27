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
| genre         | STRING        |               |
| trackPath     | STRING        | not null      |
| imagePath     | STRING        |               |
| user_id       | INT           | not null, Foreign Key  |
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
![Aurora Database Schema](https://user-images.githubusercontent.com/78316838/170738999-72bcfd83-71e0-4922-8dd1-872fce3cfdc1.png)



