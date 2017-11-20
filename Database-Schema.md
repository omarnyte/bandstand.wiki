## bands 
| column name   | data type     | details               |
| ------------- |:-------------:| --------------------: |
| id            | integer       | not null, primary key |
| name          | string        | not null              |
| location      | string        | not null              |
| description   | string        | not null              |
| followers     | integer       | not null              | 
| created_at    | datetime      | not null              |
| updated_at    | datetime      | not null              |  

## albums 
| column name   | data type     | details               |
| ------------- |:-------------:| --------------------: |
| id            | integer       | not null, primary key |
| band_id       | integer       | not null              |
| name          | string        | not null              |
| description   | text          | not null              |
| created_at    | datetime      | not null              |
| updated_at    | datetime      | not null              |  

## songs 
| column name   | data type     | details               |
| ------------- |:-------------:| --------------------: |
| id            | integer       | not null, primary key |
| album_id      | integer       | not null              |
| name          | string        | not null              |
| duration      | integer       | not null              | 
| description   | text          | not null              |
| created_at    | datetime      | not null              |
| updated_at    | datetime      | not null              |  

## tags 
| column name   | data type     | details               |
| ------------- |:-------------:| --------------------: |
| id            | integer       | not null, primary key |
| tag_name      | string        | not null              |
| description   | text          | not null              |
| created_at    | datetime      | not null              |
| updated_at    | datetime      | not null              |  

## tag_relationships
| column name   | data type     | details               |
| ------------- |:-------------:| --------------------: |
| id            | integer       | not null, primary key |
| band_id       | integer       | not null              |
| description   | text          | not null              |
| created_at    | datetime      | not null              |
| updated_at    | datetime      | not null              |  

