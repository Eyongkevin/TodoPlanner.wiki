# TodoPlanner
## Database Design
This wiki page lays down the database design process of the TodoPlanner.

### Mission Statement
The purpose of the TodoPlanner database is to maintain task planning data and to supply information to support efficient and effective task plannings and management.

### Mission Objectives
- Maintain user's information
- Maintain user's projects
- Maintain project's sub-projects
- Maintain sub-project's todo plannings(tasks)
- Maintain task's mood
- Maintain task's sub-tasks
- maintain labels
- Maintain project's collaborators. 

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

##### Project Link
Here, we keep links associated with the project like Github repo, and other resources.
- For now, documents and images can be kept in google drive and the link inserted into the `project Link` table.

```md
### Fields
- name: `str`
- url: `url`
- project_id: `NULL GenericForeignKey[Project, Sub-project, Global]`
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
- A mood can be added with a custom `name` and short `description`. This should be done either at the sub-project, project or global level.
- The field `belong_to` will be either the id of the project or sub-project. If null, then it's global to the user.

```md
### Fields
- name: `str`
- description: `NULL Text`
- user_id: `NULL User`
- belong_to: `NULL GenericForeignKey[Project, Sub-project, Global]`
- belong_to_text: `NULL ENUM(project, subproject, global`
```
###### Task Label
A task can be labeled so that they are easily grouped and identified
- A task can have at most 5 labels.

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
<img width="1345" alt="useCaseTodoPlanner" src="https://github.com/user-attachments/assets/31f9d121-49d1-4abb-83b9-88bc7faf88b7" />
