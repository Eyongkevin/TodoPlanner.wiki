# TodoPlanner
## Database Design
This wiki page lays down the database design process of the TodoPlanner.

### Mission Statement
#### Statement 1
The purpose of the TodoPlanner database is to store project planning data and provide information that supports efficient and effective project planning and execution.
#### Statement 2
The purpose of the TodoPlanner database is to maintain the data that we need to support the efficient and effective planning and execution of projects.

### Mission Objectives
- Maintain user information
- Maintain projects planning
- Keep track of project execution


### Database Analysis
Here, we will analyze the [old system](https://github.com/Eyongkevin/Todo-App---PERN-Stack) and other existing systems in order to develop the new database.

#### Old System

```sql
CREATE TYPE mood AS ENUM ('Stuck','Do Today','In Progress','Done','Task'); 

CREATE TABLE todo(
    todo_id SERIAL PRIMARY KEY,
    description VARCHAR(255) NOT NULL,
    status mood NOT NULL, 
    done_timestamp TIMESTAMP
);
CREATE TABLE todochecklist(
    todoCheckList_id SERIAL PRIMARY KEY,
    task VARCHAR(255),
    done BOOLEAN DEFAULT FALSE,
    task_id int4 DEFAULT 0,
    color VARCHAR(10),
    created_at TIMESTAMP,

    FOREIGN KEY (task_id) REFERENCES todo(todo_id)
);
```


#### New System
##### Projects
A project is an individual or collaborative initiative that is carefully planned to achieve a particular aim.
- A user can create as many projects as possible.
- A project is considered complete if all the sub-projects created under the project are done.
- A project can be divided into various parts called `sub-project`, like; frontend, backend, database, security, marketing, etc.

```md
### Fields
- name: `str`
- user_id: `User`
- description: `NULL Text`
- created_at: `Timestamp`
- modified_at: `Timestamp`
- start_date: `NULL Timestamp`
- end_date: `NULL Timestamp`
```

##### Link
Here, we keep links associated with the project or sub-projects or task like Github repo, and other resources.
- For now, documents and images can be kept in google drive and the link inserted into the `Link` table.

```md
### Fields
- name: `str`
- url: `url`
- user_id: `User`
- source_id: `NULL GenericForeignKey[Project, Sub-project, Global]`
```

##### Sub-project
A sub-project is a part of a project and aim at grouping related tasks of the project into smaller groups.
- A user can create as many sub-projects as possible
- A sub-project is considered complete if all the tasks created under it are done.

```md
### Fields
- name: `str`
- project_id: `Project`
- description: `NULL Text`
- created_at: `Timestamp`
- modified_at: `Timestamp`
- start_date: `NULL Timestamp`
- end_date: `NULL Timestamp`
```

##### Tasks
A task is the smallest entity of a project.
- A task may be created under a sub-project or a project(that is, belong to no sub-project)
- A task can have key results formatted such that the QA engineer can verify if a task was effectively completed.

```md
### Fields
- title: `str`
- description: `NULL Timestamp`
- mood: `Mood`
- labels: `NULL Label[]`
```

###### Sub-Task
A subtask is the smallest unit that makes up a Task.
- Subtasks are created at the Task level.
- A task can have as many subtasks as possible.

###### Task mood
A task will belong to one of the following moods by default.
- **Tasks**: All tasks to be done but not yet started working on.
- **Do Today**: Tasks to be completed today
- **In Progress**: Tasks currently working on
- **Testing**: Tasks currently on test either via unit test or manual test by a QA.
- **Done**: Tasks already completed
- **Stuck**: Tasks that couldn't be finished due to some issues.
- **Suspended**: Tasks that have been placed on hold or discontinued till further notice.

The mood can be modified as follows
- A mood can be deleted(all task in the deleted mood will be moved to the `Tasks` mood
- A mood can be added with a custom `name` and short `description`. This should be done only at the global level.

```md
### Fields
- name: `str`
- description: `NULL Text`
- user_id: `NULL User`
```
###### Task Label
A task can be labeled so that they are easily grouped and identified
- A task can have at most 5 labels.
- Labels are created only at the global level.

```md
### Fields
- name: `str`
- description: `NULL Text`
- user_id: `NULL User`
- belong_to: `NULL GenericForeignKey[Project, Sub-project, Global]`
- belong_to_text: `NULL ENUM(project, subproject, global`
```

###### Task Key result
This is an entity that the QA can draft to ensure proper manual testing. When a task is marked as `Testing` for example, the QA engineer can step in and do the manual test based on the drafted key results.


## UML

### Use Case Diagrams
![useCaseTodoPlanner](https://github.com/user-attachments/assets/b44e9843-0195-40e5-8080-d026d95e490c)

