## API docs
**Domain** - `http://valerystatinov.com/`

Add a header _**Token**_ to every request (except `/api/login/` or `/api/register/`), or you will get 401 unauthorised response status. _**Token**_ is a string that you get as response from `login` or `register` endpoints.

Every request that has body in json format should also have `'Content-Type': 'application/json'` or `'Content-Type': 'application/json; charset=utf-8'` header.

---

### Authorization
#### `/api/login/`

* POST

request example
```json
{
    "login": "Your login",
    "password": "Your password"
}
```

response example
```json
{
    "token": "your.jwt.token"
}
```

#### `/api/register/`

* POST

request example
```json
{
    "login": "Your login",
    "password": "Your password"
}
```

response example
```json
{
    "token": "your.jwt.token"
}
```

### Projects
#### `/api/projects/`

* GET

response example
```json
[
    {
        "id": 3,
        "name": "My first project",
        "tasksCount": 10
    }
]
```

* POST

request example
```json
{
    "name": "My first project"
}
```
response example
```json
{
    "id": 3,
    "name": "My first project"
}
```

---

### Tasks
#### `/api/projects/<PROJECT_ID>/tasks/` - `PROJECT_ID` is a variable; replace it with int value representing project id you are working with

* GET

response example
```json
[
    {
        "id": 1,
        "name": "New name",
        "description": "newDescription",
        "priority": 2,
        "completed": true
    },
    {
        "id": 2,
        "name": "Fresh task",
        "description": "Task descr",
        "priority": 1,
        "completed": false
    }
]
```
API supports new task field - `completed`. You can add "complete task" feature to your project via [this PUT request](#tasksPUT) if you want to.

* POST

request example
```json
{
    "name": "Hello",
    "description": "world",
    "priority": 1 // optional parameter
}
```
response example
```json
{
    "id": 4,
    "name": "Hello",
    "description": "world",
    "priority": 1,
    "completed": false
}
```

### Task
#### `/api/project/<PROJECT_ID>/tasks/<TASK_ID>/` - `PROJECT_ID` and `TASK_ID` are variables.

* <span name="tasksPUT">PUT</span> - use this request to modify (edit) existing task

Include **every** field. Even if you want to modify only one field in a task.

request example
```javascript
{
    "name": "New name",
    "description": "newDescription!!????!",
    "priority": 2,
    "completed": true,
    "projectId": 5 // use this filed to move task into another project
}
```
no response body in this request.

---

## TODO
* deleting projects
* deleting tasks
