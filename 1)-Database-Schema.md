<img width="793" alt="Screen Shot 2022-06-15 at 7 45 54 AM" src="https://user-images.githubusercontent.com/97005157/173856386-2d9df965-2feb-436d-bab5-5419e3c1de28.png">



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
| states      | varchar(2)  | not null, unique |


# Properties
| Column Name      | Data Type | Details                  |
|------------------|-----------|--------------------------|
| id               | integer   | pk, not null             |
| status           | varchar(20)   | not null                 |
| st_num           | varchar(255)   | not null                 |
| st_name          | varchar(100)   | not null                 |
| city             | varchar(255)   | not null                 |
| state_id            | integer   | not null, ref: states.id  |
| zip              | varchar(5)   | not null                 |
| type             | varchar(20)   | not null                 |
| price            | integer   | not null                 |
| bed              | integer   | not null                 |
| bath             | float     | not null                 |
| sqft             | integer   | not null                 |
| lot              | integer   | not null                 |
| listing_id       | varchar(50)   | not null                 |
| listing_date     | datetime  | not null                 |
| description      | text(2000)      |                          |
| listing_agent_id | integer   | not null, ref: users.id  |
| lat            | float   | not null                 |
| long            | float   | not null                 |
| front_img | string | |
| garage | integer | |
| built | integer | |

# Property Images
| Column Name | Data Type | Details                      |
|-------------|-----------|------------------------------|
| id          | integer   | pk, not null                 |
| property_id | integer   | not null, ref: properties.id |
| img_url     | text      | not null                     |
| description | text(2000)      |                              |

# Reviews
| Column Name | Data Type | Details                 |
|-------------|-----------|-------------------------|
| id          | integer   | pk, not null            |
| agent_id    | integer   | not null, ref: users.id |
| user_id     | integer   | not null, ref: users.id |
| rating      | integer   | not null                |
| content      | varchar(2000)      |                         |

# Appointments
| Column Name | Data Type | Details                      |
|-------------|-----------|------------------------------|
| id          | integer   | pk, not null                 |
| agent_id    | integer   | not null, ref: users.id      |
| user_id     | integer   | not null, ref: users.id      |
| property_id | integer   | not null, ref: properties.id |
| appointment | datetime  | not null                     |
| message     | varcar(255)      |                              |
| canceled    | boolean   |                              |

# Agent Areas
| Column Name | Data Type | Details                      |
|-------------|-----------|------------------------------|
| id          | integer   | pk, not null                 |
| agent_id    | integer   | not null, ref: users.id      |
| zip | varcar(5) | not null |