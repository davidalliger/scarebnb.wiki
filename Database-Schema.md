# Database Schema

[View on dbdiagram.io](https://dbdiagram.io/d/6200391585022f4ee5488a5b)

## Users
| name | data type | constraints |
|------|-----------|-------------|
| id | int | primary key, not null |
| username | varchar | unique, not null |
| email | varchar | unique, not null |
| hashedPassword | varchar | not null |
| createdAt | timestamp | not null |
| updatedAt | timestamp | not null |
## Haunts
| name | data type | constraints |
|------|-----------|-------------|
| id | int | primary key, not null |
| userId | int | foreign key, not null |
| name | varchar | not null |
| address | varchar | not null |
| city | varchar | not null |
| state | varchar | not null |
| country | varchar | not null |
| latitude | decimal | not null |
| longitude | decimal | not null |
| rate | decimal | not null |
| description | text | not null |
| createdAt | timestamp | not null |
| updatedAt | timestamp | not null |
* userId references table Users
## Spookings
| name | data type | constraints |
|------|-----------|-------------|
| id | int | primary key, not null |
| userId | int | foreign key, not null |
| hauntId | int | foreign key, not null |
| startDate | datetime | not null
| endDate | datetime | not null |
| polterguests | int | not null |
| createdAt | timestamp | not null |
| updatedAt | timestamp | not null |
* userId references table Users
* hauntId references table Spaces
## Reviews
| name | data type | constraints |
|------|-----------|-------------|
| id | int | primary key, not null |
| userId | int | foreign key, not null |
| hauntId | int | foreign key, not null |
| review | text | not null |
| createdAt | timestamp | not null |
| updatedAt | timestamp | not null |
* userId references table Users
* hauntId references table Haunts
## Images
| name | data type | constraints |
|------|-----------|-------------|
| id | int | primary key, not null |
| userId | int | foreign key |
| hauntId | int | foreign key |
| url | int | not null |
| createdAt | timestamp | not null |
| updatedAt | timestamp | not null |
* userId references table Users
* hauntId references table Haunts