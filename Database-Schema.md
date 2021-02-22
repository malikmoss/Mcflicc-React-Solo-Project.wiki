Welcome to the McFlick-Project wiki!

### Schema for PostgresQL using Sequelize
[Schema Diagram](https://dbdiagram.io/d/6033b7ddfcdcb6230b20ef75)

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
| `albumId`            | integer   | not null                       |
| `authorId`           | integer   | not null, indexed, foreign key |
| `createdAt`          | datetime  | not null                       |
| `updatedAt`          | datetime  | not null                       |

- `authorId` references `Users` table
- index on `authorId` 
- Sequelize `belongsTo` `Users` association
- Sequelize `hasMany` `Tags` association

## `Albums`

| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `name`            | varcahr   | not null
| `userId`          | integer   | not null, indexed, foreign key |
| `createdAt`       | datetime  | not null                       |
| `updatedAt`       | datetime  | not null                       |

- `userId` references `Users` table
- unique index on `[photoId, userId]` 
- Sequelize `belongsTo` `Users` association
- Sequelize `hasMany` `Photos` association 


## `Tags` 

| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `type`            | varcahr   | not null                       | 
| `createdAt`       | datetime  | not null                       |
| `updatedAt`       | datetime  | not null                       |

- Sequelize `belongsTo` `Photos` association
- Sequelize `belongsTo` `userId` association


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

## `photos_tags`

| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `photoId`         | integer   | not null, primary key          |
| `tagId`           | integer   | not null, indexed, foreign key |
| `createdAt`       | datetime  | not null                       |
| `updatedAt`       | datetime  | not null                       |