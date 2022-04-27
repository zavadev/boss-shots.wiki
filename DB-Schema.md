
![Screen Shot 2022-04-26 at 18 06 07](https://user-images.githubusercontent.com/18482572/165418115-574892a6-1e34-49d3-81f6-e5c4e91d8ac5.png)


- https://dbdiagram.io/d/6268779e95e7f23c617b522e


# **Database Schema**

## `Users`
***
| column name    | data type | details                   |
|----------------|-----------|---------------------------|
| id             | integer   | not null, primary key     |
| userName       | string    | not null, unique          |
| email          | string    | not null, unique          |
| hashedPassword  | string    | not null                  |

## `Comments`
***
| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| userId      | integer   | not null, foreign key     |
| imageId     | integer   | not null                  |
| comment     | string    | not null                  |
* `userId` references `Users` table

## `Photos`
***
| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| userId      | integer   | not null, foreign key     |
| imageUrl    | text      | not null                  |
| title       | string    | not null                  |
* `userId` references `Users` table

## `Favorites`
***
| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| userId      | integer   | not null, foreign key     |
| imageId     | integer   | not null, foreign key     |
| favorited   | boolean   | not null                  |
* `userId` references `Users` table
* `imageId` references `Images` table
