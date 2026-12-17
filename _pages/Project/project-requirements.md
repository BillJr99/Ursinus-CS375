---
layout: assignment
permalink: /Project/Requirements
title: "CS375: Software Engineering - Requirements Report"


info:
  coursenum: CS375
  points: 100
  goals:
    - To identify a compelling software project, its stakeholders, and a capable team to build it
    - To prepare a software requirements document for a software project

  first_draft:
    description: "A short first draft, scored 1 to 3 in each category. Submit it by its due date and use the feedback in your final draft."
    rubric:
      - description: "Need, stakeholders, and project description"
        one: "The project, its need, or its stakeholders are missing or unclear"
        two: "A project and a need are described, but stakeholder groups are missing or generic"
        three: "A clear project, a compelling need for it, and at least two stakeholder groups are described"
      - description: "Team size, roles, and rotation schedule"
        one: "No team or roles are given"
        two: "A team of 3 to 4 is named, but some of the four roles or the rotation schedule are missing"
        three: "A team of 3 to 4 is named with the project, document, scrum, and code leads and a rotation schedule"
      - description: "Scope and timeline"
        one: "No scope or timeline is given"
        two: "Minimum viable scope is given, but aspirant scope or the hourly timeline is missing"
        three: "Minimum viable scope, aspirant scope, and an hourly timeline for each feature are given"
      - description: "Intellectual merit and broader impacts"
        one: "Neither is described"
        two: "One of the two is described, or both in a sentence each"
        three: "Both intellectual merit and broader impacts are described and specific to the project"
      - description: "Submitted on time"
        one: "Submitted more than 4 days after the due date, or not at all"
        two: "Submitted 1 to 4 days after the due date"
        three: "Submitted on or before the due date"
      - description: "Files and organization"
        one: "Most required items are missing (one concept document with all nine required elements), or the layout is hard to follow"
        two: "Most items are present (one concept document with all nine required elements), with some clutter (drafts, duplicates, or unrelated files) or an unclear layout"
        three: "Every item is present (one concept document with all nine required elements), in a clear order, with nothing extraneous (drafts, duplicates, or unrelated files)"
      - description: "Naming"
        one: "Names are generic (for example final2, untitled, or doc1), and follow neither the names the assignment specifies (numbered requirement keys (R1, R2) and the numbered element headings the page lists) nor a consistent convention"
        two: "Some names follow the names the assignment specifies (numbered requirement keys (R1, R2) and the numbered element headings the page lists) or a consistent convention you chose, and others are generic"
        three: "Every name follows the names the assignment specifies (numbered requirement keys (R1, R2) and the numbered element headings the page lists) or, where it specifies none, a reasonable convention you chose and applied consistently"
  rubric:
  - weight: !!int "4"
    description: "Project description and compelling need"
    preemerging: "No project description or need is given"
    beginning: "A project is described, but the need is missing or is the team's own convenience"
    progressing: "A project and a functional need that can be met within the course scope are described"
    proficient: "A project and a compelling functional need, for whom it is solved, and why it fits the course scope are clearly described"
  - weight: !!int "3"
    description: "Stakeholder groups identified"
    preemerging: "No stakeholder groups are identified"
    beginning: "Stakeholders are named in general terms (for example, users)"
    progressing: "At least one stakeholder group and its role in shaping requirements are described"
    proficient: "Multiple stakeholder groups are identified, each with its role in shaping the requirements"
  - weight: !!int "3"
    description: "Team of 3 to 4 with the four lead roles"
    preemerging: "No group or roles are listed"
    beginning: "A group is listed, but the group size is outside 3 to 4 or roles are missing"
    progressing: "A group of 3 to 4 is listed with some of the project, document, scrum, and code lead roles assigned"
    proficient: "A group of 3 to 4 is listed with the project, document, scrum, and code leads assigned, with each member's technical expertise and what they need to learn"
  - weight: !!int "3"
    description: "Role rotation schedule"
    preemerging: "No rotation schedule is given"
    beginning: "A rotation is mentioned without dates"
    progressing: "A rotation is given, but not every member serves in every role"
    proficient: "A rotation every 3 to 5 weeks is given so every member serves in every role"
  - weight: !!int "3"
    description: "Minimum viable and aspirant scope"
    preemerging: "Scope is not described"
    beginning: "Only one of minimum viable or aspirant scope is described"
    progressing: "Both are described but are vague about what is in and out"
    proficient: "Minimum viable scope (what must be done to succeed) and aspirant scope (what to add if time permits) are both specific"
  - weight: !!int "3"
    description: "Hourly timeline"
    preemerging: "No timeline is given"
    beginning: "A timeline is given without hour estimates"
    progressing: "Hour estimates are given for some features"
    proficient: "Each minimum viable and aspirant feature has an hour estimate based on 8 hours per week per member"
  - weight: !!int "3"
    description: "Intellectual merit and broader impacts"
    preemerging: "Neither is described"
    beginning: "One is described briefly"
    progressing: "Both are described, but generally"
    proficient: "Both are specific: why the project is worth doing and what is novel, and who benefits beyond the group and how"
  - weight: !!int "4"
    description: "Stakeholder questions"
    preemerging: "No stakeholder questions are included"
    beginning: "Questions are included but are technical or leading"
    progressing: "Questions are non-technical, but cover only one stakeholder group"
    proficient: "Non-technical questions are prepared for each stakeholder group and asked of its members"
  - weight: !!int "5"
    description: "Stakeholder responses and digest"
    preemerging: "No stakeholder feedback is present"
    beginning: "Evidence of stakeholder interviews is provided"
    progressing: "Questions and answers for each group are included"
    proficient: "Questions and answers for each group are included, with a thoughtful digest translating those inputs into functional requirements"
  - weight: !!int "5"
    description: "Numbered functional requirements"
    preemerging: "Functional requirements are missing"
    beginning: "Some functional requirements are listed, but they are not numbered or are unclear"
    progressing: "Numbered functional requirements are listed, with one or more missing or unclear"
    proficient: "A comprehensive list of numbered functional requirements covers the stakeholder needs, each clear and testable"
  - weight: !!int "5"
    description: "Use case or user story for each requirement"
    preemerging: "No use cases or user stories are given"
    beginning: "Use cases or stories are given for fewer than half the requirements"
    progressing: "Use cases or user stories are given for most requirements"
    proficient: "Every requirement has a use case flowchart or a user story in the form As a, I need to, because"
  - weight: !!int "3"
    description: "Dependency cross-references"
    preemerging: "Requirements are not cross-referenced"
    beginning: "A few dependencies are noted"
    progressing: "Most dependencies between requirements are cross-referenced by number"
    proficient: "Every dependency between requirements is cross-referenced by number (for example, login before project list)"
  - weight: !!int "4"
    description: "Non-functional requirements"
    preemerging: "Non-functional requirements are missing"
    beginning: "Non-functional requirements are provided but are not appropriate to the project"
    progressing: "Non-functional requirements are too strict or too minimal for the project scope"
    proficient: "Reasonable non-functional requirements (hardware, network, computing power, and so on) are offered for the project"
  - weight: !!int "3"
    description: "Gantt chart with sprints and dependencies"
    preemerging: "The Gantt chart is missing or incorrect"
    beginning: "The Gantt chart is incomplete or does not schedule each sprint"
    progressing: "The Gantt chart schedules each sprint, each ending in a prototype, without dependencies"
    proficient: "The Gantt chart schedules each sprint, each ending in a prototype or proof of concept, and identifies dependencies between tasks"
  - weight: !!int "3"
    description: "Every Gantt task has an owner"
    preemerging: "No task has an owner"
    beginning: "Some tasks have an owner"
    progressing: "Most tasks have a single responsible owner"
    proficient: "Every task has a single responsible group member (a section per person or an assignee column)"
  - weight: !!int "4"
    description: "Press release and outside validation"
    preemerging: "No press release is included"
    beginning: "A press release is included but not for a layperson, or not shown to anyone"
    progressing: "A press release is written for a layperson and shown to fewer than 3 people outside your group"
    proficient: "A layperson press release is shown to at least 3 people outside the group, with their feedback on feasibility and understanding, and an FAQ with answers"
  - weight: !!int "4"
    description: "Team repository and website"
    preemerging: "No team repository or website exists"
    beginning: "A repository exists but not every teammate is a collaborator, or reports are not posted"
    progressing: "A shared repository holds the reports, with main protected or issues used, but not both"
    proficient: "A repository shared with every teammate holds the reports as pages, main is protected with required PR reviews, and work is tracked as issues tied to sprint milestones"
  - weight: !!int "10"
    description: "Use of first-draft feedback"
    preemerging: "No sign that the first-draft feedback was read, and the revision does not mention it."
    beginning: "The feedback is mentioned, but the revision changes little."
    progressing: "The revision changes things in response to the feedback, and a short note says what changed and why."
    proficient: "The revision responds to the feedback throughout, and a short reflection says what changed, what did not, and why."
  - weight: !!int "5"
    description: "Submitted on time"
    preemerging: "The group's submission arrived after the deliverable closed (10 days past the due date, or in finals week), or never arrived, so it earns no credit"
    beginning: "The group's submission arrived 5 to 10 days after the due date, so the late penalty of 10% per day is at least 50%"
    progressing: "The group's submission arrived 1 to 4 days after the due date, so the late penalty of 10% per day applies"
    proficient: "The group's submission is time-stamped on or before the due date and time, with no late penalty"
  - weight: !!int "4"
    description: "Submission logistics"
    preemerging: "Nothing is in the place the schedule names (Canvas, with the link to the project website), or the grader cannot open what was submitted"
    beginning: "Something was submitted, but it is in the wrong place or format, or several of these checks fail: the submission links to the website pages for this report, the repository is shared with every member, every link opens, and the team members are listed"
    progressing: "Submitted in the place the schedule names (Canvas, with the link to the project website) with at most one small slip in these checks: the submission links to the website pages for this report, the repository is shared with every member, every link opens, and the team members are listed"
    proficient: "Submitted once, in the place the schedule names (Canvas, with the link to the project website), and every check passes: the submission links to the website pages for this report, the repository is shared with every member, every link opens, and the team members are listed"
  - weight: !!int "5"
    description: "Documentation"
    preemerging: "There is no report, so a reader cannot tell how to read, build, or run the work"
    beginning: "The report is present but thin, and parts are missing or hard to follow: each section has a heading that matches the page's list, sources and stakeholder inputs are cited, and the numbering is explained"
    progressing: "The report covers most of what a reader needs (each section has a heading that matches the page's list, sources and stakeholder inputs are cited, and the numbering is explained), with one or two gaps or unclear steps"
    proficient: "The report is complete and clear (each section has a heading that matches the page's list, sources and stakeholder inputs are cited, and the numbering is explained), so a reader who has never seen the work can follow it without asking"
  - weight: !!int "4"
    description: "All required files included"
    preemerging: "Most of the required items are missing: the concept or report, the stakeholder questions and answers, the Gantt chart, the press release and FAQ, and the website page"
    beginning: "Several required items are missing or will not open: the concept or report, the stakeholder questions and answers, the Gantt chart, the press release and FAQ, and the website page"
    progressing: "All but one of the required items are present and open: the concept or report, the stakeholder questions and answers, the Gantt chart, the press release and FAQ, and the website page"
    proficient: "Every required item is present and opens: the concept or report, the stakeholder questions and answers, the Gantt chart, the press release and FAQ, and the website page"
  - weight: !!int "3"
    description: "Nothing extraneous"
    preemerging: "The submission is cluttered with unrelated material (drafts, old versions beside the final, unrelated files, or stakeholder personal data), or contains a secret or password"
    beginning: "Several unneeded items are included (drafts, old versions beside the final, unrelated files, or stakeholder personal data), or old and duplicate copies sit beside the final version"
    progressing: "One or two unneeded items are included (drafts, old versions beside the final, unrelated files, or stakeholder personal data), with no secrets"
    proficient: "Only what the assignment asks for is included: no drafts, old versions beside the final, unrelated files, or stakeholder personal data, no duplicates or old copies, and no secrets"
  - weight: !!int "4"
    description: "Organization"
    preemerging: "The report has no visible structure, so the grader must hunt for each part"
    beginning: "The report has some structure, but the order is illogical or formatting changes from section to section"
    progressing: "The report follows a sensible order with headings or folders, with a few inconsistencies"
    proficient: "The report follows the order the assignment lists, with clear headings or folders and consistent formatting throughout"
  - weight: !!int "3"
    description: "Naming"
    preemerging: "Names follow neither the names the assignment specifies (numbered requirement keys (R1, R2) and the numbered element headings the page lists) nor a consistent convention, so the grader cannot tell what each item is"
    beginning: "Some names follow the names the assignment specifies (numbered requirement keys (R1, R2) and the numbered element headings the page lists) or a consistent convention you chose, but many are generic (for example final2, untitled, or doc1)"
    progressing: "Most names follow the names the assignment specifies (numbered requirement keys (R1, R2) and the numbered element headings the page lists) or a consistent convention you chose, with one or two unclear names"
    proficient: "Every name follows the names the assignment specifies (numbered requirement keys (R1, R2) and the numbered element headings the page lists) or, where it specifies none, a reasonable convention you chose and applied consistently, and each name says what the item is"
  readings:
    - rlink: "../files/exampledocs/NLiVE_Proposal.pdf"
      rtitle: "Example project concept (proposal) document"
    - rlink: "../files/exampledocs/NLiVE_RS.pdf"
      rtitle: "Example requirements document"
    - rlink: "https://docs.github.com/en/pages/quickstart"
      rtitle: "GitHub Pages Quickstart"

