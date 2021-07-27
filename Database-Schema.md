## Users
| Column name | Data type| Details |
|---|---|---|
|id| integer| not null, primary key|
| email | varchar(50)|not null, unique|
| fullName | varchar(50)|not null|
| hashedPassword| varchar(50)|not null|
| leaser | boolean |

<br>
<br>

## Post
| Column name | Data type| Details |
|---|---|---|
|id| integer| not null, primary key|
|userId| integer| not null|
|categoryId| integer| not null|
|date | date | not null|
|address| varchar| not null|
|city| varchar| not null|
|state| varchar| not null|
|price| decimal| not null|
|lat | integer| not null|
|lng | integer| not null|

* userId references users table
* categoryId references categories table

<br>
<br>

## Category
| Column name | Data type| Details |
|---|---|---|
|id| integer| not null, primary key|
|type | varchar| not null|
|description | varchar |

<br>
<br>

## Images
| Column name | Data type| Details |
|---|---|---|
|id| integer| not null, primary key|
|userId| integer| not null|
|postId| integer| not null|
|imageId | integer| not null|

* userId references users table
* postId references posts table

<br>
<br>

## Reviews
| Column name | Data type| Details |
|---|---|---|
|id| integer| not null, primary key|
|userId| integer| not null|
|postId| integer| not null|
|comment | varchar| not null|
|stars | decimal|

* userId references users table
* postId references posts table