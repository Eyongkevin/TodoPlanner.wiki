# Problem Statement
Are you obsessed about tasks planning and want to do things on time? but you don't have the means to pay for a tool? Then, **Todo Planner** is your friend.

## Functional Requirements
- CRUD project, Sub-project, Task, Sub-task, Category, Labels, Links
- Categorize sub-projects
- Label tasks
- Tick sub-task as completed or uncompleted 
- Track progress on projects, sub-projects, tasks and sub-tasks


# User stories
## Project
> A project is an individual or collaborative initiative that is carefully planned to achieve a particular aim.

- A user can create as many projects as possible.
- A project is considered complete if all the `sub-projects` created under the project are `done`.

#### User Stories
- As a `User`, I want to `create a project` so that I can keep track
- As a `User`, I want to `link resources` to the project so that I can keep track of specific project's resources.
- As a `User`, I want to `see progress for all portions of the project` for tracking and accountability

## Sub-Project
> A `sub-project` is a part of a project and aim at grouping related tasks of the project into smaller groups.

- A user can create as many sub-projects as possible
- A sub-project is considered complete if all the tasks created under it are done.
- A sub-project can be divided into various parts or categories called like; `frontend`, `backend`, `database`, `security`, `marketing`, etc.

#### User Stories
- As a `User`, I want to `create a sub-project` so that I can keep track of different sections of a project.
- As a `User`, I want to `link resources` to the sub-project so that I can keep track of specific sub-project's resources.
- As a `User`, I want to `label` it so that I can organize it.
- As a `User`, I want to `see progress for all portions of the sub-project` for tracking and accountability

## Task
> A task is the smallest entity of a project.

- A task can be created under a `sub-project`
- A task can have `key results` formatted such that the QA engineer can verify if a task was effectively completed.

#### User Story
- As a `User`, I want to `create a task` so that I can track a smaller portion or a sub-project
- As a `User`, I want to `link resources` to the sub-project so that I can keep track of specific tasks' resources
- As a `User`, I want to `change the mode` of the task so that I can track my progress on the task.
- As a `User`, I want to `add Key Results` to a task so that a QA engineer can access the task when it's on `Testing`.
- As a `User`, I want to `label` a task so that it is organized. 
- As a `User`, I want to `see progress for all portions of the task` for tracking and accountability

## Sub-Task
> A subtask is the smallest unit that makes up a Task.

- Subtasks are created at the Task level.
- A task can have as many subtasks as possible.
- Sub-tasks are ticked to show completeness or unticked to show incompleteness. 

#### User Stories
- As a `User`, I want to `create sub-tasks` so that I track the smallest portion of a task
- As a `User`, I want to `Tick as done` so that it indicates when I am done with this subtask.

## Related Parts
### Link
Here, we keep links associated with the project or sub-projects or task like Github repo, and other resources.
- For now, documents and images can be kept in google drive and the link inserted into the Link table.

### Task mood
A task will belong to one of the following moods by default.

- **Tasks**: All tasks to be done but not yet started working on.
- **Do Today**: Tasks to be completed today
- **In Progress**: Tasks currently working on
- **Testing**: Tasks currently on test either via unit test or manual test by a QA.
- **Done**: Tasks already completed
- **Stuck**: Tasks that couldn't be finished due to some issues.
- **Suspended**: Tasks that have been placed on hold or discontinued till further notice.


### Task Key result

This is an entity that the QA can draft to ensure proper manual testing. When a task is marked as `Testing` for example, the QA engineer can step in and do the manual test based on the drafted key results.


# Use Case
## Actor documentation
### Visitor

**Actor**: `A-Visitor`

**Actor Type**: `Secondary User`, Person. An actor who is visiting the system

**Actor Description**: This actor is a secondary role interacting with the system who has to register in order to become a `A-User`

**Actor Relationships**: This actor will interface with the following use cases:
- UC-Registration
- UC-Login

### User

**Actor**: `A-User`

**Actor Type**: `Primary User`, Person. An actor who representing a user of our system

**Actor Description**: This actor is a primary role interacting with the system in order to carry out all functionalities such as;

**Actor Relationships**: This actor will interface with the following use cases:
- UC-CRUDCategory
- UC-CRUDLink
- UC-CRUDLabel
- UC-CRUDMood
- UC-CRUDProject
- UC-CRUDSubProject
- UC-CategorizeSubProject
- UC-CRUDTask
- UC-LabelTask
- UC-ChangeTaskMood
- UC-CRUDSubTask
- UC-TickSubTask


## Use Case Documentation 

---
**Use Case Thumbnail**: UC-Registration

**Actors**: `A-Visitor`