tags:
  - project

---

The Requirements Report is the first of the four graded project documents (Requirements, Objects/API Summary, Test Plan, and User Manual).  It is submitted in **two installments**: **Part 1 (Project Concept)** early in the semester, in which you propose what you will build, for whom, and with what team; and the **full report** a few weeks later, which incorporates a (possibly revised) Part 1 along with your stakeholder-informed functional and non-functional requirements and project schedule.  Each installment is submitted and graded on the schedule; the full report is graded using the complete rubric on this page, and Part 1 using its Project Concept criteria.

## Part 1: Project Concept

For the project concept, you will identify a potential software project based on an existing perceived need.  You do not have to fully specify all the details of your project at this stage; however, the goal is to define the goal of your project, the members of your project, and identify a compelling need for that project.  As part of this "compelling need," you will identify multiple stakeholders: people who would use or be impacted by the use of your software project.  

Later (after the concept is accepted), you will speak with members of these stakeholder groups to the extent possible, to identify and document software requirements that will frame the scope of the remainder of your project.

### Project Group Members and Roles
For now, you will identify a potential group of at least 3 and up to 4 people, and assign each of them a role or area of expertise in completing the project.

You will rotate a few project roles among the group throughout the semester.  Your group should include:

1. A project lead: responsible for ensuring that everyone remains on-schedule, and adjusting the schedule with the group as-needed
2. A document lead: responsible for ensuring that the reports are well-organized and written in a single voice (although everyone should write all the reports all the time)
3. A scrum lead: responsible for leading the project group meetings, preparing the agendas, and keeping the project meeting minutes to be included in the periodic scrum reflection report
4. Code lead: responsible for the codebase and software repository, and ensuring that code coverage is sufficient and that test cases pass

