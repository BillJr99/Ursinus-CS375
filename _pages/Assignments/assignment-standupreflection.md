---
layout: assignment
permalink: /Assignments/StandupReflection
title: "CS375: Software Engineering - Weekly Standup Reflection"


info:
  coursenum: CS375
  points: 10
  purpose: "Keep the team in sync each week and make your own work and plans visible, so problems show up early while they are cheap to fix."
  goals:
    - "To self-reflect upon your individual contributions to the group"
    - "To plan individual and group activities for the upcoming sprint"
    - "To ensure that work aligns with your Gantt chart and does not overlap the efforts of another."
    - "To document each weekly standup meeting with minutes that record attendance and each member's progress, plans, and blockers"

  first_draft:
    description: "A short first draft, scored 1 to 3 in each category. Submit it by its due date and use the feedback in your final draft."
    rubric:
      - description: "Individual reflection"
        one: "Your reflection is missing, or it lists tasks without reflecting on them"
        two: "Your reflection covers prior work and next plans, but not challenges or development"
        three: "Your reflection covers prior sprint work, next sprint plans, challenges, and areas for development"
      - description: "Standup minutes and attendance"
        one: "You submit no minutes"
        two: "Your minutes lack attendance, or they lack each member's progress, plans, and blockers"
        three: "Your minutes list attendance, every member's progress, plans, and blockers, the schedule check, and the action items"
      - description: "Kanban screenshot and Gantt alignment"
        one: "You include no Kanban screenshot"
        two: "You include a screenshot, but it does not match the Gantt tasks"
        three: "Your screenshot shows the Gantt tasks and their current state, with a point person for each task"
      - description: "Submitted on time"
        one: "Submitted more than 4 days after the due date, or not at all"
        two: "Submitted 1 to 4 days after the due date"
        three: "Submitted on or before the due date"
      - description: "Files and organization"
        one: "You are missing most required items (reflection, the minutes file, and the Kanban screenshot), or the layout is hard to follow"
        two: "You included most items (reflection, the minutes file, and the Kanban screenshot), but some clutter (unrelated files and old copies) or an unclear layout remains"
        three: "You included every item (reflection, the minutes file, and the Kanban screenshot) in a clear order, with nothing extraneous (unrelated files and old copies)"
      - description: "Naming"
        one: "Your names are generic (for example final2, untitled, or doc1) and follow neither the names the assignment specifies (one Markdown file per week in the minutes/ folder, named by its date) nor a consistent convention"
        two: "Some of your names follow the names the assignment specifies (one Markdown file per week in the minutes/ folder, named by its date) or a consistent convention you chose, and others are generic"
        three: "Every name follows the names the assignment specifies (one Markdown file per week in the minutes/ folder, named by its date) or, where the assignment specifies none, a reasonable convention you chose and applied consistently"
  rubric:
  - weight: !!int "10"
    description: "Contributions in the prior sprint (item 1)"
    preemerging: "Your prior contributions are missing, or too vague to tell what you did"
    beginning: "You list your prior contributions in general terms, and they overlap with what another member claims"
    progressing: "Your prior contributions are specific and do not overlap with others, but you do not tie them to Gantt or issue numbers"
    proficient: "Your prior contributions are specific, tie to Gantt chart tasks or issue numbers, do not overlap with another member's, and are on schedule, or a documented group revision explains the change"
  - weight: !!int "9"
    description: "Planned contributions for the upcoming sprint (item 2)"
    preemerging: "You give no plan for the next sprint"
    beginning: "Your plan overlaps with the contributions of another member"
    progressing: "Your plan overlaps with others only in minor ways that a standup can resolve"
    proficient: "Your plan is specific, ties to Gantt chart tasks, does not overlap with the contributions of another member, and fits the project schedule"
  - weight: !!int "5"
    description: "Technical challenges (item 3)"
    preemerging: "You mention no technical challenges and do not say that there are none"
    beginning: "You list challenges without saying how they block your plan"
    progressing: "You describe the challenges and how they affect your planned contributions"
    proficient: "You describe the challenges thoughtfully, with how they affect your plan and what you tried or will try"
  - weight: !!int "5"
    description: "Personal and professional development (item 4)"
    preemerging: "You name no area for development"
    beginning: "You name an area in general terms"
    progressing: "You name an area and how it would help you meet your plan"
    proficient: "You name areas for development, each with a specific step you will take to meet your planned contributions on schedule"
  - weight: !!int "5"
    description: "Prototype status (item 5)"
    preemerging: "You do not address the sprint's prototype"
    beginning: "You say whether you produced a prototype, with no detail"
    progressing: "You describe the prototype, or why you have none"
    proficient: "You describe the prototype or the synthesis of existing prototypes, what it demonstrates, and how you polished it or what remains"
  - weight: !!int "8"
    description: "Kanban screenshot (item 6)"
    preemerging: "You include no Kanban screenshot"
    beginning: "You include a screenshot, but it does not show the Gantt chart tasks"
    progressing: "Your screenshot shows the Gantt tasks and their current states"
    proficient: "Your screenshot shows the Gantt chart tasks with their current states and a point person, or you state that the Gantt chart assigns none"
  - weight: !!int "5"
    description: "Alignment with the Gantt chart schedule"
    preemerging: "Your reflection does not refer to the Gantt chart"
    beginning: "You mention the Gantt chart, but the work you describe is off schedule and you do not explain why"
    progressing: "Your work is mostly on schedule, or you explain the delay"
    proficient: "Your work is on schedule, or you document a group-led revision to the schedule and link the revised Gantt chart"
  - weight: !!int "5"
    description: "Attendance record in the standup minutes"
    preemerging: "You record no attendance"
    beginning: "You record attendance for some members, or you do not mark absences"
    progressing: "You list every member as present or absent"
    proficient: "You list every member as present or absent, mark asynchronous answers as such, and note members who sent no answers"
  - weight: !!int "7"
    description: "Per-member progress, plans, and blockers"
    preemerging: "Your minutes do not record what members did, will do, or are blocked by"
    beginning: "You record updates for fewer than half the members"
    progressing: "You record progress, plans, and blockers for most members"
    proficient: "You record progress since the last standup, plans before the next, and blockers (or none) for every member, tied to Gantt or issue numbers"
  - weight: !!int "3"
    description: "Schedule check and action items with owners"
    preemerging: "You record no schedule check or action items"
    beginning: "You record a schedule check or action items, but not both"
    progressing: "You list a schedule check and action items, but some action items have no owner or date"
    proficient: "You record a schedule check against the Gantt chart and action items, each with an owner and due date"
  - weight: !!int "10"
    description: "Revision from the first draft"
    preemerging: "No sign that the first-draft feedback was read, and the revision does not mention it."
    beginning: "The feedback is mentioned, but the revision changes little."
    progressing: "The revision changes things in response to the feedback, and a short note says what changed and why."
    proficient: "The revision responds to the feedback throughout, and a short reflection says what changed, what did not, and why."
  - weight: !!int "5"
    description: "Submitted on time"
    preemerging: "The submission arrived after the deliverable closed (10 days past the due date, or in finals week), or never arrived, so it earns no credit"
    beginning: "The submission arrived 5 to 10 days after the due date, so the late penalty of 10% per day is at least 50%"
    progressing: "The submission arrived 1 to 4 days after the due date, so the late penalty of 10% per day applies"
    proficient: "The submission is time-stamped on or before the due date and time, with no late penalty"
  - weight: !!int "4"
    description: "Submission logistics"
    preemerging: "Nothing is in the place the course names for the weekly reflection, or the grader cannot open what was submitted"
    beginning: "You submitted something, but it is in the wrong place or format, or several of these checks fail: one set of group minutes is submitted by the scrum lead along with your own reflection, the minutes link opens, and the right week is submitted"
    progressing: "You submitted in the place the course names for the weekly reflection, with at most one small slip in these checks: one set of group minutes is submitted by the scrum lead along with your own reflection, the minutes link opens, and the right week is submitted"
    proficient: "You submitted once, in the place the course names for the weekly reflection, and every check passes: one set of group minutes is submitted by the scrum lead along with your own reflection, the minutes link opens, and the right week is submitted"
  - weight: !!int "5"
    description: "Documentation"
    preemerging: "You wrote no minutes or reflection, so a reader cannot follow your work"
    beginning: "Your minutes and reflection exist, but several parts of this standard are missing or unclear: the minutes follow the template with date, scrum lead, attendance, updates, schedule check, and action items; the reflection answers each numbered prompt"
    progressing: "Your minutes and reflection meet most of this standard, with one or two gaps or unclear steps: the minutes follow the template with date, scrum lead, attendance, updates, schedule check, and action items; the reflection answers each numbered prompt"
    proficient: "Your minutes and reflection meet all of this standard, so a reader who has never seen the work can follow it without asking you: the minutes follow the template with date, scrum lead, attendance, updates, schedule check, and action items; the reflection answers each numbered prompt"
  - weight: !!int "4"
    description: "All required files included"
    preemerging: "You are missing most of the required items: your reflection, the week's minutes file, and the Kanban screenshot"
    beginning: "You are missing several required items, or they will not open: your reflection, the week's minutes file, and the Kanban screenshot"
    progressing: "You included all but one required item, and each one opens: your reflection, the week's minutes file, and the Kanban screenshot"
    proficient: "You included every required item, and each one opens: your reflection, the week's minutes file, and the Kanban screenshot"
  - weight: !!int "3"
    description: "Nothing extraneous"
    preemerging: "Your submission is cluttered with unrelated material (minutes from other weeks, drafts, or unrelated screenshots), or it contains a secret or password"
    beginning: "Your submission includes several unneeded items (minutes from other weeks, drafts, or unrelated screenshots), or old and duplicate copies sit beside the final version"
    progressing: "Your submission includes one or two unneeded items (minutes from other weeks, drafts, or unrelated screenshots), and no secrets"
    proficient: "Your submission includes only what the assignment asks for. It has none of these: minutes from other weeks, drafts, or unrelated screenshots. It has no duplicates or old copies and no secrets."
  - weight: !!int "4"
    description: "Organization"
    preemerging: "Your submission has no visible structure, so the grader must hunt for each part"
    beginning: "Your submission has some structure, but the order is illogical or the formatting changes from section to section"
    progressing: "Your submission follows a sensible order with headings or folders, with a few inconsistencies"
    proficient: "Your submission follows the order the assignment lists, with clear headings or folders and consistent formatting throughout"
  - weight: !!int "3"
    description: "Naming"
    preemerging: "Your names follow neither the names the assignment specifies (one Markdown file per week in the minutes/ folder, named by its date) nor a consistent convention, so the grader cannot tell what each item is"
    beginning: "Some of your names follow the names the assignment specifies (one Markdown file per week in the minutes/ folder, named by its date) or a consistent convention you chose, but many are generic (for example final2, untitled, or doc1)"
    progressing: "Most of your names follow the names the assignment specifies (one Markdown file per week in the minutes/ folder, named by its date) or a consistent convention you chose, with one or two unclear names"
    proficient: "Every name follows the names the assignment specifies (one Markdown file per week in the minutes/ folder, named by its date) or, where the assignment specifies none, a reasonable convention you chose and applied consistently, and each name says what the item is"
