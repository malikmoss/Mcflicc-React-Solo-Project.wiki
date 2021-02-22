Welcome to the McFlick-Project wiki!

![](<iframe width="560" height="315" src='https://dbdiagram.io/embed/6033b7ddfcdcb6230b20ef75'> </iframe>)

### Schema for PostgresQL using Sequelize

## `Users`

| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `hashedPassword`  | string    | not null                  |
| `createdAt`       | datetime  | not null                  |
| `updatedAt`       | datetime  | not null                  |

- unique index on `username`
- unique index on `email`
- Sequelize `hasMany` `Photos` association
- Sequelize `hasMany` `Comments` association


## `Photos`

| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `photo`              | image     | not null                       |
| `authorId`           | integer   | not null, indexed, foreign key |
| `tagId`              | integer   | not null                       |
| `commentId`          | integer   | not null
| `createdAt`          | datetime  | not null                       |
| `updatedAt`          | datetime  | not null                       |

- `authorId` references `Users` table
- `tagId` references `Tags` table
- `comentId` references `Comments` table
- index on `authorId` :warning:
- Sequelize `belongsTo` `Users` association
- Sequelize `hasMany` `Tags` association

## `Albums`

| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `photoId`         | integer   | not null, primary key          |
| `userId`          | integer   | not null, indexed, foreign key |
| `createdAt`       | datetime  | not null                       |
| `updatedAt`       | datetime  | not null                       |

- `photoId` references `Photos` table
- `userId` references `Users` table
- unique index on `[photoId, userId]` 
- Sequelize `belongsTo` `Users` association
- Sequelize `hasMany` `Photos` association 


## `Tags` 

| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `type`            | varcahr   | not null
| `photoId`         | integer   | not null, indexed, foreign key |
| `userId`          | integer   | not null, indexed, foreign key | ⚠️ 
| `createdAt`       | datetime  | not null                       |
| `updatedAt`       | datetime  | not null                       |

- `photoId` references `Photos` table
- `userId` references `Users` table
- unique index on `[photoId, userId]`
- Sequelize `belongsTo` `Photos` association
- Sequelize `belongsTo` `userId` association :warning:


## `Comments`

| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `photoId`         | integer   | not null, indexed, foreign key |
| `authorId`        | integer   | not null, indexed, foreign key |
| `body`            | string    | not null                       |
| `createdAt`       | datetime  | not null                       |
| `updatedAt`       | datetime  | not null                       |

- `photoId` references `Photos` table
- `authorId` references `Users` table
- Sequelize `belongsTo` photoId association
- Sequelize `belongsTo` `userId` association