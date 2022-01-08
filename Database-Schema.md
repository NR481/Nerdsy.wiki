## User

| Column name    | Data Type     | Details               |
|----------------|---------------|-----------------------|
| id             | int           | not null, primary key |
| username       | string        | not null, unique      |
| firstName      | string        | not null              |
| lastName       | string        | not null              |
| email          | string        | not null              |
| hashedPassword | string.binary | not null              |
| created_at     | datetime      | not null              |
| updated_at     | datetime      | not null              |

## Products

| Column name    | Data Type     | Details               |
|----------------|---------------|-----------------------|
| id             | int           | not null, primary key |
| userId         | int           | not null, foreign key |
| name           | string        | not null              |
| price          | int           | not null              |
| description    | text          | not null              |
| imageUrl       | string        | not null              |
| rating         | int           |                       |
| category       | string        | not null              |
| franchise      | string        |                       |
| created_at     | datetime      | not null              |
| updated_at     | datetime      | not null              |

## Shopping Cart

| Column name    | Data Type     | Details               |
|----------------|---------------|-----------------------|
| id             | int           | not null, primary key |
| userId         | int           | not null, foreign key |
| total          | int           | not null              |
| created_at     | datetime      | not null              |
| updated_at     | datetime      | not null              |

## Cart Item

| Column name    | Data Type     | Details               |
|----------------|---------------|-----------------------|
| id             | int           | not null, primary key |
| productId      | int           | not null, foreign key |
| cartId         | int           | not null, foreign key |
| quantity       | int           | not null              |
| created_at     | datetime      | not null              |
| updated_at     | datetime      | not null              |

## Comments

| Column name    | Data Type     | Details               |
|----------------|---------------|-----------------------|
| id             | int           | not null, primary key |
| userId         | int           | not null, foreign key |
| productId      | int           | not null, foreign key |
| comment        | text          | not null              |
| rating         | int           |                       |
| created_at     | datetime      | not null              |
| updated_at     | datetime      | not null              |
