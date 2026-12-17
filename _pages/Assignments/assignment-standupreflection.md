---
layout: assignment
permalink: /Assignments/StandupReflection
title: "CS375: Software Engineering - Weekly Standup Reflection"


info:
  coursenum: CS375
  points: 10
  goals:
    - "To self-reflect upon your individual contributions to the group"
    - "To plan individual and group activities for the upcoming sprint"
    - "To ensure that work aligns with your Gantt chart and does not overlap the efforts of another."
    - "To document each weekly standup meeting with minutes that record attendance and each member's progress, plans, and blockers"

  first_draft:
    description: "A short first draft, scored 1 to 3 in each category. Submit it by its due date and use the feedback in your final draft."
    rubric:
      - description: "Individual reflection"
        one: "The reflection is missing, or lists tasks with no reflection"
        two: "The reflection covers prior work and next plans, but not challenges or development"
        three: "The reflection covers prior sprint work, next sprint plans, challenges, and areas for development"
      - description: "Standup minutes and attendance"
        one: "Minutes are missing"
        two: "Minutes are present but lack attendance or the per-member progress, plans, and blockers"
        three: "Minutes list attendance, every member's progress, plans, and blockers, the schedule check, and action items"
      - description: "Kanban screenshot and Gantt alignment"
        one: "No Kanban screenshot is included"
        two: "A screenshot is included but does not match the Gantt tasks"
        three: "A screenshot shows the Gantt tasks and their current state, with a point person per task"
      - description: "Submitted on time"
        one: "Submitted more than 4 days after the due date, or not at all"
        two: "Submitted 1 to 4 days after the due date"
        three: "Submitted on or before the due date"
      - description: "Files and organization"
        one: "Most required items are missing (reflection, the minutes file, and the Kanban screenshot), or the layout is hard to follow"
        two: "Most items are present (reflection, the minutes file, and the Kanban screenshot), with some clutter (unrelated files and old copies) or an unclear layout"
        three: "Every item is present (reflection, the minutes file, and the Kanban screenshot), in a clear order, with nothing extraneous (unrelated files and old copies)"
      - description: "Naming"
        one: "Names are generic (for example final2, untitled, or doc1), and follow neither the names the assignment specifies (one Markdown file per week in the minutes/ folder, named by its date) nor a consistent convention"
        two: "Some names follow the names the assignment specifies (one Markdown file per week in the minutes/ folder, named by its date) or a consistent convention you chose, and others are generic"
        three: "Every name follows the names the assignment specifies (one Markdown file per week in the minutes/ folder, named by its date) or, where it specifies none, a reasonable convention you chose and applied consistently"
  rubric:
  - weight: !!int "10"
    description: "Contributions in the prior sprint (item 1)"
    preemerging: "Prior contributions are missing or too vague to tell what you did"
    beginning: "Prior contributions are listed in general terms and overlap with what another member claims"
    progressing: "Prior contributions are specific and do not overlap with others, but are not tied to Gantt or issue numbers"
    proficient: "Prior contributions are specific, tied to Gantt chart tasks or issue numbers, do not overlap with another member's, and are on schedule or a documented group revision explains the change"
  - weight: !!int "9"
    description: "Planned contributions for the upcoming sprint (item 2)"
    preemerging: "No plan for the next sprint is given"
    beginning: "A plan is given but it overlaps with the contributions of another member"
    progressing: "A plan is given that does not overlap with others except in minor ways that a standup can resolve"
    proficient: "A plan is specific, tied to Gantt chart tasks, does not overlap with the contributions of another member, and fits the project schedule"
  - weight: !!int "5"
    description: "Technical challenges (item 3)"
    preemerging: "No technical challenges are mentioned and none are ruled out"
    beginning: "Challenges are listed without saying how they block your plan"
    progressing: "Challenges are described, with how they affect your planned contributions"
    proficient: "Challenges are described thoughtfully, with how they affect your plan and what you tried or will try"
  - weight: !!int "5"
    description: "Personal and professional development (item 4)"
    preemerging: "No area for development is named"
    beginning: "An area is named in general terms"
    progressing: "An area is named with how it would help you meet your plan"
    proficient: "Areas are named with a specific step you will take to meet your planned contributions on schedule"
  - weight: !!int "5"
    description: "Prototype status (item 5)"
    preemerging: "The sprint's prototype is not addressed"
    beginning: "You say whether a prototype was produced, with no detail"
    progressing: "You describe the prototype, or why there was none"
    proficient: "You describe the prototype or the synthesis of existing prototypes, what it demonstrates, and how it is polished or what remains"
  - weight: !!int "8"
    description: "Kanban screenshot (item 6)"
    preemerging: "No Kanban screenshot is included"
    beginning: "A screenshot is included but it does not show the Gantt chart tasks"
    progressing: "A screenshot shows the Gantt tasks and their current states"
    proficient: "A screenshot shows the Gantt chart tasks with their current states and a point person, or you state that the Gantt chart assigns none"
  - weight: !!int "5"
    description: "Alignment with the Gantt chart schedule"
    preemerging: "The reflection does not refer to the Gantt chart"
    beginning: "The Gantt chart is mentioned but the work described is off schedule with no explanation"
    progressing: "The work is mostly on schedule, or a delay is explained"
    proficient: "The work is on schedule, or a group-led revision to the schedule is documented and the revised Gantt chart is linked"
  - weight: !!int "5"
    description: "Attendance record in the standup minutes"
    preemerging: "No attendance is recorded"
    beginning: "Attendance is recorded for some members, or absences are not marked"
    progressing: "Every member is listed as present or absent"
    proficient: "Every member is listed as present or absent, with asynchronous answers marked as such and members with no answers noted"
  - weight: !!int "7"
    description: "Per-member progress, plans, and blockers"
    preemerging: "Minutes do not record what members did, will do, or are blocked by"
    beginning: "Updates are recorded for fewer than half the members"
    progressing: "Progress, plans, and blockers are recorded for most members"
    proficient: "Progress since the last standup, plans before the next, and blockers (or none) are recorded for every member, tied to Gantt or issue numbers"
  - weight: !!int "3"
    description: "Schedule check and action items with owners"
    preemerging: "No schedule check or action items"
    beginning: "A schedule check or action items appear, but not both"
    progressing: "A schedule check and action items are listed, but some have no owner or date"
    proficient: "A schedule check against the Gantt chart and action items, each with an owner and due date, are recorded"
  - weight: !!int "10"
    description: "Use of first-draft feedback"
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
    beginning: "Something was submitted, but it is in the wrong place or format, or several of these checks fail: one set of group minutes is submitted by the scrum lead along with your own reflection, the minutes link opens, and the right week is submitted"
    progressing: "Submitted in the place the course names for the weekly reflection with at most one small slip in these checks: one set of group minutes is submitted by the scrum lead along with your own reflection, the minutes link opens, and the right week is submitted"
    proficient: "Submitted once, in the place the course names for the weekly reflection, and every check passes: one set of group minutes is submitted by the scrum lead along with your own reflection, the minutes link opens, and the right week is submitted"
  - weight: !!int "5"
    description: "Documentation"
    preemerging: "There is no minutes and reflection, so a reader cannot tell how to read, build, or run the work"
    beginning: "The minutes and reflection is present but thin, and parts are missing or hard to follow: the minutes follow the template with date, scrum lead, attendance, updates, schedule check, and action items; the reflection answers each numbered prompt"
    progressing: "The minutes and reflection covers most of what a reader needs (the minutes follow the template with date, scrum lead, attendance, updates, schedule check, and action items; the reflection answers each numbered prompt), with one or two gaps or unclear steps"
    proficient: "The minutes and reflection is complete and clear (the minutes follow the template with date, scrum lead, attendance, updates, schedule check, and action items; the reflection answers each numbered prompt), so a reader who has never seen the work can follow it without asking"
  - weight: !!int "4"
    description: "All required files included"
    preemerging: "Most of the required items are missing: your reflection, the week's minutes file, and the Kanban screenshot"
    beginning: "Several required items are missing or will not open: your reflection, the week's minutes file, and the Kanban screenshot"
    progressing: "All but one of the required items are present and open: your reflection, the week's minutes file, and the Kanban screenshot"
    proficient: "Every required item is present and opens: your reflection, the week's minutes file, and the Kanban screenshot"
  - weight: !!int "3"
    description: "Nothing extraneous"
    preemerging: "The submission is cluttered with unrelated material (minutes from other weeks, drafts, or unrelated screenshots), or contains a secret or password"
    beginning: "Several unneeded items are included (minutes from other weeks, drafts, or unrelated screenshots), or old and duplicate copies sit beside the final version"
    progressing: "One or two unneeded items are included (minutes from other weeks, drafts, or unrelated screenshots), with no secrets"
    proficient: "Only what the assignment asks for is included: no minutes from other weeks, drafts, or unrelated screenshots, no duplicates or old copies, and no secrets"
  - weight: !!int "4"
    description: "Organization"
    preemerging: "The submission has no visible structure, so the grader must hunt for each part"
    beginning: "The submission has some structure, but the order is illogical or formatting changes from section to section"
    progressing: "The submission follows a sensible order with headings or folders, with a few inconsistencies"
    proficient: "The submission follows the order the assignment lists, with clear headings or folders and consistent formatting throughout"
  - weight: !!int "3"
    description: "Naming"
    preemerging: "Names follow neither the names the assignment specifies (one Markdown file per week in the minutes/ folder, named by its date) nor a consistent convention, so the grader cannot tell what each item is"
    beginning: "Some names follow the names the assignment specifies (one Markdown file per week in the minutes/ folder, named by its date) or a consistent convention you chose, but many are generic (for example final2, untitled, or doc1)"
    progressing: "Most names follow the names the assignment specifies (one Markdown file per week in the minutes/ folder, named by its date) or a consistent convention you chose, with one or two unclear names"
    proficient: "Every name follows the names the assignment specifies (one Markdown file per week in the minutes/ folder, named by its date) or, where it specifies none, a reasonable convention you chose and applied consistently, and each name says what the item is"
