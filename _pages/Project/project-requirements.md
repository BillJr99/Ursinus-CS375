---
layout: assignment
permalink: /Project/Requirements
title: "CS375: Software Engineering - Requirements Report"


info:
  coursenum: CS375
  purpose: "Define a software project worth building, find out what its users really need, and turn that into numbered, testable requirements and a schedule."
  points: 100
  goals:
    - To identify a compelling software project, its stakeholders, and a capable team to build it
    - To prepare a software requirements document for a software project

  first_draft:
    description: "A short first draft, scored 1 to 3 in each category. Submit it by its due date and use the feedback in your final draft."
    rubric:
      - description: "Need, stakeholders, and project description"
        one: "You leave out the project, its need, or its stakeholders, or they are unclear"
        two: "You describe a project and a need, but you name no stakeholder groups or only generic ones"
        three: "You describe a clear project, a compelling need for it, and at least two stakeholder groups"
      - description: "Team size, roles, and rotation schedule"
        one: "You name no team or roles"
        two: "You name a team of 3 to 4, but you omit some of the four roles or the rotation schedule"
        three: "You name a team of 3 to 4 with the project, document, scrum, and code leads, and you give a rotation schedule"
      - description: "Scope and timeline"
        one: "You give no scope or timeline"
        two: "You give the minimum viable scope, but you omit the aspirant scope or the hourly timeline"
        three: "You give the minimum viable scope, the aspirant scope, and an hourly timeline for each feature"
      - description: "Intellectual merit and broader impacts"
        one: "Neither is described"
        two: "One of the two is described, or both in a sentence each"
        three: "Both intellectual merit and broader impacts are described and specific to the project"
      - description: "Submitted on time"
        one: "Submitted more than 4 days after the due date, or not at all"
        two: "Submitted 1 to 4 days after the due date"
        three: "Submitted on or before the due date"
      - description: "Files and organization"
        one: "You omit most required items (one concept document with all nine required elements), or the layout is hard to follow"
        two: "You include most items (one concept document with all nine required elements), but clutter (drafts, duplicates, or unrelated files) or an unclear layout gets in the way"
        three: "You include every item (one concept document with all nine required elements) in a clear order, with no extra files (drafts, duplicates, or unrelated files)"
      - description: "Naming"
        one: "Your names are generic (for example final2, untitled, or doc1) and follow neither the names the assignment specifies (numbered requirement keys (R1, R2) and the numbered element headings the page lists) nor a consistent convention"
        two: "Some of your names follow the names the assignment specifies (numbered requirement keys (R1, R2) and the numbered element headings the page lists) or a consistent convention you chose, and others are generic"
        three: "Every name follows the names the assignment specifies (numbered requirement keys (R1, R2) and the numbered element headings the page lists) or, where the assignment specifies none, a reasonable convention you chose and applied consistently"
  rubric:
  - weight: !!int "4"
    description: "Project description and compelling need"
    preemerging: "You give no project description or need"
    beginning: "You describe a project, but the need is missing or only serves your team's convenience"
    progressing: "You describe a project and a functional need that your team can meet within the course scope"
    proficient: "You describe a project and a compelling functional need, say for whom you solve it, and explain why it fits the course scope"
  - weight: !!int "3"
    description: "Stakeholder groups identified"
    preemerging: "You identify no stakeholder groups"
    beginning: "You name stakeholders only in general terms (for example, users)"
    progressing: "You describe at least one stakeholder group and its role in shaping the requirements"
    proficient: "You identify several stakeholder groups and describe each group's role in shaping the requirements"
  - weight: !!int "3"
    description: "Team of 3 to 4 with the four lead roles"
    preemerging: "You list no group or roles"
    beginning: "You list a group, but its size is outside 3 to 4 or you omit roles"
    progressing: "You list a group of 3 to 4 and assign some of the project, document, scrum, and code lead roles"
    proficient: "You list a group of 3 to 4, assign the project, document, scrum, and code leads, and state each member's technical expertise and what each member needs to learn"
  - weight: !!int "3"
    description: "Role rotation schedule"
    preemerging: "You give no rotation schedule"
    beginning: "You mention a rotation but give no dates"
    progressing: "You give a rotation, but not every member serves in every role"
    proficient: "You give a rotation every 3 to 5 weeks, and every member serves in every role"
  - weight: !!int "3"
    description: "Minimum viable and aspirant scope"
    preemerging: "You do not describe the scope"
    beginning: "You describe only the minimum viable scope or only the aspirant scope"
    progressing: "You describe both, but you stay vague about what is in and out"
    proficient: "You describe the minimum viable scope (what you must finish to succeed) and the aspirant scope (what you add if time permits), and both name specific features"
  - weight: !!int "3"
    description: "Hourly timeline"
    preemerging: "You give no timeline"
    beginning: "You give a timeline with no hour estimates"
    progressing: "You give hour estimates for some features"
    proficient: "You give an hour estimate for each minimum viable and aspirant feature, based on 8 hours per week per member"
  - weight: !!int "3"
    description: "Intellectual merit and broader impacts"
    preemerging: "You describe neither"
    beginning: "You describe one of them briefly"
    progressing: "You describe both, but in general terms"
    proficient: "You describe both specifically: why the project is worth doing and what is novel about it, and who benefits beyond your group and how"
  - weight: !!int "4"
    description: "Stakeholder questions"
    preemerging: "You include no stakeholder questions"
    beginning: "You include questions, but they are technical or leading"
    progressing: "You write non-technical questions, but they cover only one stakeholder group"
    proficient: "You write non-technical questions for each stakeholder group and ask them of members of that group"
  - weight: !!int "5"
    description: "Stakeholder responses and digest"
    preemerging: "You include no stakeholder feedback"
    beginning: "You show evidence of stakeholder interviews but not their questions and answers"
    progressing: "You include the questions and answers for each group"
    proficient: "You include the questions and answers for each group and a thoughtful digest that translates them into functional requirements"
  - weight: !!int "5"
    description: "Numbered functional requirements"
    preemerging: "You list no functional requirements"
    beginning: "You list some functional requirements, but you do not number them or they are unclear"
    progressing: "You list numbered functional requirements, but one or more are missing or unclear"
    proficient: "You list numbered functional requirements that cover the stakeholder needs, and each one is clear and testable"
  - weight: !!int "5"
    description: "Use case or user story for each requirement"
    preemerging: "You give no use cases or user stories"
    beginning: "You give a use case or user story for fewer than half the requirements"
    progressing: "You give a use case or user story for most requirements"
    proficient: "You give every requirement a use case flowchart or a user story in the form \"As a ..., I need to ..., because ...\""
  - weight: !!int "3"
    description: "Dependency cross-references"
    preemerging: "You do not cross-reference requirements"
    beginning: "You note a few dependencies"
    progressing: "You cross-reference most dependencies between requirements by number"
    proficient: "You cross-reference every dependency between requirements by number (for example, login before project list)"
  - weight: !!int "4"
    description: "Non-functional requirements"
    preemerging: "You give no non-functional requirements"
    beginning: "You give non-functional requirements that do not fit your project"
    progressing: "You give non-functional requirements that are too strict or too minimal for your project scope"
    proficient: "You give reasonable non-functional requirements for your project (hardware, network, computing power, and so on)"
  - weight: !!int "3"
    description: "Gantt chart with sprints and dependencies"
    preemerging: "Your Gantt chart is missing or wrong"
    beginning: "Your Gantt chart is incomplete or does not schedule each sprint"
    progressing: "Your Gantt chart schedules each sprint, and each sprint ends in a prototype, but it shows no dependencies"
    proficient: "Your Gantt chart schedules each sprint, each sprint ends in a prototype or proof of concept, and the chart shows dependencies between tasks"
  - weight: !!int "3"
    description: "Every Gantt task has an owner"
    preemerging: "No task has an owner"
    beginning: "Some tasks have an owner"
    progressing: "Most tasks have a single responsible owner"
    proficient: "Every task has a single responsible group member (a section per person or an assignee column)"
  - weight: !!int "4"
    description: "Press release and outside validation"
    preemerging: "You include no press release"
    beginning: "You include a press release, but it is not written for a layperson or you showed it to no one"
    progressing: "You write a press release for a layperson and show it to fewer than 3 people outside your group"
    proficient: "You write a press release for a layperson, show it to at least 3 people outside your group, report their feedback on feasibility and understanding, and add an FAQ with answers"
  - weight: !!int "4"
    description: "Team repository and website"
    preemerging: "You have no team repository or website"
    beginning: "You have a repository, but not every teammate is a collaborator, or you did not post the reports"
    progressing: "Your shared repository holds the reports, and you protect main or track work with issues, but not both"
    proficient: "Your repository is shared with every teammate and holds the reports as pages, main is protected with required pull request reviews, and you track work as issues tied to sprint milestones"
  - weight: !!int "10"
    description: "Revision from the first draft"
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
    beginning: "You submitted something, but it is in the wrong place or format, or several of these checks fail: the submission links to the website pages for this report, the repository is shared with every member, every link opens, and the team members are listed"
    progressing: "You submitted in the place the schedule names (Canvas, with the link to the project website), with at most one small slip in these checks: the submission links to the website pages for this report, the repository is shared with every member, every link opens, and the team members are listed"
    proficient: "You submitted once, in the place the schedule names (Canvas, with the link to the project website), and every check passes: the submission links to the website pages for this report, the repository is shared with every member, every link opens, and the team members are listed"
  - weight: !!int "5"
    description: "Documentation"
    preemerging: "You wrote no report, so a reader cannot follow your work"
    beginning: "Your report exists, but several parts of this standard are missing or unclear: each section has a heading that matches the page's list, sources and stakeholder inputs are cited, and the numbering is explained"
    progressing: "Your report meets most of this standard, with one or two gaps or unclear steps: each section has a heading that matches the page's list, sources and stakeholder inputs are cited, and the numbering is explained"
    proficient: "Your report meets all of this standard, so a reader who has never seen the work can follow it without asking you: each section has a heading that matches the page's list, sources and stakeholder inputs are cited, and the numbering is explained"
  - weight: !!int "4"
    description: "All required files included"
    preemerging: "You are missing most of the required items: the concept or report, the stakeholder questions and answers, the Gantt chart, the press release and FAQ, and the website page"
    beginning: "You are missing several required items, or they will not open: the concept or report, the stakeholder questions and answers, the Gantt chart, the press release and FAQ, and the website page"
    progressing: "You included all but one required item, and each one opens: the concept or report, the stakeholder questions and answers, the Gantt chart, the press release and FAQ, and the website page"
    proficient: "You included every required item, and each one opens: the concept or report, the stakeholder questions and answers, the Gantt chart, the press release and FAQ, and the website page"
  - weight: !!int "3"
    description: "Nothing extraneous"
    preemerging: "Your submission is cluttered with unrelated material (drafts, old versions beside the final, unrelated files, or stakeholder personal data), or it contains a secret or password"
    beginning: "Your submission includes several unneeded items (drafts, old versions beside the final, unrelated files, or stakeholder personal data), or old and duplicate copies sit beside the final version"
    progressing: "Your submission includes one or two unneeded items (drafts, old versions beside the final, unrelated files, or stakeholder personal data), and no secrets"
    proficient: "Your submission includes only what the assignment asks for. It has none of these: drafts, old versions beside the final, unrelated files, or stakeholder personal data. It has no duplicates or old copies and no secrets."
  - weight: !!int "4"
    description: "Organization"
    preemerging: "Your report has no visible structure, so the grader must hunt for each part"
    beginning: "Your report has some structure, but the order is illogical or the formatting changes from section to section"
    progressing: "Your report follows a sensible order with headings or folders, with a few inconsistencies"
    proficient: "Your report follows the order the assignment lists, with clear headings or folders and consistent formatting throughout"
  - weight: !!int "3"
    description: "Naming"
    preemerging: "Your names follow neither the names the assignment specifies (numbered requirement keys such as R1 and R2, and the numbered element headings the page lists) nor a consistent convention, so the grader cannot tell what each item is"
    beginning: "Some of your names follow the names the assignment specifies (numbered requirement keys such as R1 and R2, and the numbered element headings the page lists) or a consistent convention you chose, but many are generic (for example final2, untitled, or doc1)"
    progressing: "Most of your names follow the names the assignment specifies (numbered requirement keys such as R1 and R2, and the numbered element headings the page lists) or a consistent convention you chose, with one or two unclear names"
    proficient: "Every name follows the names the assignment specifies (numbered requirement keys such as R1 and R2, and the numbered element headings the page lists) or, where the assignment specifies none, a reasonable convention you chose and applied consistently, and each name says what the item is"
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
## What to Do

