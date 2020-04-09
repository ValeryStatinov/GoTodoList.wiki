## API docs
**Domain** - `http://valerystatinov.me/`

Add a header `Token` to every request, or you will get 401 unauthorised response status. Token value can be any string. This token is like authentication and gives you private space. For example, if you send a request to create a project with `Token: 'MyName'` then the created project will be associated with this token. You will be able to receive that project via GET request with `Token: 'MyName'`, but trying to GET it with other `Token` value will result in 403 forbidden status.

Every request that has body in json format should also have `'Content-Type': 'application/json'` or `'Content-Type': 'application/json; charset=utf-8'` header.

---

### Projects
`/api/projects/`

* GET

response example
```json
[
    {
        "id": 3,
        "name": "My first project"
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
`/api/project/<PROJECT_ID>/tasks/` - `PROJECT_ID` is a variable; replace it with int value representing project id you are working with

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
    "priority": 1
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
`/api/project/<PROJECT_ID>/tasks/<TASK_ID>/` - `PROJECT_ID` and `TASK_ID` are variables.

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
