![Screen Shot 2022-06-06 at 3 02 45 PM](https://user-images.githubusercontent.com/97005157/172256737-0e2a766d-cac0-4e6c-a0a1-482bdd072561.png)


# Users
| Column Names   | Data Type | Details                  |
|----------------|-----------|--------------------------|
| id             | integer   | pk, not null             |
| username       | varchar(40)   |  not null                |
| email          | varchar(255)   | not null, unique         |
| hashed_password| varchar(255) | not null |
| phone          | varchar(40)   |                          |
| agent          | boolean   | not null, default: false |
| licnese_num    | varchar(20)   | unique                   |
| bio            | text(2000)      |                          |
| photo          | text      |                          |
| broker_license | varchar(40)   |                          |
| office         | varchar(100)   |                          |

# States
| Column Name | Data Type | Details          |
|-------------|-----------|------------------|
| id          | integer   | pk, not null     |
| states      | varchar   | not null, unique |


# Properties
| Column Name      | Data Type | Details                  |
|------------------|-----------|--------------------------|
| id               | integer   | pk, not null             |
| status           | varchar   | not null                 |
| st_num           | varchar   | not null                 |
| st_name          | varchar   | not null                 |
| city             | varchar   | not null                 |
| state            | integer   | not null, ref: states.id  |
| zip              | varchar   | not null                 |
| type             | varchar   | not null                 |
| price            | integer   | not null                 |
| bed              | integer   | not null                 |
| bath             | float     | not null                 |
| sqft             | integer   | not null                 |
| lot              | integer   | not null                 |
| listing_id       | varchar   | not null                 |
| listing_date     | datetime  | not null                 |
| description      | text      |                          |
| listing_agent_id | integer   | not null, ref: users.id  |


# Property Images
| Column Name | Data Type | Details                      |
|-------------|-----------|------------------------------|
| id          | integer   | pk, not null                 |
| property_id | integer   | not null, ref: properties.id |
| img_url     | text      | not null                     |
| description | text      |                              |

# Reviews
| Column Name | Data Type | Details                 |
|-------------|-----------|-------------------------|
| id          | integer   | pk, not null            |
| agent_id    | integer   | not null, ref: users.id |
| user_id     | integer   | not null, ref: users.id |
| rating      | integer   | not null                |
| review      | text      |                         |

# Appointments
| Column Name | Data Type | Details                      |
|-------------|-----------|------------------------------|
| id          | integer   | pk, not null                 |
| agent_id    | integer   | not null, ref: users.id      |
| user_id     | integer   | not null, ref: users.id      |
| property_id | integer   | not null, ref: properties.id |
| appointment | datetime  | not null                     |
| message     | text      |                              |
| canceled    | boolean   |                              |


