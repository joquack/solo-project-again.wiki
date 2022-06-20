## `users`
| Col Name | Data Type | Details |
|---|---|---|
| id | integer | not null, pk |
| username | string | not null, unique |
| email | string | not null, unique |
| password | string | not null |

## `photos`
| Col Name | Data Type | Details |
|---|---|---|
| id | integer | not null, pk |
| userId| integer| not null, foreign key |
| photoName | string | not null, varchar |
| source| text | not null|
| albumId| integer| nullable, foreign key |
* `userId` references `users` table
* `albumId` references `albums` table

## `comments`
| Col Name | Data Type | Details |
|---|---|---|
| id | integer | not null, pk |
| userId| integer| not null, foreign key |
| photoId | integer | not null, foreign key |
| body | text | not null |
* `userId` references `users` table
* `photoId` references `photos` table

## `albums`
|column name | data type | details|
|------------|-----------|--------|
|id | integer | not null, primary key|
| albumName | string | not null, varchar |
|userId | integer | not null, foreign key|
* `userId` references `users` table


![image](https://user-images.githubusercontent.com/79065322/174669393-52394a6c-2413-410e-898d-54deceb48912.png)
