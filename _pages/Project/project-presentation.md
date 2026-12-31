---
layout: assignment
permalink: /Project/Presentation
title: "CS375: Software Engineering - Code and Presentation"


info:
  coursenum: CS375
  purpose: "Present what your team built, show it working, and show that you can explain and defend the code."
  points: 100
  goals:
    - To prepare and present a medium-sized software project from a technical and user perspective

  contract:
    a: 
    - "Each item required for a grade of B is included"
    - "You present your part of the project in person."
    - "The proposed group consisted of the specified number of group members"
    - "The project website includes links to the software repository and all relevant documents from the course"
    - "A software demo was included with the project"
    - "The presentation included a review of the codebase"
    - "The project website includes a video of a usage demonstration"
    b:
    - "Each item required for a grade of C is included"
    - "The presentation includes a summary of the project concept, stakeholders, requirements, Objects/API summary, and test plan"
    - "The project submitted was substantially consistent with the project proposed to and approved by the Professor"
    - "Each member of the group has a speaking role during the presentation"
    c:
    - "Each item required for a grade of D is included"
    d:
    - "Each member of the group makes meaningful contributions to the implementation of the project, demonstrated through version control commits or comments in the code"
  rubric:
  - weight: !!int "5"
    description: "Summary of concept, stakeholders, and requirements"
    preemerging: "You summarize none of the concept, stakeholders, or requirements"
    beginning: "You summarize one of the three"
    progressing: "You summarize two of the three, or all three with gaps"
    proficient: "You summarize the concept, the stakeholders, and the requirements clearly, each in its own part"
  - weight: !!int "5"
    description: "Summary of Objects/API and test plan"
    preemerging: "You summarize neither the Objects/API Summary nor the test plan"
    beginning: "You mention one of the two"
    progressing: "You summarize both, with gaps"
    proficient: "You summarize the Objects/API Summary and the test plan clearly, and show how the tests relate to the design"
  - weight: !!int "7"
    description: "Review of the codebase"
    preemerging: "You include no review of the code"
    beginning: "You show code without explaining it"
    progressing: "You explain some key modules"
    proficient: "You review the codebase structure and key modules, and show how they trace to the requirements"
  - weight: !!int "8"
    description: "Software demo"
    preemerging: "You show no demo"
    beginning: "Your demo fails, or you show only slides"
    progressing: "Your demo shows some major features working"
    proficient: "You run a live demo that shows the major features working as your requirements describe"
  - weight: !!int "4"
    description: "Length and question time"
    preemerging: "Your presentation is well off the target (under 10 or over 30 minutes)"
    beginning: "Your presentation is off by 5 or more minutes, or leaves no time for questions"
    progressing: "Your presentation is within about 5 minutes of 15 minutes of speaking and demo"
    proficient: "You speak and demo for about 15 minutes, leave about 5 minutes for questions, and answer them"
  - weight: !!int "6"
    description: "Every member has a speaking role. If you present virtually, your overall project grade cannot exceed a B. If you do not present, it cannot exceed a C."
    preemerging: "Only one member speaks"
    beginning: "Fewer than half the members speak"
    progressing: "Most members speak"
    proficient: "Every member of your group speaks"
  - weight: !!int "4"
    description: "Rehearsed and professional delivery"
    preemerging: "You show no rehearsal: members do not know the order or the material"
    beginning: "You pause for long stretches, read from slides, or miss handoffs"
    progressing: "You deliver mostly smoothly, with a few stumbles at handoffs"
    proficient: "You deliver smoothly, hand off cleanly, address the audience, and dress appropriately"
  - weight: !!int "6"
    description: "Consistency with the approved project"
    preemerging: "Your project is unrelated to the one you proposed"
    beginning: "Your project differs substantially from your proposal, and you do not explain why"
    progressing: "Your project is mostly consistent with your proposal, and you explain the changes"
    proficient: "Your project is substantially consistent with the project the instructor approved, and you explain any change"
  - weight: !!int "3"
    description: "Group size as proposed"
    preemerging: "Your group differs from your proposal, and you do not explain why"
    beginning: "Your group has fewer members than you proposed"
    progressing: "Your group differs by one member, and you explain why"
    proficient: "Your group has the number of members you specified"
  - weight: !!int "6"
    description: "Working software"
    preemerging: "Your software does not build or run"
    beginning: "Your software runs with major failures"
    progressing: "Your software runs, with minor failures in some features"
    proficient: "Your software builds and runs from the README steps, and the features in your requirements work"
  - weight: !!int "8"
    description: "Meaningful contribution by each member"
    preemerging: "Your commits show no contribution from some members"
    beginning: "Your commits show contributions from only half the group"
    progressing: "Each member has commits or code comments, but some are minor"
    proficient: "Each member made meaningful contributions to the implementation, shown through version control commits or comments in the code"
  - weight: !!int "5"
    description: "Project website links"
    preemerging: "Your website does not link to the repository or the documents"
    beginning: "Your website links to some documents"
    progressing: "Your website links to the repository and most documents"
    proficient: "Your website links to the repository and to all relevant course documents, and every link works"
  - weight: !!int "5"
    description: "Demo video on the website"
    preemerging: "You include no demo video"
    beginning: "You include a video, but it does not play or shows little"
    progressing: "Your video shows some of the major features"
    proficient: "You upload (or link) a short video of the major features on your website, and it plays"
  - weight: !!int "5"
    description: "Submitted on time"
    preemerging: "The group's submission arrived after the deliverable closed (10 days past the due date, or in finals week), or never arrived, so it earns no credit"
    beginning: "The group's submission arrived 5 to 10 days after the due date, so the late penalty of 10% per day is at least 50%"
    progressing: "The group's submission arrived 1 to 4 days after the due date, so the late penalty of 10% per day applies"
    proficient: "The group's submission is time-stamped on or before the due date and time, with no late penalty"
  - weight: !!int "4"
    description: "Submission logistics"
    preemerging: "Nothing is in the place the schedule names, with the link to the website, repository, and slides, or the grader cannot open what was submitted"
    beginning: "You submitted something, but it is in the wrong place or format, or several of these checks fail: the presentation and codebase are posted on the website, the repository link opens, and the presentation was given at the scheduled time"
    progressing: "You submitted in the place the schedule names, with the link to the website, repository, and slides, with at most one small slip in these checks: the presentation and codebase are posted on the website, the repository link opens, and the presentation was given at the scheduled time"
    proficient: "You submitted once, in the place the schedule names, with the link to the website, repository, and slides, and every check passes: the presentation and codebase are posted on the website, the repository link opens, and the presentation was given at the scheduled time"
  - weight: !!int "5"
    description: "Documentation"
    preemerging: "You wrote no README or code comments, so a reader cannot follow your work"
    beginning: "Your README and code comments exist, but several parts of this standard are missing or unclear: the README says how to build, run, and test, and the code has comments or docstrings that explain the key modules"
    progressing: "Your README and code comments meet most of this standard, with one or two gaps or unclear steps: the README says how to build, run, and test, and the code has comments or docstrings that explain the key modules"
    proficient: "Your README and code comments meet all of this standard, so a reader who has never seen the work can follow it without asking you: the README says how to build, run, and test, and the code has comments or docstrings that explain the key modules"
  - weight: !!int "4"
    description: "All required files included"
    preemerging: "You are missing most of the required items: the presentation slides, the codebase link, the demo video, and the links to every course document"
    beginning: "You are missing several required items, or they will not open: the presentation slides, the codebase link, the demo video, and the links to every course document"
    progressing: "You included all but one required item, and each one opens: the presentation slides, the codebase link, the demo video, and the links to every course document"
    proficient: "You included every required item, and each one opens: the presentation slides, the codebase link, the demo video, and the links to every course document"
  - weight: !!int "3"
    description: "Nothing extraneous"
    preemerging: "Your submission is cluttered with unrelated material (build output, dependency folders such as node_modules and venv, large data, or old copies of slides), or it contains a secret or password"
    beginning: "Your submission includes several unneeded items (build output, dependency folders such as node_modules and venv, large data, or old copies of slides), or old and duplicate copies sit beside the final version"
    progressing: "Your submission includes one or two unneeded items (build output, dependency folders such as node_modules and venv, large data, or old copies of slides), and no secrets"
    proficient: "Your submission includes only what the assignment asks for. It has none of these: build output, dependency folders such as node_modules and venv, large data, or old copies of slides. It has no duplicates or old copies and no secrets."
  - weight: !!int "4"
    description: "Organization"
    preemerging: "Your repository and slides have no visible structure, so the grader must hunt for each part"
    beginning: "Your repository and slides have some structure, but the order is illogical or the formatting changes from section to section"
    progressing: "Your repository and slides follow a sensible order with headings or folders, with a few inconsistencies"
    proficient: "Your repository and slides follow the order the assignment lists, with clear headings or folders and consistent formatting throughout"
  - weight: !!int "3"
    description: "Naming"
    preemerging: "Your names follow neither the names the assignment specifies (a title on each slide) nor a consistent convention, so the grader cannot tell what each item is"
    beginning: "Some of your names follow the names the assignment specifies (a title on each slide) or a consistent convention you chose, but many are generic (for example final2, untitled, or doc1)"
    progressing: "Most of your names follow the names the assignment specifies (a title on each slide) or a consistent convention you chose, with one or two unclear names"
    proficient: "Every name follows the names the assignment specifies (a title on each slide) or, where the assignment specifies none, a reasonable convention you chose and applied consistently, and each name says what the item is"

