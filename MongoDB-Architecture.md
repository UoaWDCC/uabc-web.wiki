We use [MongoDB](https://www.mongodb.com) to manage our database.

Refer to the following [link](https://payloadcms.com/docs/configuration/collections) for writing Payload CMS Collections.

Take a look at [Payload Relationship](https://payloadcms.com/docs/fields/relationship) to see how relationships can work between different collections. 

## `admin` collection

These are the default auto generated collection data from Payload

| Field             | Type                | Example Value     |
|-------------------|---------------------|-------------------|
| id                | string              |                   |
| email             | string              | johndoe@gmail.com |
| password          | string              |                   |

## `authentication` collection

| Field                    | Type      | Description                                  | Example Value                 |
|--------------------------|-----------|----------------------------------------------|-------------------------------|
| id                       | string    | The document ID                              |                               |
| user                     | User      | The user that's related to this auth         |                               |
| type                     | string    | The type of authentication used              | oauth                         |
| provider                 | string    | The provider of the authentication used      | google                        |
| providerAccountId        | string    | The google account id                        |                               |
| refreshToken?            | string    | The refresh token of the user authentication |                               |
| accessToken              | string    | The access token of the user authentication  |                               |
| expiresAt                | number    | The expiration time of the access token      |                               |
| tokenType?               | string    | The type of token                            |                               |
| scope                    | string    | The scope of the token                       |                               |
| idToken                  | string    | The id token of the user authentication      |                               |

## `user` collection

| Field             | Type                  | Example Value     |
|-------------------|-----------------------|-------------------|
| id                | string                |                   |
| firstName         | string                | John              |
| lastName          | string                | Doe               |
| role              | member\|casual\|admin | member            |
| remainingSessions | number                | 12                |
| email             | string                | johndoe@gmail.com |
| password          | string                |                   |
| image             | string                | https://image.com |

## `semester` collection

Note that `bookingOpenTime` represents a timestamp, but we only extract the hours and minutes. E.g. `12:00`.

`startDate`, `endDate`, `breakStart`, `breakEnd` only represent dates as the time is assumed to be 00:00.

`weekday` will have an `enum`, see the link here: (tech debt, do this later)

| Field           | Type      | Description                                  | Example Value                 |
|-----------------|-----------|----------------------------------------------|-------------------------------|
| id              | string    | The document ID                              |                               |
| name            | string    | The semester's name                          | Semester 2 2024               |
| startDate       | timestamp | The start date of the semester               | 06 September 2025 at 00:00:00 |
| endDate         | timestamp | The end date of the semester                 | 06 September 2025 at 00:00:00 |
| breakStart      | timestamp | The start date of semester break             | 06 September 2025 at 00:00:00 |
| breakEnd        | timestamp | The end date of semester break               | 06 September 2025 at 00:00:00 |
| bookingOpenDay  | weekday   | When the bookings open                       | Wednesday                     |
| bookingOpenTime | timestamp | What time the booking open on bookingOpenDay | 01 January 1970 at 12:00:00   |

## `gameSessionSchedule` collection

Note that `startTime`, `endTime` represent a full timestamp but we only extract the hours and minutes.

The `gameSessionSchedule` acts as a template for `gameSession`, there are several related fields that help derive data in `gameSession`. These fields are `startTime`, `endTime`, `capacity`, `casualCapacity`. 

The `bookingStart` and `bookingEnd` depends on the `Semester` that this schedule is related to, hence aren't recorded. 

The default close time would just be a day before the session starts. 

| Field          | Type      | Description                                                            | Example Value                 |
|----------------|-----------|------------------------------------------------------------------------|-------------------------------|
| id             | string    | The document ID                                                        |                               |
| startTime      | timestamp | Time of the day of when the game session actually is                   | 01 January 1970 at 12:00:00   |
| endTime        | timestamp | Time of the day of when the game session actually ends                 | 01 January 1970 at 12:00:00   |
| capacity       | number    | The maximum capacity of members.                                       | 60                            |
| casualCapacity | number    | The maximum capacity of casuals.                                       | 5                             |
| semester       | string    | The document ID of the session                                         |                               |

## `gameSession` collection

Most fields in this collection are derived from `gameSessionSchedule`. 

Note that the `bookingOpen`, `bookingClose`, `startTime`, `endTime`, `capacity`, `casualCapacity` all inherit from `gameSessionSchedule`, although are kept  as these fields may be edited during the semester in the case of changes. 

`gameSessionSchedule` is left as an optional field in case a `gameSession` doesn't need a template. 

| Field                | Type                | Description                                           | Example Value                 |
|----------------------|---------------------|-------------------------------------------------------|-------------------------------|
| id                   | string              | The document ID                                       |                               |
| gameSessionSchedule? | GameSessionSchedule | The GameSessionSchedule document                      |                               |
| semester             | Semester            | The Semester document                                 |                               |
| startTime            | timestamp           | The timestamp that this game session actually starts. | 06 September 2024 at 00:00:00 |
| endTime              | timestamp           | The timestamp that this game session actually ends.   | 06 September 2024 at 00:00:00 |
| capacity             | number              | The maximum capacity of members.                      | 60                            |
| casualCapacity       | number              | The maximum capacity of casuals.                      | 5                             |

## `booking` collection

This acts as a bridge between the `user`, and `gameSession` collections. It essentially marks that a user has a reservation on a certain session. The amount of `booking`'s there are for a `gameSession` should supposedly limit the amount of available slots. 

| Field          | Type      | Description                                         | Example Value              |
|----------------|----------------|------------------------------------------------|----------------------------|
| id             | string         | The document ID                                |                            |
| user           | User           | The document of the user who made this booking |                            |
| gameSession    | GameSession    | The document of the game session               |                            |
| playLevel      | PlayLevel      | The player's skill level                       | PlayLevel.beginner         |

### Notes:

**Converting `timestamp` to actual time of day**

`timestamp`'s are used for the actual "time" throughout the day as Payload by default supports this already. We just need to extract the `hour` and `minute` of the `timestamp` to convert that into milliseconds in a day. 
```js
const date = new Date()
const totalMiliseconds = date.getHours() * 60 * 60 * 1000 + date.getMinutes() * 60 * 1000
```