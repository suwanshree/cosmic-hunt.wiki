![solarHuntDB](https://user-images.githubusercontent.com/67022520/161593723-f42eff8b-1500-4d32-92d4-c8e684cc103d.png)

## `Users`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| userName    | string    | not null              |
| email       | string    | not null, indexed, unique      |
| hashedPassword| string    | not null              |
| created_at  | datetime  | not null              |
| updated-at  | datetime  | not null              |

* index on `email, unique: true`

## `Products`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| ownerId     | integer   | not null, foreign key |
| title       | string    | not null              |
| imageUrl       | string    | not null              |
| description     | text      | not null              |
| created_at  | datetime  | not null              |
| updated-at  | datetime  | not null              |

* `userId` references `Users` table

## `Reviews`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| userId      | integer   | not null, foreign key |
| productId      | integer   | not null, foreign key |
| title       | string    | not null              |
| review     | text      | not null              |
| created_at  | datetime  | not null              |
| updated-at  | datetime  | not null              |

* `userId` references `Users` table
* `productId` references `Products` table

## `Upvotes`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| userId      | integer   | not null, foreign key |
| productId      | integer   | not null, foreign key |
| upVoted      | boolean    | not null              |
| created_at  | datetime  | not null              |
| updated-at  | datetime  | not null              |

* `userId` references `Users` table
* `productId` references `Products` table

## `Tags`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| userId      | integer   | not null, foreign key |
| productId      | integer   | not null, foreign key |
| tag      | string    | not null              |
| created_at  | datetime  | not null              |
| updated-at  | datetime  | not null              |

* `userId` references `Users` table
* `productId` references `Products` table


