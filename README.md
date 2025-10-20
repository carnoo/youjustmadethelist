# You Just Made the List!
## Project Description:

The Goal of YJMTL is to build out a project that satisfies the following requirements for a project:

1. Create a ToDo List application in Spring Boot that...
   1. Uses a Restful API for the backend
   2. Is written in Java
   3. Uses Maven as the Build System
2. With a front end written in React...
   1. That uses a UI Library written in Mantine
3. That Supports Logins and Multiple Users using JSON Web Token and Spring Security...
   1. Users + roles should be stored in a database (will use MySQL)
   2. Uses Spring Data JPA to interface with the DB via repositories
4. Stored in a public GitHub with all contents in one repository
   1. Using environment variable injection in the properties file to avoid exposing secrets and credentials.

## Project Definitions:
**Task:** A task is a specific action item or to-do that a user wants to complete. It typically includes 
**Task List:** A task list is a collection of related tasks, grouped together for organizational purposes (e.g, "Work Tasks," "Personal Errands," "Project X").

## User Stories:
### Group Tasks into Task Lists:
1. _As a_ Project Manager...
   1. _I want to_ be able to create multiple task lists for different projects
   2. _So that_ I can keep tasks organized and separate. 

**Acceptance Criteria:** User can update task lists name and description. 
#### Update Task Lists:
#### Delete Task Lists:
#### Capture Tasks:
1. _As a_ Busy Professional...
   1. _I want_ to quickly add new tasks to my list 
   2. _So that_ I can capture all my responsibilities without losing focus on my current work.
    
**Acceptance Criteria:**
1. Users can create new tasks on a task list. 
2. Each task should have a Title, Optional Description, Due Date, and Priority Level. 
#### Update Tasks:
#### Complete Tasks:
1. _As a_ productive user...
    1. _I want_ to be able to mark tasks as complete
    2. _So that_ I know which tasks I have completed and I can focus on the next task I need to complete.
**Acceptance Criteria:** Users should be able to mark tasks as complete.

#### Delete Tasks:
#### Task Completion Lists:
#### Log in to Account
#### Log out of Account


## Domain of this project

1. A Task List is made of elements: a Title and a Description
2. A Task list _contains_ Tasks
3. A task is made of elements: a title, a description, and a due date
   1. A Task has an enumeration TaskStatus
      1. TaskStaus can be OPEN or CLOSED
   2. A Task has an enumeration TaskPriority
      1. TaskPriority can be HIGH, MEDIUM, or LOW

### Classes:
1. **TaskList**:
   1. UUID id
   2. String title
   3. String Description
   4. List<Task> tasks
   5. LocalDateTime created
   6. LocalDateTime updated
2. Task
   1. UUID id
   2. String title
   3. String description
   4. LocalDateTime dueDate
   5. TaskPriority priority
   6. TaskStatus status
   7. LocalDateTime created
   8. LocalDateTime updated
   9. TaskList taskList
3. TaskStatus
   1. OPEN
   2. CLOSED
4. TaskPriority
   1. LOW
   2. MEDIUM
   3. HIGH

### ERD
Task_Lists:

   | UUID      | id          | PK |
   |-----------|-------------|----|
   | VARCHAR   | title       |    |
   | VARCHAR   | description |    |
   | TIMESTAMP | created     |    |
   | TIMESTAMP | updated     |    |

Tasks:

| UUID      | id           | PK |
|-----------|--------------|----|
| UUID      | task_list_id | FK |
| VARCHAR   | title        |    |
| VARCHAR   | description  |    |
| TIMESTAMP | dueDate      |    |
| ENUM      | priority     |    |
| ENUM      | status       |    |
| TIMESTAMP | created      |    |
| TIMESTAMP | updated      |    |


## _This is next bit is mostly for me, you can ignore it._


### UI

### Architecture
1. React Frontend, built with Mantine connects via REST API to 
2. Task App Backend built in Spring Boot which connects via JPA to 
3. Database (Guide uses PostgreSQL, will try to implement MySQL instead)

### REST API overview - endpoints
1. Need a way of listing task lists and creating task lists
   1. List Task lists done via GET /task-lists
   2. Create Task lists via POST /task-lists 
   3. Get Task list by id via GET /task-lists/{task_list_id}
   4. Update task list via PUT /task-lists/{task_list_id}
   5. Delete task list via DELETE /task-lists/{task_list_id}
   6. List Task  via GET /task-lists/{task_list_id}/tasks
   7. Create Task via POST /task-lists/{task_list_id}/tasks
   8. Get task by ID via GET /task-lists/{task_list_id}/tasks/{task_id}
   9. Update Task via PUT /task-lists/{task_list_id}/tasks/{task_id}
   10. Delete Task via DELETE /task-lists/{task_list_id}/tasks/{task_id}

