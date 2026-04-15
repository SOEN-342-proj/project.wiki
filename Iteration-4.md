# Iteration 4 – Final Delivery, State Machine & Demo Video

## Demo Video

A demonstration video of the final version of the project is available below:

<a href="https://youtu.be/RMYXxyWHsCI">
  <img src="https://github.com/user-attachments/assets/b75882e3-29d6-46a0-98f3-a8bcc570e978"
       alt="SOEN 342 Task Manager Demo Video"
       width="500">
</a>

## Updated Domain Model
The domain model was updated to reflect the final structure of the system.

<img src="https://raw.githubusercontent.com/SOEN-342-proj/project/main/Artefacts/Iteration%204/DomainModelUpdated.png" width="400">

## Updated UML Class Diagram

The UML class diagram was updated to reflect the final structure and relationships between the classes in the system.

<a href="https://raw.githubusercontent.com/SOEN-342-proj/project/main/Artefacts/Iteration%203/ClassDiagram.png">
  <img src="https://raw.githubusercontent.com/SOEN-342-proj/project/main/Artefacts/Iteration%203/ClassDiagram.png" width="1000">
</a>

## UML State Machine
The UML protocol state machine below illustrates the behavior of the task in the final version of the system.

<a href="https://raw.githubusercontent.com/SOEN-342-proj/project/main/Artefacts/Iteration%204/UML%20StateMachine.png">
  <img src="https://raw.githubusercontent.com/SOEN-342-proj/project/main/Artefacts/Iteration%204/UML%20StateMachine.png" width="900">
</a>
## OCL Constraints

The following OCL constraints define important business rules for the task management system.

### 1. Maximum Number of Subtasks
A task cannot have more than 20 subtasks.

```ocl
context Task
inv MaxSubtasks:
    self.subtasks->size() <= 20

-------------------------------------------

context System
inv MaxOpenTasks:
    self.tasks->select(t |
        t.status = Status::OPEN and t.dueDate = null
    )->size() <= 50

-----------------------------------------

context Collaborator
inv OpenTaskLimit:
    self.openTaskLimit > 0

-----------------------------------------

“No collaborator must be overloaded”. (the number of assigned tasks that are
open should not exceed the limit.)

context Collaborator
inv NoOverload:
    self.assignedTasks->select(t | t.status = Status::OPEN)->size()
    <= self.openTaskLimit