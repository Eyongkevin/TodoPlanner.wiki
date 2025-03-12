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

##### Sub-project
A sub-project is a part of a project and aim at grouping related tasks of the project into smaller groups.
- A user can create as many sub-projects as possible
- A sub-project is considered complete if all the tasks created under it are done.

##### Tasks
A task is the smallest entity of a project.
- A task may be created under a sub-project or a project(that is, belong to no sub-project)
- A task can have key results formatted such that the QA engineer can verify if a task was effectively completed.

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

###### Task Label
A task can be labeled so that they are easily grouped and identified
- A task can have at most 5 labels.

###### Task Key result
This is an entity that the QA can draft to ensure proper manual testing. When a task is marked as `Testing` for example, the QA engineer can step in and do the manual test based on the drafted key results.