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

“A task cannot have more than 20 sub-tasks.”.

context Task
inv MaxSubtasks:
    self.subtasks->size() <= 20

-------------------------------------------

“The number of open tasks without a due date should not exceed 50.”

context System
inv MaxOpenTasks:
    self.tasks->select(t |
        t.status = Status::OPEN and t.dueDate = null
    )->size() <= 50

-----------------------------------------

“The limit for open tasks for each collaborator category is a positive integer.”
(i.e. Senior collaborators are limited to 2 open tasks.)

context Collaborator
inv OpenTaskLimt
  self.openTaskLimit > 0

-----------------------------------------

“No collaborator must be overloaded”. (the number of assigned tasks that are
open should not exceed the limit.)

context Collaborator
inv NoOverload:
    self.assignedTasks->select(t | t.status = Status::OPEN)->size()
    <= self.openTaskLimit