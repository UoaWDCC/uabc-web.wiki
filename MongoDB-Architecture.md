We use [MongoDB](https://www.mongodb.com) to manage our database.

Refer to the following [link](https://payloadcms.com/docs/configuration/collections) for writing Payload CMS Collections. All of the collections here have auto-generated fields that are not listed here, take a look at the `payload-types.ts` file.

Take a look at [Payload Relationship](https://payloadcms.com/docs/fields/relationship) to see how relationships can work between different collections.

> [!NOTE]
> Note that MongoDB document IDs are always strings and are generated. The are 12-bytes long and are represented as 24-character hexadecimal strings. See more at [MongoDB ObjectId](https://www.mongodb.com/docs/manual/reference/method/ObjectId/).
>
> Also note that all fields by default generate a `createdAt` and `updatedAt` field. These are not listed here.

## `Admin` collection

These are the default auto generated collection data from Payload. There are several other auto-generated fields that are not listed here: `resetPasswordToken`, `resetPasswordExpiration`, `salt`, `hash`, `loginAttempts`, `lockUntil`, `password`.

| Field     | Type   | Description                      | Example Value     |
| --------- | ------ | -------------------------------- | ----------------- |
| id        | string | The document ID                  |                   |
| email     | string | The email of the admin           | johndoe@gmail.com |
| password? | string | The hashed password of the admin |                   |

## `Authentication` collection

The `Authentication` collection manages the authentication of the user. It is used to store the authentication information of the user without having any of it exposed.

| Field              | Type     | Description                                  | Example Value |
| ------------------ | -------- | -------------------------------------------- | ------------- |
| id                 | string   | The document ID                              |               |
| user               | User     | The user that's related to this auth         |               |
| email              | string   | The user email that's related to this auth   |               |
| password?          | string   | The hashed password                          |               |
| provider           | 'google' | The provider of the authentication used      | google        |
| providerAccountId? | string   | The google account id                        |               |
| refreshToken?      | string   | The refresh token of the user authentication |               |
| accessToken        | string   | The access token of the user authentication  |               |
| expiresAt          | number   | The expiration time of the access token      |               |
| tokenType?         | string   | The type of token                            |               |
| scope?             | string   | The scope of the token                       |               |
| idToken?           | string   | The id token of the user authentication      |               |

## `User` collection

The `User` collection manages the user data. A few of the fields here are optional additional information for post-signup onboarding.

| Field                | Type                  | Description                      | Example Value     |
| -------------------- | --------------------- | -------------------------------- | ----------------- |
| id                   | string                | The document ID                  |                   |
| firstName            | string                | First name of the user           | John              |
| lastName             | string                | Last name of the user            | Doe               |
| phoneNumber?         | string                | Phone number of the user         | 021 2345 6789     |
| playLevel?           | PlayLevel             | The play level of the user       | beginner          |
| gender?              | Gender                | The gender of the user           |                   |
| dietaryRequirements? | string                | Dietary requirements of the user | Vegan             |
| studentId?           | string                | The student ID of the user       | 1234565677        |
| studentUpi?          | string                | The student UPI of the user      | abc123            |
| university?          | string                | The university of the user       | UoA               |
| role                 | member\|casual\|admin | Internal system role of the user | member            |
| remainingSessions    | number                | Remaining court booking sessions | 12                |
| email                | string                | The email of the user            | johndoe@gmail.com |
| image?               | string                | An optional profile image        | https://image.com |

## `Semester` collection

The `Semester` collection manages the semester data. It is used to store the semester information for the game sessions.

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

## `GameSessionSchedule` collection

The `GameSessionSchedule` collection acts as a template for `gameSession`, there are several related fields that help derive data in `gameSession`. These fields are `startTime`, `endTime`, `capacity`, `casualCapacity`.

Note that `startTime`, `endTime` represent a full timestamp but we only extract the hours and minutes. E.g. they are represented as `01 January 1970 at 12:00:00` although we only care about the `12:00` part.

The `bookingStart` and `bookingEnd` depends on the `Semester` that this schedule is related to, hence aren't recorded. The default close time (`bookingEnd`) would just be a day before the session starts.

| Field          | Type      | Description                              | Example Value               |
| -------------- | --------- | ---------------------------------------- | --------------------------- |
| id             | string    | The document ID                          |                             |
| name           | string    | The name                                 | UoA Rec Center              |
| location       | string    | The location                             | 17 Symonds St               |
| day            | Weekday   | The game session day                     | monday                      |
| startTime      | timestamp | Time when the game session actually is   | 01 January 1970 at 12:00:00 |
| endTime        | timestamp | Time when the game session actually ends | 01 January 1970 at 12:00:00 |
| capacity       | number    | Maximum capacity of members.             | 10                          |
| casualCapacity | number    | Maximum capacity of casuals.             | 5                           |
| semester       | string    | The document ID of the session           |                             |

## `GameSession` collection

The `GameSession` collection is used to store the copies of data from `GameSessionSchedule`, this acts as a child beneath `GameSession` and has more relevant booking information. This is used to store the actual game sessions that are created from the schedule.

Most fields in this collection are derived from `gameSessionSchedule`.

> [!NOTE]
> Note that the `bookingStart`, `bookingEnd`, `startTime`, `endTime`, `capacity`, `casualCapacity` are all derived from `gameSessionSchedule`, although are kept as these fields may be edited during the semester in the case of changes.
>
> As for `bookingStart` and `bookingEnd`, these are joined by the `gameSessionSchedule` collection to ensure consistency. It is possible to create two extra fields `bookingStart` and `bookingEnd` in the `gameSessionSchedule` collection to customise each `GameSession` but this is not done as it would be redundant.

The `startTime` and `endTime` represent the actual time of the session (instead of using `12:00:00`, it would be `06 September 2024 at 12:00:00`).

`gameSessionSchedule` is left as an optional field in case a `gameSession` doesn't need a template.

`name` and `location` are optional for one-off booking sessions where the parent schedule can't be referenced. 

> [!NOTE]
> `name` and `location` are "virtualised" in API routes from their parent `GameSessionSchedule` document when available. This is to make it easier in the frontend to access `location` and `name` without to have tricky logic checking if a parent document is available. 
>
> `openTime` is included and derived from the parent `Semester` and also `startTime` to make it easier to query in backend, and check in frontend

| Field                | Type                | Description             | Example Value                 |
| -------------------- | ------------------- | ----------------------- | ----------------------------- |
| id                   | string              | The document ID         |                               |
| gameSessionSchedule? | GameSessionSchedule | Document ID             |                               |
| name?                | string              | The name                | UoA Rec Center                |
| location?            | string              | The location            | 17 Symonds St                 |
| semester             | Semester            | The Semester document   |                               |
| startTime            | timestamp           | Game session start time | 06 September 2024 at 12:30:00 |
| endTime              | timestamp           | Game session end time   | 06 September 2024 at 14:00:00 |
| openTime             | timestamp           | Game session open time  | 04 September 2024 at 09:30:00 |
| capacity             | number              | Max capacity of members | 60                            |
| casualCapacity       | number              | Max capacity of casuals | 5                             |

## `Booking` collection

The `Booking` collection acts as a bridge between the `user`, and `gameSession` collections. It essentially marks that a user has a reservation on a certain session. The amount of `booking`'s there are for a `gameSession` should supposedly limit the amount of available slots.

| Field       | Type        | Description                                     | Example Value      |
| ----------- | ----------- | ----------------------------------------------- | ------------------ |
| id          | string      | The document ID                                 |                    |
| user        | User        | The User document ID associated to this booking |                    |
| gameSession | GameSession | The document of the game session                |                    |
| playLevel   | PlayLevel   | The player's skill level                        | PlayLevel.beginner |

## `Event` collection

This collection is used to display, and help club admins manage events and display information on the website.

| Field            | Type     | Description                        | Example Value      |
| ---------------- | -------- | ---------------------------------- | ------------------ |
| id               | string   | The document ID                    |                    |
| title            | string   | The name of the event              | UABC Welcome Party |
| longDescription  | richText | The long description of the event  |                    |
| shortDescription | text     | The short description of the event | A cool event       |
| eventImage       | Media    | The image preview of the event     |                    |
| button1          | Link     | The 1st button link of the event   |                    |
| button2          | Link     | The 2nd button link of the event   |                    |

### Notes:

**Converting `timestamp` to actual time of day**

`timestamp`'s are used for the actual "time" throughout the day as Payload by default supports this already. We just need to extract the `hour` and `minute` of the `timestamp` to convert that into milliseconds in a day.

```js
const date = new Date();
const totalMiliseconds =
  date.getHours() * 60 * 60 * 1000 + date.getMinutes() * 60 * 1000;
```