We use [MongoDB](https://www.mongodb.com) to manage our database.

Refer to the following [link](https://payloadcms.com/docs/configuration/collections) for writing Payload CMS Collections. All of the collections here have auto-generated fields that are not listed here, take a look at the `payload-types.ts` file.

Take a look at [Payload Relationship](https://payloadcms.com/docs/fields/relationship) to see how relationships can work between different collections.

> [!NOTE]
> Note that MongoDB document IDs are always strings and are generated. The are 12-bytes long and are represented as 24-character hexadecimal strings. See more at [MongoDB ObjectId](https://www.mongodb.com/docs/manual/reference/method/ObjectId/).
>
> Also note that all fields by default generate a `createdAt` and `updatedAt` field. These are not listed here.

## `admin` collection

These are the default auto generated collection data from Payload. There are several other auto-generated fields that are not listed here: `resetPasswordToken`, `resetPasswordExpiration`, `salt`, `hash`, `loginAttempts`, `lockUntil`, `password`.

| Field     | Type   | Description                      | Example Value     |
| --------- | ------ | -------------------------------- | ----------------- |
| id        | string | The document ID                  |                   |
| email     | string | The email of the admin           | johndoe@gmail.com |
| password? | string | The hashed password of the admin |                   |

## `authentication` collection

| Field              | Type     | Description                                  | Example Value |
| ------------------ | -------- | -------------------------------------------- | ------------- |
| id                 | string   | The document ID                              |               |
| user               | User     | The user that's related to this auth         |               |
| type               | string   | The type of authentication used              | oauth         |
| provider           | 'google' | The provider of the authentication used      | google        |
| providerAccountId? | string   | The google account id                        |               |
| refreshToken?      | string   | The refresh token of the user authentication |               |
| accessToken        | string   | The access token of the user authentication  |               |
| expiresAt          | number   | The expiration time of the access token      |               |
| tokenType?         | string   | The type of token                            |               |
| scope?             | string   | The scope of the token                       |               |
| idToken?           | string   | The id token of the user authentication      |               |

## `user` collection

| Field                | Type                  | Description                      | Example Value     |
| -------------------- | --------------------- | -------------------------------- | ----------------- |
| id                   | string                | The document ID                  |                   |
| firstName            | string                | First name of the user           | John              |
| lastName             | string                | Last name of the user            | Doe               |
| gender?              | string                | Gender of the user               | Non Binary        |
| phoneNumber?         | string                | Phone number of the user         | 021 2345 6789     |
| ethnicity?           | string                | Ethnicity of the user            | Asian             |
| dietaryRequirements? | string                | Dietary requirements of the user | 021 2345 6789     |
| role                 | member\|casual\|admin | Internal system role of the user | member            |
| remainingSessions    | number                | Remaining court booking sessions | 12                |
| email                | string                | The email of the user            | johndoe@gmail.com |
| image?               | string                | An optional profile image        | https://image.com |

## `semester` collection

Note that `bookingOpenTime` represents a timestamp, but we only extract the hours and minutes. E.g. `12:00`.

`startDate`, `endDate`, `breakStart`, `breakEnd` only represent dates as the time is assumed to be 00:00.

`weekday` will have an `enum`, see the link here: (tech debt, do this later)

| Field           | Type      | Description                            | Example Value                 |
| --------------- | --------- | -------------------------------------- | ----------------------------- |
| id              | string    | The document ID                        |                               |
| name            | string    | The semester's name                    | Semester 2 2024               |
| startDate       | timestamp | The start date of the semester         | 06 September 2025 at 00:00:00 |
| endDate         | timestamp | The end date of the semester           | 06 September 2025 at 00:00:00 |
| breakStart      | timestamp | The start date of semester break       | 06 September 2025 at 00:00:00 |
| breakEnd        | timestamp | The end date of semester break         | 06 September 2025 at 00:00:00 |
| bookingOpenDay  | weekday   | When the bookings open                 | Wednesday                     |
| bookingOpenTime | timestamp | What time the booking open on open day | 01 January 1970 at 12:00:00   |

## `gameSessionSchedule` collection

Note that `startTime`, `endTime` represent a full timestamp but we only extract the hours and minutes. E.g. they are represented as `01 January 1970 at 12:00:00` although we only care about the `12:00` part.

The `gameSessionSchedule` acts as a template for `gameSession`, there are several related fields that help derive data in `gameSession`. These fields are `startTime`, `endTime`, `capacity`, `casualCapacity`.

The `bookingStart` and `bookingEnd` depends on the `Semester` that this schedule is related to, hence aren't recorded.

The default close time would just be a day before the session starts.

| Field          | Type      | Description                              | Example Value               |
| -------------- | --------- | ---------------------------------------- | --------------------------- |
| id             | string    | The document ID                          |                             |
| startTime      | timestamp | Time when the game session actually is   | 01 January 1970 at 12:00:00 |
| endTime        | timestamp | Time when the game session actually ends | 01 January 1970 at 12:00:00 |
| capacity       | number    | Maximum capacity of members.             | 10                          |
| casualCapacity | number    | Maximum capacity of casuals.             | 5                           |
| semester       | string    | The document ID of the session           |                             |

## `gameSession` collection

Most fields in this collection are derived from `gameSessionSchedule`.

The `startTime` and `endTime` are derived from `gameSessionSchedule` although represent the actual time of the session (instead of using `01 January 1970 at 12:00:00`, it would be `06 September 2024 at 12:00:00`). The `gameSessionSchedule` is used to derive the `bookingStart` and `bookingEnd` times.

Note that the `bookingOpen`, `bookingClose`, `startTime`, `endTime`, `capacity`, `casualCapacity` all inherit from `gameSessionSchedule`, although are kept as these fields may be edited during the semester in the case of changes.

`gameSessionSchedule` is left as an optional field in case a `gameSession` doesn't need a template.

| Field                | Type                | Description             | Example Value                 |
| -------------------- | ------------------- | ----------------------- | ----------------------------- |
| id                   | string              | The document ID         |                               |
| gameSessionSchedule? | GameSessionSchedule | Document ID             |                               |
| semester             | Semester            | The Semester document   |                               |
| startTime            | timestamp           | Game session start time | 06 September 2024 at 00:00:00 |
| endTime              | timestamp           | Game session end time   | 06 September 2024 at 00:00:00 |
| capacity             | number              | Max capacity of members | 60                            |
| casualCapacity       | number              | Max capacity of casuals | 5                             |

## `booking` collection

This acts as a bridge between the `user`, and `gameSession` collections. It essentially marks that a user has a reservation on a certain session. The amount of `booking`'s there are for a `gameSession` should supposedly limit the amount of available slots.

| Field       | Type        | Description                                     | Example Value      |
| ----------- | ----------- | ----------------------------------------------- | ------------------ |
| id          | string      | The document ID                                 |                    |
| user        | User        | The User document ID associated to this booking |                    |
| gameSession | GameSession | The document of the game session                |                    |
| playLevel   | PlayLevel   | The player's skill level                        | PlayLevel.beginner |

### Notes:

**Converting `timestamp` to actual time of day**

`timestamp`'s are used for the actual "time" throughout the day as Payload by default supports this already. We just need to extract the `hour` and `minute` of the `timestamp` to convert that into milliseconds in a day.

```js
const date = new Date();
const totalMiliseconds =
  date.getHours() * 60 * 60 * 1000 + date.getMinutes() * 60 * 1000;
```
