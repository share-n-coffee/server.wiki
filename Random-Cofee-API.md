# Random Coffee API documentation

> This page contains information about Random Coffee API usage

- [GET INFO ABOUT USER](#get-info-about-user)
- [GET ALL EVENTS](#get-all-events)
- [GET INFO ABOUT ONE EVENT](#get-info-about-one-event)
- [SET USER DEPARTMENT](#set-user-department)

#

## GET INFO ABOUT USER

> **user_telegram_id** – Telegram идентификатор пользователя

```properties
GET /api/users/{user_telegram_ID}
```

### RESPONSE CLASS (STATUS 200)
```json
{
  "id_telegram": "541419431",
  "avatar": "https://randomuser.me/api/portraits/men/16.jpg",
  "first_name": "hugh",
  "last_name": "gonzales",
  "username": "smallmeercat345",
  "department": null,
  "isBanned": false,
  "events": [],
  "birthday": "1965-07-24T00:48:01Z",
  "gender": "male",
  "created": "2019-05-07T12:26:19.895Z",
  "logs": {
    "acceptedEvents": [],
    "visitedEvents": [],
    "bans": []
  },
  "admin": {
    "isAdmin": false,
    "password": null
  }
}
```

#

## GET ALL EVENTS

> Возвращает все события из БД в виде массива

```properties
GET /api/events/
```

### RESPONSE CLASS (STATUS 200)
```json
[
  {
    "_id": "5cd17bb3892885c8f3000509",
    "id": 1,
    "title": "Kaya University",
    "description": "Praesent blandit. Nam nulla. Integer pede justo, lacinia eget, tincidunt eget, tempus vel, pede.\n\nMorbi porttitor lorem id ligula. Suspendisse ornare consequat lectus. In est risus, auctor sed, tristique in, tempus sit amet, sem.",
    "location": "7.1854773, 1.9979411",
    "type": "amet",
    "created": "2019-05-07T14:31:15.569Z"
  },
  {
    ...
  },
  {
    ...
  },
  {
    ...
  }
]
```

#

## GET INFO ABOUT ONE EVENT

> **event_id** – *_id* идентификатор события из mongodb

```properties
GET /api/events/{event_id}
```

### RESPONSE CLASS (STATUS 200)
```json
{
  "_id": "5cd17bb3892885c8f3000509",
  "id": 1,
  "title": "Kaya University",
  "description": "Praesent blandit. Nam nulla. Integer pede justo, lacinia eget, tincidunt eget, tempus vel, pede.\n\nMorbi porttitor lorem id ligula. Suspendisse ornare consequat lectus. In est risus, auctor sed, tristique in, tempus sit amet, sem.",
  "location": "7.1854773, 1.9979411",
  "type": "amet",
  "created": "2019-05-07T14:31:15.569Z"
}
```

#


## SET USER DEPARTMENT

> При первом входе пользователя в аккаунт, отправляем запрос с выбранным отделом

> **user_telegram_id** – Telegram идентификатор пользователя

> **department_id** – *_id* идентификатор отдела из mongodb

```properties
POST /api/users/{user_telegram_ID}/{department_id}
```

### RESPONSE CLASS (STATUS 200)
```json
{
  "id_telegram": "541419431",
  "avatar": "https://randomuser.me/api/portraits/men/16.jpg",
  "first_name": "hugh",
  "last_name": "gonzales",
  "username": "smallmeercat345",
  "department": ObjectId("5cd1795af34ec4fa8e2bd3ac"),
  "isBanned": false,
  "events": [],
  "birthday": "1965-07-24T00:48:01Z",
  "gender": "male",
  "created": "2019-05-07T12:26:19.895Z",
  "logs": {
    "acceptedEvents": [],
    "visitedEvents": [],
    "bans": []
  },
  "admin": {
    "isAdmin": false,
    "password": null
  }
}
```
