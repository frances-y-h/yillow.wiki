![Screen Shot 2022-06-06 at 1 10 31 PM](https://user-images.githubusercontent.com/97005157/172240084-7852c61a-0abd-4dcb-bedd-278616df8966.png)
```
table agents {
  id integer pk [not null]
  full_name varchar [not null]
  license_num varchar [not null, unique]
  phone varchar [not null]
  email varchar [not null, unique]
  bio text
  photo text
  broker_license varchar [not null]
  office varchar
}
```
```
table agent_areas {
  id integer pk [not null]
  agent_id integer [not null, ref: > agents.id]
  zip varchar [not null]
}
```
```
table status {
  id integer pk [not null]
  status varchar [not null, unique]
}
```
```
table states {
  id integer pk [not null]
  state varchar [not null, unique]
}
```
```
table types {
  id integer pk [not null]
  type varchar  [not null, unique]
}
```
```
table properties {
  id integer pk [not null]
  status_id integer [not null, ref: > status.id]
  st_num varchar [not null]
  st_name varchar [not null]
  city varchar [not null]
  state_id integer [not null, ref: > states.id]
  zip varchar [not null]
  type_id integer [not null, ref: > types.id]
  price integer [not null]
  bed integer [not null]
  bath float [not null]
  sqft integer [not null]
  lot integer [not null]
  listing_id varchar [not null]
  listing_date datetime [not null]
  yr_built integer
  hoa boolean [not null]
  hoa_fee integer
  garage integer
  description text
  listing_agent_id integer [not null, ref: > agents.id]
  ac varcar
}
```
```
table property_imgs {
  id integer pk [not null]
  property_id integer [not null, ref: > properties.id]
  img_url text [not null]
  description text
}
```
```
table users {
  id integer pk [not null]
  username varchar [not null]
  email varchar [not null, unique]
  phone varchar
}
```
```
table reviews {
  id integer pk [not null]
  agent_id integer [not null, ref: > agents.id]
  user_id integer [not null, ref: > users.id]
  rating integer [not null]
  review text
}
```
```
table appointments {
  id integer pk [not null]
  agent_id integer [not null, ref: > agents.id]
  user_id integer [not null, ref: > users.id]
  property_id integer [not null, ref: > properties.id]
  appointment datetime [not null]
  message text
}
```
```
table user_likes {
  user_id integer pk [not null, ref: <> users.id]
  property_id integer pk [not null, ref: <> properties.id]
}
```

