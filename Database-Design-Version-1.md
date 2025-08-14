# TodoPlanner

## Mission Statement
#### Statement 1
The purpose of the TodoPlanner database is to store project planning data and provide information that supports efficient and effective project planning and execution.
#### Statement 2
The purpose of the TodoPlanner database is to maintain the data that we need to support the efficient and effective planning and execution of projects.

## Mission Objectives
- Maintain user information
- Maintain projects planning
- Keep track of project execution


## Database Analysis
Here, we will analyze the [old system](https://github.com/Eyongkevin/Todo-App---PERN-Stack) and other existing systems in order to develop the new database.

### Old System
#### UI

<img width="700" alt="old_ui" src="https://github.com/user-attachments/assets/8be857ae-0d2d-4a99-901c-d9a980026b4c" />

#### Database Tables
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

- The `Mood` has 4 states while our new system will have 7 states. The 4 states of the old system all feature in the new system.
- The `todo` table defines the `Task` table in the new system. For now, I think all attributes will make it to the Preliminary field list.
- The `todochecklist` table defines the `SubTask` table in the new system. The `task` attribute will be renamed `description`. The `color` attribute will definitely make the subtasks look presentable.

#### Conclusion
The database contains two important sections of our new system, `Task`, and `SubTask`. Most of the attributes of these tables will make it to the Preliminary field list. For the new system, we will refine the exising tables add more tables to support `Projects`, `SubProjects, `Links`, `Categories`, `Labels`, etc.


### New System
#### Identify Classes from the Use Case Documentation

___
##### Use Case
This use case deals with the registration of an **actor** so that they can **login** in the **system** and act as a  **A-User**. Registration information include; **username**, **password**, **first_name**, **last_name**, **telephone number**, **email address** ,**date of birth**, **Country/Region** and related details of the visitor like **Profession**. The **visitor** provides all the required details via a registration form and upon validation, the system save them in the database. An email to validate the entered email address may be sent to the visitor.

`Preconditions`: The person is a visitor(not yet registered)

`Postconditions`: The visitor is now registered and can login to become a A-User.

`Constraints`: A visitor can be **registered** only once with the same email, phone number, username because they are each unique elements

##### Nouns
- actor
- A-User
- login
- username
- password
- first_name
- last_name
- telephone number
- email address
- date of birth
- country/region
- profession
- visitor
- system
- registered

###### Conclusion
- `Actor`, `Visitor` and `A-User` are the same for this system. 
- `System` refers to a combination of classes and components. So, it will not be modeled
- `username`, `password`, `first_name`, `last_name`, `telephone number`, `email address`, `date of birth`, `country/region`, `profession` looks like attributes of the actor. **NB**: More could be added.
- `registered` could  represent a `noun` or `verb`. In this context, the actor registers. So, I think it'll be a verb. So, won't be modeled.
- In some implementations, `Login` is modeled with fields like `username`, and `password` and it's kept separate from the `User` model, and its main purpose is to handle login in of the actor. 

###### Documenting User class

| Class Element   | Corresponding Description. |
|:----------------|:--------------------------|
| Class Name       | User                       |
| Description      | represents details of a user in our Todo Planner system|
| Relationship     |                            |
| Attributes       | username, password, first name, last name, telephone number, email, date of birth, country/region, profession, created date, modified date |
| Responsibilities | To manage all details of the user and plan projects in the system |
| Business rules.  | A user needs to be authenticated before planning with the system. |
| Complexity       | Medium |
___
##### Use Case
This use case deals with performing CRUD operation on a **Category**. Categories are used to categorized a **sub-project**.

`Constraints`: The RUD operations can be performed on A-User owned categories.

##### Nouns
- Category
- SubProject

###### Conclusion
- `Category` and `SubProject` will be modeled 
- No concise information regarding their attributes.

###### Documenting Category and SubProject class
**Category**

| Class Element   | Corresponding Description. |
|:----------------|:--------------------------|
| Class Name       | Category                 |
| Description      | Represents a division or grouping of sub-projects regarded as having particular shared characteristics.|
| Relationship     | This class relates to the sub-projects by grouping them                           |
| Attributes       |  name, color, created date, modified date|
| Responsibilities | To manage all details of the grouping of sub-projects in a project |
| Business rules.  |  |
| Complexity       | Small |

**SubProject**

| Class Element   | Corresponding Description. |
|:----------------|:--------------------------|
| Class Name       | SubProject                 |
| Description      | Represents a smaller, more focused component of a larger project|
| Relationship     | A Sub-project is created under a Project and contains zero or more tasks. A project can have links to external resources|
| Attributes       |  name, description, start date, end date, created date, modified date|
| Responsibilities | To manage all details of the more focused component of a project|
| Business rules.  |  A SubProject is considered done if all its tasks are completed. A sub-project can have a max of 5 categories and 10 links|
| Complexity       | Medium |
___

##### Use Case
This use case deals with performing CRUD operation on a **Link**. Links are use to attach **resources** to **Projects**, Sub-projects and **Tasks**

##### Nouns
- Link
- Resource
- Project
- Task

###### Conclusion
- `Link`, `Project`, and `Task` will be modeled
- No information yet regarding their attributes
- `Resource` is external to the system. So, it won't be modeled. 

###### Documenting Link, Project and Task class
**Link**

| Class Element   | Corresponding Description. |
|:----------------|:--------------------------|
| Class Name       | Link                 |
| Description      | Represents external resources used to support in the planning and execution of a project|
| Relationship     | Resources can be linked to a Project, SubProject and Task|
| Attributes       |  name, url, created date, modified date|
| Responsibilities | To manage all details of the connection between external resources and the different components of the system|
| Business rules.  |  |
| Complexity       | Small |

**Project**

| Class Element   | Corresponding Description. |
|:----------------|:--------------------------|
| Class Name       | Project                 |
| Description      | Represents an individual or collaborative initiative that is carefully planned to achieve a particular aim|
| Relationship     | A Project can contain zero or more sub-projects. Also, external resources can be linked to a Project|
| Attributes       |  name, description, start date, end state, created date, modified date|
| Responsibilities | To manage all details of a Project|
| Business rules.  | A project is considered done if all its sub-projects are completed. A project can have a max of 10 links |
| Complexity       | Medium |


**Task**

| Class Element   | Corresponding Description. |
|:----------------|:--------------------------|
| Class Name       | Task                 |
| Description      | Represents the smallest entity of a sub-project.|
| Relationship     | A Task belongs to a sub-project and can be labeled. Also, external resources can be linked to a Project|
| Attributes       |  name, description, status, priority, due date, color, created date, modified date|
| Responsibilities | To manage all details of a Task|
| Business rules.  |  If a task has sub-tasks, then it can be set to `Testing` or `Done` mood only if all its sub-tasks are completed. A task can have a max of 10 links, 10 labels and 10 key results |
| Complexity       | Medium |
___

##### Use Case
This use case deals with performing CRUD operation on a **Label**. Labels are use to organize tasks.
##### Nouns
- Label

###### Conclusion
- `Label` will be modeled
- No information yet regarding its attributes

###### Documenting Label class

| Class Element   | Corresponding Description. |
|:----------------|:--------------------------|
| Class Name       | Label                 |
| Description      | Represents the classification and organization of tasks |
| Relationship     | A Label can be used to organize tasks|
| Attributes       | name, color, created date, modified date|
| Responsibilities | To manage all details of a Label|
| Business rules.  |   |
| Complexity       | Small |
___


##### Use Case
This use case deals with performing CRUD operation on a **sub-task**. A sub-task can belong to only one task, whereas a task can contain many sub-tasks.
##### Nouns
- SubTask

###### Conclusion
- `SubTask` will be modeled
- No information yet regarding its attributes

###### Documenting SubTask class
| Class Element   | Corresponding Description. |
|:----------------|:--------------------------|
| Class Name       | SubTask                 |
| Description      | Represents the smallest unit that makes up a Task|
| Relationship     | A sub-task belongs to a Task|
| Attributes       | name, done, color, created date, modified date|
| Responsibilities | To manage all details of a SubTask|
| Business rules.  |   |
| Complexity       | Small |
___

##### Use Case
This use case deals with performing CRUD operation on a Task. A task can belong to only one Sub-project, whereas a sub-project can contain many tasks. **Key Results** can be attached to a task for the **QA** to evaluate.
##### Nouns
- KeyResult
- QA

###### Conclusion
- `KeyResult` will be modeled 
- Only the project owner(User) will be modeled, and the User can take any role, including `QA`

###### Documenting SubTask class
| Class Element   | Corresponding Description. |
|:----------------|:--------------------------|
| Class Name       | KeyResult                 |
| Description      | Represents a measurable outcome that indicates whether a task has been successfully completed and to what extent it has achieved its goal.|
| Relationship     | A key-result belongs to a Task|
| Attributes       | name, description|
| Responsibilities | To manage all details of a SubTask|
| Business rules.  |   A QA will evaluate the task against the key results and determine if it was completed successfully or not.|
| Complexity       | Small |
___

##### Use Case
This use case deals with ticking a sub-task to indicate its completeness or unticking to indicate its incompleteness.

`Constraints`: A sub-task can either be **ticked** or **unticked**.
##### Nouns
- tick
- untick

###### Conclusion
- `ticked` and `unticked` looks like a property of the `SubTask` that indicates if a sub-task in a list has been dealt with or not.
- In the old system, we had `done` that represented the same logic. We will maintain the old name.
___

### Class Diagram
<img width="1756"  alt="classDiagram" src="https://github.com/user-attachments/assets/dacbfc08-e331-4d6f-a9d0-c7ac33c6c0ec" />