Include a rotation schedule for these roles.  Every 3-5 weeks, these roles should rotate such that every member has served in every role.  This schedule should be included in the project concept.

### Required Elements of the Project Concept

Your concept should contain the following, likely as document sections:

1. A description of your project
2. A compelling need for the project 
* Be clear about the problem you are solving, and for whom you plan to solve those problems
3. A description of your stakeholder groups
4. The technical expertise of your project group, as well as each member's roles and responsibilities
* A discussion of technical aspects your group may need to learn in order to be successful
5. The minimum viable project scope: what functionality would you absolutely need to complete to be successful?
6. Aspirant scope: what additional features do you want to incorporate if time permits?
7. A rough timeline of the project scope, estimating on an hourly basis (assuming 8 hours per week per group member) the duration of each feature you identified as minimally viable and aspirant.
8. A summary of the intellectual merit of your project: why is it worth doing, and what is novel about it?
9. A summary of the broader impacts of your project: who benefits beyond your project group, and how?

### Suggestions

To help you identify potential project areas, consider external needs.  For example, what might benefit the campus community?  Think of your own experience and any challenges you encountered that could be aided by the use of technology.  It is perfectly acceptable to use this project as an opportunity to solve a problem from your own experience, but reflect carefully on the community benefit.  In this project, you will focus primarily on the needs of others, and assume that it will be other people serving as the primary users of your software.