tags:
  - project
  - selfreflection

---

### Weekly Cadence

Your group will hold a standup meeting **every week** for the duration of the project, and one member (the scrum lead, per your role rotation) will submit the group's standup minutes **each week** along with your individual reflections.  A "standup" is deliberately short -- 15 minutes or less (traditionally, short enough to hold while standing) -- because it is a synchronization meeting, not a working meeting: each member answers three questions, blockers are *identified* (not solved), and anything that needs discussion is scheduled separately with just the people involved.

### Standup Minutes: What to Submit Each Week

Each week, your group's scrum lead submits one set of minutes using the following template.  **Attendance is required content**: list every group member and mark them present or absent.  An absent member should supply their three answers asynchronously (by message to the scrum lead) so the team's plan stays complete; note these as "(submitted asynchronously)."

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

Keep all of your minutes in your project repository (for example, in a `minutes/` folder, one Markdown file per week) so that they are version-controlled and the whole team can see them; submit each week's file (or a link to it) with your reflection.

### What to Do (Individual Reflection)

In the self-reflection, you are to periodically comment on these areas:

1. Your individual contributions during the prior sprint
2. Your planned individual contributions during the upcoming sprint
3. Any technical challenges that you face that are preventing you from achieving your planned contributions to the group
4. Any areas for personal and professional development that would better enable you to meet your planned contributions on-schedule
5. Was your group able to produce a prototype for this sprint, or to synthesize existing prototype(s) into a polished design?  If so, describe this here.
6. Provide a screenshot of your Kanban that reflects your Gantt chart tasks and the current state of those tasks.  If the Gantt chart does not already assign a point person to each task, indicate that on your reflection report here.

Your discussion of prior and planned individual contributions should align with the project plan and Gantt chart.  They should be generally on-schedule, or a group-led revision to the schedule should take place and be documented.  In addition, these contributions should not overlap with the claimed contributions of others.  In other words, you should comment on what, specifically, you accomplished during the past sprint (and what you plan to accomplish during the upcoming sprint).

## What to Turn In

Submit the following in Canvas each time a reflection is due. The scrum lead for that week submits the group minutes, and every member submits an individual reflection.

1. Your individual reflection, answering the six prompts above in order, as one document (Markdown or PDF).
2. The group standup minutes for that week, as one Markdown file in the `minutes/` folder of your project repository, named by date. Submit the link to the file. The scrum lead writes it, and every member submits the same link.
3. The Kanban screenshot that shows your Gantt chart tasks and their state, placed in or linked from your reflection.
4. Leave out minutes from other weeks, old drafts, and unrelated screenshots. The first draft contains a shorter version of the same items.

Name your reflection clearly and use the same convention each week.
