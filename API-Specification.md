|                 Path                 | RequestMethod |  RequestParams  |  RequestBody  | ResponseCodes |        ResponseBody        |        Authorization         |
| :----------------------------------: | :-----------: | :-------------: | :-----------: | :-----------: | :------------------------: | :--------------------------: |
|             `api/rooms`              |      GET      |        -        |       -       |     `200`     |    `IEnumerable<Room>`     |       Respective User        |
|        `api/rooms/{hashIds}`         |      GET      |  ` Id: string`  |       -       |  `200, 404`   |           `Room`           |              -               |
|         `api/users/{email}`          |      GET      | `Email: string` |       -       |  `200, 400`   |           `User`           |       Respective User        |
|         `api/users/{email}`          |      PUT      | `Email: string` |    `User`     |  `204, 400`   |           `User`           |       Respective User        |
|         `api/users/{email}`          |    DELETE     | `Email: string` |       -       |  `204, 400`   |             -              |       Respective User        |
| `api/rooms/{hashIds}/newParticipant` |     POST      |        -        | `Participant` |  `201, 400`   |             -              |              -               |
|  `api/rooms/{hashIds}/participants`  |      GET      | `Id: string   ` |       -       |  `200, 400`   | `IEnumerable<Participant>` |              -               |
|       `api/participants/{id}`        |      PUT      |   `Id: Guid`    | `Participant` |  `204, 400`   |       `Participant`        | Respective User & Room Owner |
|       `api/participants/{id}`        |    DELETE     |   `Id: Guid`    | `Participant` |  `204, 400`   |             -              | Respective User & Room Owner |
|             `api/signup`             |     POST      |        -        |    `User`     |  `201, 400`   |             -              |              -               |
|             `api/login`              |     POST      |        -        |    `User`     |  `200, 400`   |             -              |              -               |
