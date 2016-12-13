# Table of Contents

<!-- TOC -->

- [Table of Contents](#table-of-contents)
- [Boards](#boards)
    - [Doubtfire Backlog Board](#doubtfire-backlog-board)
    - [General Development](#general-development)
- [Workflow Processes](#workflow-processes)
    - [Prepare cards for a sprint](#prepare-cards-for-a-sprint)
    - [Progressing the card](#progressing-the-card)
        - [In Progress](#in-progress)
        - [In Testing](#in-testing)
        - [In Internal Review](#in-internal-review)
        - [In Open Pull Request](#in-open-pull-request)
        - [Done](#done)

<!-- /TOC -->

<a href="https://trello.com/doubtfire">
  <img alt="Trello Task Management" src="http://puu.sh/nrLdT/f1abbaa9db.png">
</a>

**[Trello](https://trello.com/doubtfire)** is an agile-based task management system used for asynchronous team communication and task management. This is where issue tracking, feature suggestions and enhancements are currently kept.

Our Trello workflow consists of multiple boards, explained below

# Boards

## Doubtfire Backlog Board

![The Doubtfire Backlog Board](http://puu.sh/nECeM/23c08e5cd9.png)

The **[Doubtfire Backlog Board](https://trello.com/b/0uh6AZdu/doubtfire-backlog)** is the *Product Backlog* for Doubtfire. It aims to outline all tasks in Doubtfire's backlog horizontally. Each column is described as thus:

1. **Inbox** - New general tasks people think of should be added here. Product owners will then prioritise them.
2. **Quick and Easy** - Quick and easy fixes for anyone to pick up
3. **Top Priority** - Tasks that need to be completed ASAP, such as critical bugs
4. **High Priority** - Tasks that need to be completed which have high importance, such as bugs
5. **Medium Priority** - Tasks that should be completed soon, such as new features or enhancements
6. **Low Priority** - Tasks that would be nice to have done eventually, such as small UI beautifications
7. **One Day** - Ideas that would be great to have _one day_ if we had the time, essentially tasks that are currently too out of scope
8. **Maybe...** - Ideas that are still being considered

## General Development

1. **Sprint Backlog** - Tasks involved over an upcoming time-fixed sprint moved from the Doubtfire Backlog board - essentially the current sprint backlog
2. **In Progress** - Tasks that are currently in progress. These tasks **must be assigned to whoever is working on them**
3. **In Testing** - Where relevant, tasks move into this column if unit or integration testing is needed on that task (e.g., a new API endpoint should have unit tests written). **These tasks should be assigned to whoever is writing the tests for the task**
4. **In Internal Review** - Tasks that are to be reviewed internally by another team member. **These tasks should be reassigned to the reviewer**
5. **In Open Pull Request** - Tasks that have been put into a Pull Request and assigned to a product owner for external code review. **These tasks should be reassigned to the external code reviewer**.
6. **Done** - When the task is merged into the `develop` branch (the Pull Request has been closed).

# Workflow Processes

This workflow is used to guide team members on how to use Trello for their day-to-day activities whilst working on Doubtfire.

The workflow also complements the Doubfire [Git Workflow](https://github.com/doubtfire-lms/doubtfire-api/blob/develop/CONTRIBUTING.md), meaning that all changes made will be pushed into the primary `develop` branch on the Doubtfire product workflow for improved continuous integration.

## Prepare cards for a sprint

In this step, team members will go to the [Doubtfire Backlog Board](https://trello.com/b/0uh6AZdu/doubtfire-backlog) and find (or create with the Product Owner's permission) tasks that are relevant for the current sprint.

Once they have found a card, they can move it directly to the [Helpdesk Ticketing System Board](https://trello.com/b/8a1k0Wud/helpdesk-ticketing-system)'s Sprint Backlog column. To do this, they can click on a card and them move it:

![Moving a card to the right board](http://puu.sh/nEyMP/ba9939d4b5.png)

## Progressing the card

Once the card is in the backlog on the Helpdesk Ticketing System Board, it will be progressed throughout the board (moved toward to the right hand side of the board) to describe its process by dragging and dropping it between columns:

![Dragging and dropping the card](http://puu.sh/nEyYd/665a9d8b88.png)

### In Progress

When the card is ready to start on, progress the card from the **Sprint Backlog** to the **In Progress** column.

It needs to be assigned to whoever is working on the card. To do so, click on the card and assign the task to a team member:

![Assign a member](http://puu.sh/nEzbg/332a021bd6.png)

### In Testing

If the card requires testing to be done, progress the task from **In Progress** to **In Testing**.

### In Internal Review

When the person working on the card thinks the card is ready, they should run a **code walkthrough** with someone else in the team.

Progress the task from **In Testing** or **In Progress** to **In Internal Review** and sit down together with the team member. Walk the other team member through both the *functionality* changes added, as well as the *code* that has been added. This ensures for optimal product quality and code quality by having a second set of eyes look over the code.

When the code review is over, remove the other team member from the members list of the card.

### In Open Pull Request

As through the Doubtfire [Git Workflow](https://github.com/doubtfire-lms/doubtfire-api/blob/develop/CONTRIBUTING.md#4-submitting-a-pull-request-pr-to-the-upstream-repository) a Pull Request should be submitted to the Product Owners (i.e., the `doubtfire-lms` repository) when ready for external review.

Progress the card to **In Open Pull Request** from **In Internal Review** when the pull request has been submitted and assign the Product Owner (e.g., Andrew Cain) to the card (if applicable).

### Done

Progress the card from **In Open Pull Request** to **Done** only once the changes made from the card have been merged and the Pull Request is closed. The assigned task member can be removed from the card at this point.
