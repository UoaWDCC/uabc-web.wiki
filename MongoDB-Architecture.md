We use [MongoDB](https://www.mongodb.com) to manage our database.

## `users` collection

| Field             | Type                | Example Value     |
|-------------------|---------------------|-------------------|
| firstName         | string              | John              |
| lastName          | string              | Doe               |
| role              | member\|admin\|NULL | member            |
| remainingSessions | number              | 12                |
| email             | string              | johndoe@gmail.com |
| password          | string              |                   |
| image             | string              | https://image.com |

## `semesters` collection

Note that `bookingOpenTime` represents the number of milliseconds at a specific time of day, e.g. 8:00am (8 hours in ms).

| Field           | Type      | Example Value       |
|-----------------|-----------|---------------------|
| name            | string    | Semester 2 2024     |
| startDate       | timestamp | 2024-12-02          |
| endDate         | timestamp | 2024-12-02          |
| breakDate       | timestamp | 2024-12-02          |
| bookingOpenDay  | weekday   | Wednesday           |
| bookingOpenTime | number    | 123456754           |
| createdAt       | timestamp | 2024-12-02          |

