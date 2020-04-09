# Welcome to the GoTodoList wiki!

Server domain `http://valerystatinov.me`

---

### Projects
Avaliable **CREATE, READ**.

* READ

  GET `http://valerystatinov.me/projects/`

  Example
  ```
  GET http://valerystatinov.me/projects/

  [
      {
          "id": 1,
          "name": "Project 1"
      },
      {
          "id": 7,
          "name": "NEW PROJECT"
      }
  ]
  ```

* CREATE

  Example
  ```
  POST http://valerystatinov.me/projects/

  {
      "name": "Project 3"
  }
  ```

### Tasks

Avaliable **CREATE, READ**.

* Read
  
  GET `http://valerystatinov.me/tasks/?projectId=<PROJECT_ID>`

  Example
  ```
  GET `http://valerystatinov.me/tasks/?projectId=1`

  [
      {
          "id": 1,
          "name": "Task name",
          "description": "Do me ASAP",
          "projectId": 1,
          "priority": 1
      }
  ]
  ```

* Create

  POST `http://valerystatinov.me/tasks/`

  Example
  ```
  POST http://valerystatinov.me/tasks/

  {
      "name": "Task name",
      "description": "Do me ASAP",
      "projectId": 1,
      "priority": 1
  }
  ```