## Part 2: The Full Requirements Report

### Stakeholder-based Design

Before you decide upon your software requirements, it is necessary to obtain input from your stakeholder groups.  Prepare a list of questions to ask them that will help you obtain information about their needs.  

Keep in mind that their answers will be non-technical, and so your questions should be non-technical in nature.  Do not delve into the technical aspects of your project with your stakeholder group.  Rather, it will be your job to translate their feedback into technical functional requirements.

Include your stakeholder questions, responses, and your reflections upon their input (for example, how you translated their feedback into requirements) as a section of your report.

### Functional Requirements 

To create the software requirements document, begin by establishing a list of numbered functional requirements for your software system.

For each requirement, design a use case or user story.  A use case provides a flowchart of user actions that culminates in the completion of the software requirement.  A user story is similar but takes the following form:

```
As a <type of user>, I need to <action I need to perform> because <reason this action is necessary>
```

In either case, requirements may depend upon each other.  For example, it may not be possible to open a project until the user has logged into the system and obtained a user token.  Therefore, the login requirement would be a dependency of the project listing requirement.  Because your requirements are numbered, you can cross-reference them in this way.

### Non-Functional Requirements

Finally, identify those non-functional requirements (for example, hardware deployment requirements, network bandwidth, computational power, and so on) for your project.