tags:
  - project
  
---
## Cybersecurity project rubric

If you are doing a cybersecurity project, use these criteria in place of the standard final rubric below. See [project choice, repository access and scoring](./Requirements#cybersecurity-projects) for the three program outcomes and how to earn partial credit. All other projects use the standard rubric. A private documentation index shared with the instructor counts as your project website.

| Criterion | Points | What to show |
| --- | ---: | --- |
| Safeguards and evidence | 40 | Demonstrate the implemented safeguard with synthetic data. Compare results with the original acceptance condition and explain a limitation. |
| Policies and response | 30 | Demonstrate how the team follows its response procedure and verifies recovery. Identify any remaining compliance gap. |
| People and rights | 30 | Show how a user experiences the decision. Defend a tradeoff involving privacy or rights and explain what evidence would change your choice. |

## What to Do

Submit your final presentation and codebase.  Each member of your group should have a speaking role in the presentation, which should last approximately 20 minutes (15 minutes speaking and demonstration, with 5 minutes of questions and answers).  You should rehearse your presentation as a group at least once before presenting!  Dress appropriately for the presentation, if you are able.

Your presentation should summarize your project concept, stakeholders, requirements, Objects/API summary, and test plan, and should also include a review of the codebase and a demo of the software.

### Website

Include your presentation and a link to your project github codebase on the project website.  Record a short demo of the major features of the software to a video, and upload the video to your website.  You can use Screencast-o-Matic ([https://screencast-o-matic.com/](https://screencast-o-matic.com/)) for this purpose, and can upload your work to youtube (or upload and link to the file on your webiste directly).

## What to Turn In

Submit in Canvas the link to your project website, which holds everything below. Give the presentation at the time you are scheduled.

1. Your slides (a PDF or a link to the slides), with a title on each slide.
2. The link to your project GitHub repository with your codebase, shared with every member and the instructor.
3. A short demo video of the major features, uploaded to or linked from the website (for example, a YouTube link).
4. Leave out build output, dependency folders (`node_modules`, virtual environments), large data, credentials, and old copies of the slides. Use a `.gitignore` file to keep them out.
5. One person submits the link for the group. Every member takes a speaking role.

Name your files clearly and use the same convention throughout.

## Self-Check

- Does every member have a speaking role?
- Did you record the demo, and is it linked from the website?
- Is the repository shared with every member and the instructor?
