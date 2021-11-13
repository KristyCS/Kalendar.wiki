Database Schema for the Kalendar project.

## users

| Column Name    | Data Type     | Details                 |
| -------------- | ------------- | ---------------------   |
| id             | integer       | not null, primary key   |
| username       | string        | not null, unique        |
| email          | string        | not null, unique        |
| hashedPassword | string        | not null                |
| profile_photo  | string        |                         |
| about          | text          |                         |
| createdAt      | datetime      | not null                |
| updatedAt      | datetime      | not null                |

## rsvps

| Column Name       | Data Type     | Details               |
| --------------    | ------------- | --------------------- |
| id                | integer       | not null, primary key |
| user_id           | integer       | not null, foreign key |
| event_id          | string        | not null              |
| status            | string        | not null, yes, no, maybe, invited|
| comment           | text          |                       |
| createdAt         | datetime      | not null              |
| updatedAt         | datetime      | not null              |

## events

| Column Name       | Data Type     | Details               |
| --------------    | ------------- | --------------------- |
| id                | integer       | not null, primary key |
| host_id           | integer       | not null, foreign key |
| theme             | text          | not null              |
| poster            | string        |                       |
| description       | string        |                       |
| city              | string        |                       |
| start_time        | datetime      | not null              |
| end_time          | datetime      | not null              |    
| state             | string        |                       |
| lat               | float         | not null              |
| lng               | float         | not null              |
| createdAt         | datetime      | not null              |
| updatedAt         | datetime      | not null              |


## photos

| Column Name       | Data Type     | Details               |
| --------------    | ------------- | --------------------- |
| id                | integer       | not null, primary key |
| event_id          | integer       | foreign key           |
| photo_url         | string        | not null              |
| comment           | text          | not null              |
| createdAt         | datetime      | not null              |
| updatedAt         | datetime      | not null              |