The Requirements Report is the first of the four graded project documents (Requirements, Objects/API Summary, Test Plan, and User Manual).  It is submitted in **two installments**: **Part 1 (Project Concept)** early in the semester, in which you propose what you will build, for whom, and with what team; and the **full report** a few weeks later, which incorporates a (possibly revised) Part 1 along with your stakeholder-informed functional and non-functional requirements and project schedule.  Each installment is submitted and graded on the schedule; the full report is graded using the complete rubric on this page, and Part 1 using its Project Concept criteria.

## Cybersecurity projects

If you are a Cybersecurity major, choose a cybersecurity project. In a mixed team, choose a project that meets this requirement for every Cybersecurity major on the team. Any team may choose this track. Identify the security decision your software supports and whose information or access depends on that decision. Confirm your track with the instructor at the concept stage.

Every student must create a private repository for their results. Include a README, the work you can share, instructions for reproducing your results and a summary of what you learned. Use synthetic examples. Keep grades, feedback about classmates, credentials and other people's data out of the repository and its history. Give the instructor private access. You may choose to make your own work public after checking the entire history and confirming that you have permission to share every file. Publication is optional and earns no points.

The optional Cybersecurity Capstone exercise is separate. It does not replace the project requirement for Cybersecurity majors.

The [Ursinus College catalog](https://www.ursinus.edu/academics/catalog/courses/mathematics-and-computer-science/) and [department requirements](https://www.ursinus.edu/academics/mathematics-computer-science-and-statistics/requirements/) list three B.S. in Cybersecurity program outcomes under Cybersecurity, Program Outcomes. Accessed December 31, 2026. The following summaries follow the published order.

1. Use established frameworks to plan, implement and assess safeguards, detect threats and respond to incidents.
2. Put policies, procedures and emergency measures into practice while meeting legal requirements and protecting rights and assets.
3. Weigh ethical, legal, psychological and social effects when deciding how to protect privacy, human rights and security.

For cybersecurity projects, use the cybersecurity criteria on each project page. These criteria replace the standard final rubric for that document. All other projects use the standard rubric. Each final document is scored out of 100. The concept still belongs to the requirements category. Course weights, deadlines and draft feedback stay the same.

### Scoring each criterion

Award 40 or 30 for complete evidence another person can check, 30 or 22.5 for sound work with one missing connection, 20 or 15 for a partial example that leaves the central claim unverified, and 0 for missing or unrelated evidence. Add the three scores. The first number applies to the 40-point column and the second to either 30-point column.

### Project concept rubric for cybersecurity projects

| Criterion | Points | What to show |
| --- | ---: | --- |
| Safeguards and evidence | 40 | Identify an asset and a plausible loss. Select a relevant framework outcome and state a measurable success condition. |
| Policies and response | 30 | Identify a policy or legal obligation. Name the role responsible for responding if protection fails. |
| People and rights | 30 | Identify affected users, describe a harm and explain how you will check your assumption about their needs. |

### Requirements rubric for cybersecurity projects

| Criterion | Points | What to show |
| --- | ---: | --- |
| Safeguards and evidence | 40 | Number each protection requirement. Connect it to the selected framework and give a testable acceptance condition. |
| Policies and response | 30 | Cite an applicable obligation and translate it into rules for routine access, escalation and recovery. Identify the owner of each rule. |
| People and rights | 30 | Describe a realistic user decision, a privacy or access risk and an acceptance condition that protects the affected person. |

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
- Be clear about the problem you are solving, and for whom you plan to solve those problems
3. A description of your stakeholder groups
4. The technical expertise of your project group, as well as each member's roles and responsibilities
- A discussion of technical aspects your group may need to learn in order to be successful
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

Keep the team repository private and give each teammate and the instructor access. Put the reports in Markdown and link them from a README. Use the private README link wherever a deliverable requests a project website. For your own results, create your own private repository. You decide whether to publish your own work. Do not publish shared files or anyone else's data.

### Setting Up Your Team Repository

Your shared repository is also where you will practice the collaboration workflow that real teams use, so set it up deliberately (the mechanics are covered in the [git assignment](../Assignments/git)):

1. One member creates the repository and, under **Settings** then **Collaborators**, adds **every teammate** so that all of you can push branches and review each other's work.
2. **Protect the `main` branch** (**Settings**, then **Branches**): require a pull request with at least one approving review before merging, and -- once you have set up [continuous integration](../Activities/CICD) -- require the test check to pass.  No one, including the repository owner, should push directly to `main`.
3. Do your work on branches and integrate it through **Pull Requests** that a teammate reviews and approves, so that every change is seen by at least two people before it reaches `main`.
4. Track your tasks as **GitHub Issues**, assigned to owners and grouped into milestones that mirror the sprints in your [Gantt chart](../Activities/Gantt); reference the issue a pull request resolves with `Closes #<n>`.

This is exactly the branch -> pull request -> review -> merge cycle from the git assignment, applied to your real project from day one.

## What to Turn In

Submit in Canvas the link to the pages on your project website for this report. The same list applies to the first draft, with the parts it covers.

1. **Part 1 (Project Concept)**: one concept page on your project website with all nine required elements, in the order listed above, and a list of team roles. Submit the roster privately to the instructor.
2. **Full report**: one requirements page with your stakeholder questions, responses, and reflections, the numbered functional requirements (R1, R2, and so on) with their use cases or user stories, the non-functional requirements, the Gantt chart with an owner for every task, and the press release with its frequently asked questions.
3. Share the team repository with every member, and make sure every link opens for the grader.
4. Leave out earlier drafts beside the final, unrelated files, and personal data from your stakeholders. Add a `.gitignore` file so build output and editor files stay out of the repository.
5. One person submits the link for the group, and everyone is listed as a member.

Name your pages and files clearly and use the same convention throughout.

## Self-Check

- Does the concept have all nine required elements?
- Does each functional requirement have a use case or user story, and does each Gantt task have one owner?
- Did you talk to real stakeholders, and do your requirements come from what they said?
