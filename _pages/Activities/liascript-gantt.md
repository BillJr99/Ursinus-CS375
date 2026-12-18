<!--
author:   William Mongan
language: en
narrator: US English Male

comment: Render with https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS375/gh-pages/_pages/Activities/liascript-gantt.md

link:   https://cdn.jsdelivr.net/gh/BillJr99/Ursinus-Boilerplate-Assets@main/css/liascript-custom.css?v=2025-08-23-4
        https://fonts.googleapis.com/css2?family=Lexend+Deca&display=swap

-->
# Task Dependencies: Gantt Charts and the Critical Path

A plan is only useful if it says who does what and in which order. Today we estimate how long tasks take, find the critical path, and turn a kanban board into a Gantt chart.

**By the end of today you can:**

- Explain the critical path
- Estimate task duration from optimistic, normal and pessimistic guesses
- Plan a timeline from time estimates and dependencies
- Turn GitHub issues and a Projects board into a Mermaid Gantt chart
- Give every task exactly one owner

<details><summary>Speaker notes</summary>

Teams use this deck for the requirements report: the Gantt chart goes in it. Do the estimate table first. The GitHub part is a walk-through that teams repeat on their own project.

</details>

## Estimating a Task

The expected time for a task weights three guesses: optimistic (O), normal (M) and pessimistic (P). The formula is TE = (O + 4M + P) / 6.

| Activity | Predecessor | O | M | P | TE |
|---|---|---|---|---|---|
| a | none | 2 | 4 | 6 | 4.00 |
| b | none | 3 | 5 | 9 | 5.33 |
| c | a | 4 | 5 | 7 | 5.17 |
| d | a | 4 | 6 | 10 | 6.33 |
| e | b, c | 4 | 5 | 7 | 5.17 |
| f | d | 3 | 4 | 8 | 4.50 |
| g | e | 3 | 5 | 8 | 5.17 |

Times are in days. Data from [Wikipedia: Gantt chart](https://en.wikipedia.org/wiki/Gantt_chart), [CC BY-SA](https://en.wikipedia.org/wiki/Wikipedia:Text_of_Creative_Commons_Attribution-ShareAlike_3.0_Unported_License). The chart below is by Dbsheajr at the English-language Wikipedia, CC BY-SA 3.0, [via Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Pert_example_gantt_chart.gif).

![Pert example Gantt chart](https://commons.wikimedia.org/w/index.php?title=Special:Redirect/file/Pert_example_gantt_chart.gif) See also [Beta distributions and task scheduling](https://en.wikipedia.org/wiki/Beta_distribution#Project_management:_task_cost_and_schedule_modeling).

**Do:** Check three rows of the TE column with the formula.

**Discuss:** What decides whether a task is on the critical path?

<details><summary>Speaker notes</summary>

The critical path is the longest chain of dependent tasks. A delay on it delays the whole project, and a delay off it may not. Have teams find the chain a, c, e, g in this table and add its times.

</details>

## From Issues to a Board

Every row of a Gantt chart starts as a GitHub issue. For each task:

1. In your repository, click **Issues**, then **New issue**.
2. Give it a short, action-oriented title, such as "Implement login endpoint".
3. In the description, write the estimate and the issues it depends on, such as "Blocked by #3".
4. Name exactly one teammate in **Assignees**. A task with no owner tends not to get done. A task with two owners tends to get done twice, differently.

Then click **Projects**, then **New project**, and pick the **Board** template. Add each issue to the board. The columns are Todo, In Progress and Done. GitHub Projects also has a **Roadmap** view that draws a timeline if you add **Start date** and **Target date** fields.

**Discuss:** What is a kanban board? Why track work this way, and not only in a chart? See [GitHub Projects documentation](https://docs.github.com/en/issues/planning-and-tracking-with-projects).

<details><summary>Speaker notes</summary>

A kanban board shows work as cards that move through columns, so the whole team sees what is in flight. Asana and Trello do the same job.

</details>

## From the Board to Mermaid

Mermaid is a text language for diagrams, and GitHub draws it inside Markdown. Each issue becomes one task line. Here is the board for a small team building a course-scheduling app:

| Issue | Title | Assignee | Estimate | Depends on |
|---|---|---|---|---|
| #1 | Design database schema | Alice | 4 days | none |
| #2 | Implement login endpoint | Bob | 5 days | #1 |
| #3 | Build course listing page | Carol | 5 days | #1 |
| #4 | Sprint 1 demo and retrospective | All | 1 day | #2, #3 |
| #5 | Implement enrollment endpoint | Bob | 5 days | #2 |
| #6 | Build enrollment page | Carol | 4 days | #3, #5 |
| #7 | Write user acceptance test scripts | Alice | 3 days | #4 |
| #8 | Sprint 2 demo and retrospective | All | 1 day | #6, #7 |

Paste this into any Markdown file on GitHub, such as your README:

```mermaid
gantt
    title Course Scheduler: Sprints 1 and 2
    dateFormat YYYY-MM-DD
    excludes weekends

    section Alice
    Design database schema (#1)       :done, t1, 2025-02-03, 4d
    Write acceptance test scripts (#7):t7, after t4, 3d

    section Bob
    Implement login endpoint (#2)     :active, t2, after t1, 5d
    Implement enrollment endpoint (#5):t5, after t2, 5d

    section Carol
    Build course listing page (#3)    :active, t3, after t1, 5d
    Build enrollment page (#6)        :t6, after t3 t5, 4d

    section Whole Team
    Sprint 1 demo (#4)                :milestone, t4, after t2 t3, 1d
    Sprint 2 demo (#8)                :milestone, t8, after t6 t7, 1d
```

**Discuss:** Match each line of the chart to a row of the table. What does `after t3 t5` mean for task `t6`?

<details><summary>Speaker notes</summary>

Point out four things. Each section is a person, so the chart is also a work plan. Dependencies use `after`, copying the Depends on column, so the critical path is the longest chain of `after` links. Issue numbers tie each row to its card. The words done, active and milestone mark status. See the [Mermaid Gantt syntax](https://mermaid.js.org/syntax/gantt.html).

</details>

## Keep Them in Sync

The board is the living view, and cards move daily. The Gantt chart is the scheduled view, with dates and dependencies. At each sprint boundary, mark finished tasks `done` and reschedule anything that slipped. Note whether the slip touches the critical path, and bring it to your standup.

**Do:**

1. Create a GitHub Projects board for your project. Add issues for your first two sprints, with exactly one owner on each.
2. Write a Mermaid Gantt chart in your README: one section per teammate, an issue number on every task, and `after` dependencies that match the issues.
3. Find the critical path. Which person owns the most critical-path tasks? Would moving any task shorten the schedule?

<details><summary>Speaker notes</summary>

Your requirements report needs a Gantt chart with an owner on every task, either one section per person or an assignee column in a task table. Unowned tasks count as unplanned work. Optional tools: the [Online Gantt Chart Creator](https://www.onlinegantt.com/#/gantt).

</details>