**Use Case Description**: This use case deals with the registration of an actor so that they can login and act as a  `A-User`. Registration information include; `*username`, `*password`, `first_name`, `last_name`, `telephone number`, `*email address` ,`date of birth`, `Country/Region` and related details of the visitor like `Profession`. The visitor provides all the required details via a registration form and upon validation, the system save them in the database. An email to validate the entered email address may be sent to the visitor.

**Preconditions**: The person is a visitor(not yet registered)

**Postconditions**: The visitor is now registered and can login to become a A-User.

**Constraints**: A visitor can be registered only once with the same email, phone number, username because they are each unique elements

**UI Specification**: `UI-RegistrationForm`

___

**Use Case Thumbnail**: UC-Login

**Actors**: `A-Visitor`

**Use Case Description**: This use case deals with the signing in of an actor so that they can act as a `A-User`. Login information includes; `*username`, `*password`. The visitor provides all the required details via a login form and upon validation, the system admit them into the system as `A-User` by submitting a token.

**Preconditions**: The person is a visitor but had already registered(but not yet signed in)

**Postconditions**: The visitor is admitted as a `A-User`.

**Constraints**: The token will have an expiration date

**UI Specification**: `UI-LoginForm`

___

**Use Case Thumbnail**: UC-CRUDCategory

**Actors**: `A-User`

**Use Case Description**: This use case deals with performing CRUD operation on a `Category`. Categories are used to categorized a sub-project.

**Constraints**: The RUD operations can be performed on `A-User` owned categories.

**UI Specification**: `UI-CategoryForm`

___

**Use Case Thumbnail**: UC-CRUDLink

**Actors**: `A-User`

**Use Case Description**: This use case deals with performing CRUD operation on a `Link`. Links are use to attach resources to `Projects`, `Sub-projects` and `Tasks`.

**Constraints**: The RUD operations can be performed on `A-User` owned links.

**UI Specification**: `UI-LinkForm`

___

**Use Case Thumbnail**: UC-CRUDLabel

**Actors**: `A-User`

**Use Case Description**: This use case deals with performing CRUD operation on a `Label`. Labels are use to organize tasks.

**Constraints**: The RUD operations can be performed on `A-User` owned labels.

**UI Specification**: `UI-LabelForm`


___

**Use Case Thumbnail**: UC-CRUDProject

**Actors**: `A-User`

**Use Case Description**: This use case deals with performing CRUD operation on a `Project`

**Constraints**: The RUD operations can be performed on `A-User` owned projects.

**UI Specification**: `UI-ProjectForm`


___

**Use Case Thumbnail**: UC-CRUDSubProject

**Actors**: `A-User`

**Use Case Description**: This use case deals with performing CRUD operation on a `Sub-project`. A project can contain many sub-project, but a sub-project can only belong to one project.

**Constraints**: The RUD operations can be performed on `A-User` owned sub-project.

**UI Specification**: `UI-SubProjectForm`

___

**Use Case Thumbnail**: UC-CategorizeSubProject

**Actors**: `A-User`

**Use Case Description**: This use case deals with categorizing a sub-project. 

**Constraints**: A sub-project can have a maximum of 5 categories

**UI Specification**: `UI-CategorizeSubProjectInput`

___

**Use Case Thumbnail**: UC-CRUDTask

**Actors**: `A-User`

**Use Case Description**: This use case deals with performing CRUD operation on a `Task`. A task can belong to only one Sub-project, whereas a sub-project can contain many tasks. 

**Constraints**:The RUD operations can be performed on `A-User` owned task.

**UI Specification**: `UI-TaskForm`

___

**Use Case Thumbnail**: UC-LabelTask

**Actors**: `A-User`

**Use Case Description**: This use case deals with labeling a task. 

**Constraints**: A task can have a maximum of 10 labels

**UI Specification**: `UI-LabelTaskInput`

___

**Use Case Thumbnail**: UC-ChangeTaskMood

**Actors**: `A-User`

**Use Case Description**: This use case deals with changing the mood of a task. 

**Constraints**: 
 - Moods are provided by the system and can't be created by an `A-User`
 - A task can belong to only one mood at any point in time.

___

**Use Case Thumbnail**: UC-CRUDSubTask

**Actors**: `A-User`

**Use Case Description**: This use case deals with performing CRUD operation on a `sub-task`. A sub-task can belong to only one task, whereas a task can contain many sub-tasks. 

**UI Specification**: `UI-SubTaskForm`


___

**Use Case Thumbnail**: UC-TickSubTask

**Actors**: `A-User`

**Use Case Description**: This use case deals with ticking a `sub-task` to indicate its completeness or unticking to indicate its incompleteness.  

**Constraints**: A `sub-task` can either be ticked or unticked. 

**UI Specification**: `UI-SubTaskTickButton`


## Use Case Diagram

![useCase](https://github.com/user-attachments/assets/9069ad61-77e2-42c8-bc19-bf8b33bd3f07)

