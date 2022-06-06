![Screen Shot 2022-06-06 at 2 25 11 PM](https://user-images.githubusercontent.com/97005157/172251912-f6f6beb5-0dc3-4fdb-afdc-a53bcb676a2d.png)


# Users
| Column Names   | Data Type | Details                  |
|----------------|-----------|--------------------------|
| id             | integer   | pk, not null             |
| username       | varchar   |  not null                |
| email          | varchar   | not null, unique         |
| phone          | varchar   |                          |
| agnet          | boolean   | not null, default: false |
| licnese_num    | varchar   | unique                   |
| bio            | text      |                          |
| photo          | text      |                          |
| broker_license | varchar   |                          |
| office         | varchar   |                          |

# Agent Areas
| Column Name | Data Type | Details                |
|-------------|-----------|------------------------|
| id          | integer   | pk, not null           |
| agent_id    | integer   | not null, ref: user.id |
| zip         | varchar   | not null               |


# Status
| Column Name | Data Type | Details          |
|-------------|-----------|------------------|
| id          | integer   | pk, not null     |
| status      | varchar   | not null, unique |

# States
| Column Name | Data Type | Details          |
|-------------|-----------|------------------|
| id          | integer   | pk, not null     |
| states      | varchar   | not null, unique |

# Types
| Column Name | Data Type | Details          |
|-------------|-----------|------------------|
| id          | integer   | pk, not null     |
| type        | varchar   | not null, unique |

# Properties
| Column Name      | Data Type | Details                  |
|------------------|-----------|--------------------------|
| id               | integer   | pk, not null             |
| status_id        | integer   | not null, ref: status.id |
| st_num           | varchar   | not null                 |
| st_name          | varchar   | not null                 |
| city             | varchar   | not null                 |
| zip              | varchar   | not null                 |
| type_id          | integer   | not null, ref:types.id   |
| price            | integer   | not null                 |
| bed              | integer   | not null                 |
| bath             | float     | not null                 |
| sqft             | integer   | not null                 |
| lot              | integer   | not null                 |
| listing_id       | varchar   | not null                 |
| listing_date     | datetime  | not null                 |
| yr_built         | integer   |                          |
| hoa              | boolean   |                          |
| hoa_fee          | integer   |                          |
| garage           | integer   |                          |
| description      | text      |                          |
| listing_agent_id | integer   | not null, ref: users.id  |
| ac               | varchar   |                          |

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

# Likes/Saved Home
| Column Name | Data Type | Details                          |
|-------------|-----------|----------------------------------|
| user_id     | integer   | pk, not null, ref: users.id      |
| property_id | integer   | pk, not null, ref: properties.id |