tags:
  - project
  - selfreflection

---

## What to Do

Your group holds a standup meeting every week for the whole project. Each week, the scrum lead (from your role rotation) submits the group's minutes, and every member submits an individual reflection.

A standup is short, 15 minutes or less, because it keeps the team in sync and is not a working meeting. Each member answers three questions: what you finished, what you will do next and what is blocking you. The group names blockers but does not solve them in the meeting. Anything that needs discussion is scheduled separately with only the people involved.

### Standup Minutes

The scrum lead fills in this template each week. List every group member and mark each present or absent. An absent member sends their three answers to the scrum lead, who notes them as "(submitted asynchronously)," so the plan stays complete.

```
Standup Minutes -- <Project Name>
Date/Time: <date and time of the meeting>
Scrum Lead (minutes taken by): <name>

Attendance:
  - <Member 1> -- present
  - <Member 2> -- present
  - <Member 3> -- absent (answers submitted asynchronously)
  - <Member 4> -- absent (no answers received)

Per-Member Updates:
  <Member name>:
    Since last standup: <what they completed, with Gantt/issue numbers>
    Before next standup: <what they will do, with Gantt/issue numbers>
    Blockers: <anything preventing progress, or "none">
  (repeat for each member, including asynchronous submissions)

Schedule Check:
  <Is the sprint on track against the Gantt chart?  Any tasks re-assigned
   or re-scheduled?  Note any change to the critical path.>

Action Items:
  - <action> -- owner: <name> -- due: <date>
```

