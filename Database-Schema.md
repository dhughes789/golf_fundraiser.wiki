[![Screen-Shot-2022-08-31-at-6-43-39-PM.png](https://i.postimg.cc/50P9KDhM/Screen-Shot-2022-08-31-at-6-43-39-PM.png)](https://postimg.cc/JDkWGY7T)

`Table user {`
   `id int`
   `name varchar`
   `hashed_password varchar`
   `email varchar`
   `phone int`
   `admin boolean`
   `shirt_size varchar`
`}`

`Table prospect {`
  `id int`
  `name varchar`
  `email varchar`
  `phone int`
  `shirt_size varchar`
`}`

`Table tee_time {`
  `id int`
  `course varchar`
  `time_slot varchar(2)`
  `date date`
  `capacity int`
`}`

`Table team {`
  `id int`
  `name varchar`
  `tee_time_id int [ref: > tee_time.id]`
  `payment float`
  `score int`
  `standing_id int [ref: - standing.id]`
`}`

`Table teammate {`
  `id int`
  `team_id int [ref: > team.id]`
  `prospect_id int [ref: > prospect.id]`
  `user_id int [ref: > user.id]`
  `captain boolean`
  `paid boolean`
`}`

`Table standing {`
  `id int`
  `tee_time_id int [ref: > tee_time.id]`
  `flight varchar`
  `position int`
  `prize varchar`
`}`

`Table raffle {`
  `id int`
  `imageUrl varchar`
  `description varchar`
  `donor varchar`
`}`

`Table sponsor {`
  `id int`
  `imageUrl varchar`
  `year int`
  `name varchar`
  `phone int`
  `email varchar`
`}`