### Gantt Chart

Include a Gantt chart for your project that schedules each of your sprints.  Each sprint should culminate in a prototype or proof-of-concept toward your final project.  The Gantt chart should identify dependencies between tasks within each sprint, and **every task must have an assigned owner** (a single responsible group member) -- either by organizing the chart with one section per person, or with an assignee column in an accompanying task table, as practiced in the [Gantt activity](../Activities/Gantt).

### Press Release

Write up a "press release" document that describes your project to the layperson.  Show this to at least three people outside of your class project, and validate the feasibility of your project as well as their understanding of its goals and capabilities.  Provide and answer a list of frequently asked questions about your project.

## Website

A goal of this project is to help you develop a portfolio that you can share with others as you start your career.  To aid with this, one member of your group will create a github repository to hold the website for your project, where you will house your reports.  This repository must be shared with all members of your group.  Post your project concept, and later your full requirements report, as pages to this repository.  You will publish this repository as a GitHub Pages website as part of your [User Manual deliverable](./DocumentationFinalReport), so it pays to keep it organized from the start.

### Setting Up Your Team Repository

Your shared repository is also where you will practice the collaboration workflow that real teams use, so set it up deliberately (the mechanics are covered in the [git assignment](../Assignments/git)):

1. One member creates the repository and, under **Settings** then **Collaborators**, adds **every teammate** so that all of you can push branches and review each other's work.
2. **Protect the `main` branch** (**Settings**, then **Branches**): require a pull request with at least one approving review before merging, and -- once you have set up [continuous integration](../Activities/CICD) -- require the test check to pass.  No one, including the repository owner, should push directly to `main`.
3. Do your work on branches and integrate it through **Pull Requests** that a teammate reviews and approves, so that every change is seen by at least two people before it reaches `main`.
4. Track your tasks as **GitHub Issues**, assigned to owners and grouped into milestones that mirror the sprints in your [Gantt chart](../Activities/Gantt); reference the issue a pull request resolves with `Closes #<n>`.

This is exactly the branch -> pull request -> review -> merge cycle from the git assignment, applied to your real project from day one.

## What to Turn In

Submit in Canvas the link to the pages on your project website for this report. The same list applies to the first draft, with the parts it covers.

1. **Part 1 (Project Concept)**: one concept page on your project website with all nine required elements, in the order listed above, and a list of your team members and their roles.
2. **Full report**: one requirements page with your stakeholder questions, responses, and reflections, the numbered functional requirements (R1, R2, and so on) with their use cases or user stories, the non-functional requirements, the Gantt chart with an owner for every task, and the press release with its frequently asked questions.
3. Share the team repository with every member, and make sure every link opens for the grader.
4. Leave out earlier drafts beside the final, unrelated files, and personal data from your stakeholders. Add a `.gitignore` file so build output and editor files stay out of the repository.
5. One person submits the link for the group, and everyone is listed as a member.

Name your pages and files clearly and use the same convention throughout.
