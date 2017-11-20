## fans 
Note: Bandcamp distinguishes between fans, bands, and labels. Only bands can upload music. For simplicity does it make more sense to make everyone a band to eliminate the restrictions on uploading? 

| column name     | data type     | details                      |
| --------------- |:-------------:| :--------------------------- |
| id              | integer       | not null, primary key        |
| usernname       | string        | not null, indexed, unique    |
| email           | string        | not null, indexed, unique    |
| password_digest | string        | not null                     |
| session_token   | string        | not null                     |
| created_at      | datetime      | not null                     |
| updated_at      | datetime      | not null                     | 

## bands 
| column name   | data type     | details               |
| ------------- |:-------------:| :-------------------- |
| id            | integer       | not null, primary key |
| name          | string        | not null              |
| location      | string        | not null              |
| description   | string        | not null              |
| followers     | integer       | not null              | 
| created_at    | datetime      | not null              |
| updated_at    | datetime      | not null              |  

## albums 
| column name   | data type     | details               |
| ------------- |:-------------:| :-------------------- |
| id            | integer       | not null, primary key |
| band_id       | integer       | not null, indexed     |
| name          | string        | not null              |
| description   | text          | not null              |
| price         | integer       | not null              | 
| created_at    | datetime      | not null              |
| updated_at    | datetime      | not null              |  

## songs 
| column name   | data type     | details                            |
| ------------- |:-------------:| :--------------------------------- |
| id            | integer       | not null, primary key              |
| album_id      | integer       | not null, indexed, foreign key     |
| name          | string        | not null                           |
| duration      | integer       | not null                           | 
| description   | text          | not null                           |
| created_at    | datetime      | not null                           |
| updated_at    | datetime      | not null                           |  

## tags 
| column name   | data type     | details                  | 
| ------------- |:-------------:| :----------------------- |
| id            | integer       | not null, primary key    |
| tag_name      | string        | not null, unique         |
| description   | text          | not null                 |
| created_at    | datetime      | not null                 |
| updated_at    | datetime      | not null                 |  

## album_tags
| column name   | data type     | details                                     |
| ------------- |:-------------:| :------------------------------------------ |
| id            | integer       | not null, primary key                       |
| album_id      | integer       | not null, indexed, foreign key              |
| tag_id        | integer       | not null, indexed, foreign key              |
| description   | text          | not null                                    |
| created_at    | datetime      | not null                                    |
| updated_at    | datetime      | not null                                    |

## album_supporters 
| column name   | data type     | details                                     |
| ------------- |:-------------:| :------------------------------------------ |
| id            | integer       | not null, primary key                       |
| fan_id        | integer       | not null, indexed, foreign key              |
| album_id      | integer       | not null, indexed, foreign key              |
| description   | text          | not null                                    |
| created_at    | datetime      | not null                                    |
| updated_at    | datetime      | not null                                    |  
  

