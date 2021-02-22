Welcome to the McFlick-Project wiki!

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
- Sequelize `hasMany` `Questions` association
- Sequelize `hasMany` `Votes` association
- Sequelize `belongsToMany` `Questions` through `Likes` as `LikedQuestions` association :warning:

## `Photos`

| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `body`               | string    | not null                       |
| `authorId`           | integer   | not null, indexed, foreign key |
| `createdAt`          | datetime  | not null                       |
| `updatedAt`          | datetime  | not null                       |

- `authorId` references `Users` table
- index on `authorId` :warning:
- Sequelize `belongsTo` `Users` association :warning:
- Sequelize `hasMany` `Likes` association :warning:
- Sequelize `belongsToMany` `Users` through `Likes` as `LikedUsers` association :warning:

## `Albums`

| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `isUpvote`        | integer   | not null, primary key          |
| `questionId`      | integer   | not null, indexed, foreign key |
| `userId`          | integer   | not null, indexed, foreign key |
| `createdAt`       | datetime  | not null                       |
| `updatedAt`       | datetime  | not null                       |

- `userId` references `Users` table
- `questionId` references `Questions` table
- unique index on `[questionId, userId]` :warning:
- Sequelize `belongsTo` `Users` association :warning:
- Sequelize `belongsTo` `Questions` association :warning:

> unique index on `[userId, questionId]` will only not allow a chirp to be liked by
> the same user more than once.

> We don't need a separate index for `chirpId` or `userId` because the index
> on `[chirpId, userId]` adds it for us.

## `Tags` 

| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `questionId`      | integer   | not null, indexed, foreign key |
| `authorId`        | integer   | not null, indexed, foreign key |
| `body`            | text      | not null                       |
| `createdAt`       | datetime  | not null                       |
| `updatedAt`       | datetime  | not null                       |

- `authorId` references `Users` table
- `questionId` references `Questions` table
- unique index on `[chirpId, userId]` :warning:
- Sequelize `belongsTo` `Users` association :warning:
- Sequelize `belongsTo` `Questions` association :warning:


## `Comments`

| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `answerId`        | integer   | not null, indexed, foreign key |
| `authorId`        | integer   | not null, indexed, foreign key |
| `body`            | string    | not null                       |
| `createdAt`       | datetime  | not null                       |
| `updatedAt`       | datetime  | not null                       |

- `answerId` references `Answers` table
- `authorId` references `Users` table
- Sequelize `belongsTo` `Users` table
- Sequelize `belongsTo` `Answers` table