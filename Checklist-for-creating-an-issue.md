# Checklist for creating an issue
## All Issues
- [X] Title: 
  - [X] Use title case (start with an uppercase letter but don't finish with a ".").
  - [X] Use full imperative sentences that start with a verb (e.g., "Fix bug that causes problem").
  - [X] Be concise but as unambiguous as possible so that as much information can be gleaned from seeing title alone.
- [X] Description:
  - [X] Include a thorough description.
  - [X] Include any relevant links.
  - [X] Use formatting when appropriate: headers, lists, horizontal rules.
  - [X] Use checkboxes if the issue can be broken up into subunits in some-way (see also "sub-issues" below).
  - [X] Include use-cases if there are any.
- [X] Assign the issue to someone (optional in the case of an Epic, or Tasks of type "Improvement" that are not part of an Epic; see below). Assign to the person who will act on the issue (this can be you).
- [X] Add labels (optional but recommended). For example, add "quick" if the task will take less than a day and/or "urgent" if the task must be done in the next two weeks.
- [X] Add a type to the issue. Add "Epic" if the task needs to be prioritised at the Backlog Refinement meeting; one of the other types otherwise.
- [X] Add the issue to either the Tasks (or Epics if type=Epic) project (this is partially automated and will be fully automated soon(ish)).
- [X] Add the issue to other project(s) if appropriate.
- [X] Change the status (in project) if appropriate (e.g., change to "In Progress" if being worked on straight away).
- [X] Add a Deadline if there is one.
- [X] Add the task to a Sprint (optional, although add to current sprint if the task is worked on straight away). 
- [X] Add an owner to the issue (often it will be you) under the Tasks project or the Epics (see below).
- [X] Add the task to a Milestone if it belongs to one (e.g., "release XX" if it planned for the next release of laji.fi or "Priodiversity" if it is part of the Priodiversity project.
- [X] Add the task to a parent issue if it belongs to one (e.g., add the task to an "Epic" issue if appropriate).
## Epics
- [X] If the task needs to be prioritised in a Backlog Refinement meeting (it is a large task with subtasks or it is unknown how large it is). it should be given the type "Epic".
- [X] Epics are added to the "Epics" project board.
- [X] The status of a new Epic should be set to "New/Needs Prioritising" in the "Epics" project.
- [X] Epics can have sub-issues assigned to them that are of one or more of the non-Epic task types. Sub-issues can be created from checkboxes in the epic description if there are any.
- [X] If the epic contains any "feature" type tasks it should preferably include "user stories" in the description.
***
Apart from an informative title and description other fields for Epics are initially optional and can be added at Backlog Refinement or Scrum meetings. 
## Tasks
- [X] Tasks are any issue that is not an epic and should be given the type: Chore, Improvement, Refactor, Feature, or Bug.
- [X] Tasks should be added to the "Tasks" project"
- [X] Bugs:
  - [X] Bugs should have their status set to "Backlog" (or "In Progress" if work begins immediately).
- [X] Improvements:
  - [X] Improvements that are not part of Epics can be left unassigned and...
  - [X] if ready to be developed can have their status set to "Backlog". They can then be picked and self-assigned by developers when they are ree during a sprint.
- [X] Other Tasks:
  - [X] All other tasks should initially enter the Tasks project with status "New/Needs Prioritising".

# Lifecycle of an Epic
```mermaid
flowchart TD
  CI((Create Issue)) --> |Set type to _Epic_| SNP[/"Status: New/Needs Prioritising"\]
  subgraph EB [EPICS BOARD]
    subgraph BR [Backlog Refinement Meeting]
      SNP -->|Maybe worked on in future| IB[/Status: Icebox\] 
      SNP -->|Set priority level| P[Priority Set]
      SNP -->|Not an Epic| T[Set to Task type]
    end
    IB -->|If reassessed| SNP
    subgraph SCRM [Scrum Meeting]
      P --->|Maybe worked on in future| IB
      P -->|Will be worked on| NU[/Status: Next Up\]
      NU -->|Needs planning| PLN[/Status: Planning\]
      PLN -->|Development starts| D[/Status: In Development\]
    end
  end
```