Keep the minutes in your project repository, for example in a `minutes/` folder with one Markdown file per week. Everyone can then see them, and they are under version control.

### Individual Reflection

In your reflection, answer these six prompts in order:

1. What did you contribute during the last sprint?
2. What will you contribute during the next sprint?
3. What technical challenges keep you from meeting your plan?
4. What would you like to learn or practice to meet your plan on schedule?
5. Did your group produce a prototype this sprint, or combine existing prototypes into a polished design? If so, describe it.
6. Add a screenshot of your Kanban board showing your Gantt chart tasks and their current state. If the Gantt chart does not name a point person for each task, say so here.

Your contributions should match the project plan and the Gantt chart and be on schedule. If they are not, the group should revise the schedule and write that down. Your tasks should not overlap with tasks others claimed. Say what you did, specifically, and what you will do next.

## What to Turn In

Submit the following in Canvas each time a reflection is due. The scrum lead for that week submits the group minutes, and every member submits an individual reflection.

1. Your individual reflection, answering the six prompts above in order, as one document (Markdown or PDF).
2. The group standup minutes for that week, as one Markdown file in the `minutes/` folder of your project repository, named by date. Submit the link to the file. The scrum lead writes it, and every member submits the same link.
3. The Kanban screenshot that shows your Gantt chart tasks and their state, placed in or linked from your reflection.
4. Leave out minutes from other weeks, old drafts, and unrelated screenshots. The first draft contains a shorter version of the same items.

Name your reflection clearly and use the same convention each week.

## Self-Check

- Does the minutes file list every member, with present or absent?
- Does every task in your reflection match a task in the Gantt chart?
- Is the Kanban screenshot current?
- Did you answer all six prompts, in order?
