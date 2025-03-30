We use [MongoDB](https://www.mongodb.com) to manage our database.

Refer to the following [link](https://payloadcms.com/docs/configuration/collections) for writing Payload CMS Collections.

Take a look at [Payload Relationship](https://payloadcms.com/docs/fields/relationship) to see how relationships can work between different collections. 

## `user` collection

| Field             | Type                | Example Value     |
|-------------------|---------------------|-------------------|
| id                | string              |                   |
| firstName         | string              | John              |
| lastName          | string              | Doe               |
| role              | member\|admin\|NULL | member            |
| remainingSessions | number              | 12                |
| email             | string              | johndoe@gmail.com |
| password          | string              |                   |
| image             | string              | https://image.com |

## `semester` collection

Note that `bookingOpenTime` represents the number of milliseconds at a specific time of day, e.g. 8:00am (8 hours in ms).

The rest of the time fields, `startDate`, `endDate`, `breakStart`, `breakEnd` represent actual dates and are represented as a `timestamp`.

`weekday` will have an `enum`, see the link here: (tech debt, do this later)

| Field           | Type      | Description                                  | Example Value       |
|-----------------|-----------|----------------------------------------------|---------------------|
| id              | string    | The document ID                              |                     |
| name            | string    | The semester's name                          | Semester 2 2024     |
| startDate       | timestamp | The start date of the semester               | 2024-12-02          |
| endDate         | timestamp | The end date of the semester                 | 2024-12-02          |
| breakStart      | timestamp | The start date of semester break             | 2024-12-02          |
| breakEnd        | timestamp | The end date of semester break               | 2024-12-02          |
| bookingOpenDay  | weekday   | When the bookings open                       | Wednesday           |
| bookingOpenTime | timestamp | What time the booking open on bookingOpenDay | 14:30               |

## `gameSessionSchedule` collection

Note that `bookingOpen `, `bookingClose`, `startTime`, `endTime` represents the number of milliseconds at a specific time of day, e.g. 8:00am (8 hours in ms).

The `gameSessionSchedule` acts as a template for `gameSession`, there are several related fields that help derive data in `gameSession`. 

| Field          | Type      | Description                                                            | Example Value                 |
|----------------|-----------|------------------------------------------------------------------------|-------------------------------|
| id             | string    | The document ID                                                        |                               |
| bookingOpen    | timestamp | Time in milliseconds for when a bookingSession opens                   | 16000                         |
| bookingClose   | timestamp | Time in milliseconds for how long a booking period is                  | 16000                         |
| startTime      | timestamp | Time of the day in milliseconds of when the game session actually is   | 16000                         |
| endTime        | timestamp | Time of the day in milliseconds of when the game session actually ends | 16000                         |
| capacity       | number    | The maximum capacity of members.                                       | 60                            |
| casualCapacity | number    | The maximum capacity of casuals.                                       | 5                             |
| semesterId     | string    | The document ID of the session                                         |                               |

## `gameSession` collection

Most fields in this collection are derived from `gameSessionSchedule`. 

Note that the `bookingOpen`, `bookingClose`, `startTime`, `endTime`, `capacity`, `casualCapacity` all don't inherit from `gameSessionSchedule` as these fields may be edited during the semester in the case of changes. 

They are left as optional fields to take on the default template, but will be used if the client changes the data. 

| Field                 | Type      | Description                                           | Example Value                 |
|-----------------------|-----------|-------------------------------------------------------|-------------------------------|
| id                    | string    | The document ID                                       |                               |
| bookingOpen           | timestamp | The timestamp that this booking opens                 | 06 September 2024 at 00:00:00 |
| bookingClose?         | timestamp | The timestamp that this booking closes                | 06 September 2024 at 00:00:00 |
| startTime             | timestamp | The timestamp that this game session actually starts. | 06 September 2024 at 00:00:00 |
| endTime?              | timestamp | The timestamp that this game session actually ends.   | 06 September 2024 at 00:00:00 |
| capacity?             | number    | The maximum capacity of members.                      | 60                            |
| casualCapacity?       | number    | The maximum capacity of casuals.                      | 5                             |
| gameSessionScheduleId | string    | The document ID of the gameSessionSchedule            |                               |

## `booking` collection

This acts as a bridge between the `user`, and `gameSession` collections. It essentially marks that a user has a reservation on a certain session. The amount of `booking`'s there are for a `gameSession` should supposedly limit the amount of available slots. 

| Field          | Type      | Description                                                            | Example Value                 |
|----------------|-----------|------------------------------------------------------------------------|-------------------------------|
| id             | string    | The document ID                                                        |                               |
| userId         | string    | The document ID of the user who made this booking                      |                               |
| gameSessionId  | string    | The document ID of the game session                                    |                               |
| playLevel      | playLevel | The player's skill level                                               | beginner                      |


### Notes:

**Converting `timestamp` to actual time of day

`timestamp`'s are used for the actual "time" throughout the day as Payload by default supports this already. We just need to extract the `hour` and `minute` of the `timestamp` to convert that into milliseconds in a day. 
```js
const date = new Date()
const totalMiliseconds = date.getHours() * 60 * 60 * 1000 + date.getMinutes() * 60 * 1000
```