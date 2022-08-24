Table user {
  id int
  name varchar
  email varchar
  phone varchar
  admin boolean
  shirt_size varchar
}

Table tee_time {
  id int
  course varchar
  time_slot varchar(2)
  date date
  capacity int
}

// // If schema name is omitted, it will default to "public" schema.
Table team {
  id int
  name varchar
  tee_time_id int [ref: > tee_time.id]
  captain_id int
  payment float
  score int
  flight_id int [ref: < flight.id]
}

Table teammate {
  id int
  team_id int [ref: > team.id]
  user_id int [ref: > user.id]
  captain boolean
  paid boolean
}

Table flight {
  id int
  name varchar
  position int
  prize varchar
}

Table auction {
  id int
  user_id int
} 