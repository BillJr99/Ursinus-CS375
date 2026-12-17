---
layout: assignment
permalink: /Project/Presentation
title: "CS375: Software Engineering - Code and Presentation"


info:
  coursenum: CS375
  points: 100
  goals:
    - To prepare and present a medium-sized software project from a technical and user perspective

  contract:
    a: 
    - "Each item required for a grade of B is included"
    - "The proposed group consisted of the specified number of group members"
    - "The project website includes links to the software repository and all relevant documents from the course"
    - "A software demo was included with the project"
    - "The presentation included a review of the codebase"
    - "The project website includes a video of a usage demonstration"
    b:
    - "Each item required for a grade of C is included"
    - "The presentation includes a summary of the project concept, stakeholders, requirements, Objects/API summary, and test plan"
    - "The project submitted was substantially consistent with the project proposed to and approved by the Professor"
    c:
    - "Each item required for a grade of D is included"
    - "Each member of the group has a speaking role during the presentation"
    d:
    - "Each member of the group makes meaningful contributions to the implementation of the project, demonstrated through version control commits or comments in the code"
  rubric:
  - weight: !!int "5"
    description: "Summary of concept, stakeholders, and requirements"
    preemerging: "The presentation does not summarize these"
    beginning: "One of the three is summarized"
    progressing: "Two of the three are summarized, or all three with gaps"
    proficient: "The concept, the stakeholders, and the requirements are each summarized clearly"
  - weight: !!int "5"
    description: "Summary of Objects/API and test plan"
    preemerging: "Neither is summarized"
    beginning: "One of the two is mentioned"
    progressing: "Both are summarized, with gaps"
    proficient: "The Objects/API summary and the test plan are each summarized clearly, with how the tests relate to the design"
  - weight: !!int "7"
    description: "Review of the codebase"
    preemerging: "No review of the code is included"
    beginning: "The code is shown without explanation"
    progressing: "Some key modules are explained"
    proficient: "The presentation reviews the codebase structure and key modules and shows how they trace to the requirements"
  - weight: !!int "8"
    description: "Software demo"
    preemerging: "No demo is shown"
    beginning: "A demo is attempted but fails, or shows only slides"
    progressing: "A demo shows some major features working"
    proficient: "A live demo of the software shows the major features working as the requirements describe"
  - weight: !!int "4"
    description: "Length and question time"
    preemerging: "The presentation is well off the target (under 10 or over 30 minutes)"
    beginning: "The presentation is off by 5 or more minutes, or has no time for questions"
    progressing: "The presentation is within about 5 minutes of 15 minutes of speaking and demo"
    proficient: "The presentation is about 15 minutes of speaking and demo with about 5 minutes of questions, and questions are answered"
  - weight: !!int "6"
    description: "Every member has a speaking role"
    preemerging: "Only one member speaks"
    beginning: "Fewer than half the members speak"
    progressing: "Most members speak"
    proficient: "Every member of the group has a speaking role"
  - weight: !!int "4"
    description: "Rehearsed and professional delivery"
    preemerging: "The presentation shows no rehearsal: members do not know the order or material"
    beginning: "The presentation has long pauses, reading from slides, or handoffs that are missed"
    progressing: "The presentation is mostly smooth, with a few stumbles at handoffs"
    proficient: "The presentation is smooth, handoffs are clean, the audience is addressed, and the group dressed appropriately"
  - weight: !!int "6"
    description: "Consistency with the approved project"
    preemerging: "The project is not related to the one proposed"
    beginning: "The project differs substantially from the proposal, with no explanation"
    progressing: "The project is mostly consistent, with changes explained"
    proficient: "The project is substantially consistent with the project proposed to and approved by the instructor, with any change explained"
  - weight: !!int "3"
    description: "Group size as proposed"
    preemerging: "The group differs from the proposal with no explanation"
    beginning: "The group has fewer members than proposed"
    progressing: "The group differs by one member, with an explanation"
    proficient: "The group has the specified number of members"
  - weight: !!int "6"
    description: "Working software"
    preemerging: "The software does not build or run"
    beginning: "The software runs with major failures"
    progressing: "The software runs, with minor failures in features"
    proficient: "The software builds and runs from the README steps, and the features in the requirements work"
  - weight: !!int "8"
    description: "Meaningful contribution by each member"
    preemerging: "Commits show no contribution from some members"
    beginning: "Commits show contributions from only half the group"
    progressing: "Each member has commits or code comments, but some are minor"
    proficient: "Each member made meaningful contributions to the implementation, shown through version control commits or comments in the code"
  - weight: !!int "5"
    description: "Project website links"
    preemerging: "The website does not link to the repository or documents"
    beginning: "The website links to some documents"
    progressing: "The website links to the repository and most documents"
    proficient: "The website links to the repository and to all relevant documents from the course, and every link works"
  - weight: !!int "5"
    description: "Demo video on the website"
    preemerging: "No demo video is included"
    beginning: "A video is included, but it does not play or shows little"
    progressing: "A video shows some of the major features"
    proficient: "A short video of the major features is uploaded (or linked) on the website and plays"
  - weight: !!int "5"
    description: "Submitted on time"
    preemerging: "The group's submission arrived after the deliverable closed (10 days past the due date, or in finals week), or never arrived, so it earns no credit"
    beginning: "The group's submission arrived 5 to 10 days after the due date, so the late penalty of 10% per day is at least 50%"
    progressing: "The group's submission arrived 1 to 4 days after the due date, so the late penalty of 10% per day applies"
    proficient: "The group's submission is time-stamped on or before the due date and time, with no late penalty"
  - weight: !!int "4"
    description: "Submission logistics"
    preemerging: "Nothing is in the place the schedule names, with the link to the website, repository, and slides, or the grader cannot open what was submitted"
    beginning: "Something was submitted, but it is in the wrong place or format, or several of these checks fail: the presentation and codebase are posted on the website, the repository link opens, and the presentation was given at the scheduled time"
    progressing: "Submitted in the place the schedule names, with the link to the website, repository, and slides with at most one small slip in these checks: the presentation and codebase are posted on the website, the repository link opens, and the presentation was given at the scheduled time"
    proficient: "Submitted once, in the place the schedule names, with the link to the website, repository, and slides, and every check passes: the presentation and codebase are posted on the website, the repository link opens, and the presentation was given at the scheduled time"
  - weight: !!int "5"
    description: "Documentation"
    preemerging: "There is no README and code comments, so a reader cannot tell how to read, build, or run the work"
    beginning: "The README and code comments is present but thin, and parts are missing or hard to follow: the README says how to build, run, and test, and the code has comments or docstrings that explain the key modules"
    progressing: "The README and code comments covers most of what a reader needs (the README says how to build, run, and test, and the code has comments or docstrings that explain the key modules), with one or two gaps or unclear steps"
    proficient: "The README and code comments is complete and clear (the README says how to build, run, and test, and the code has comments or docstrings that explain the key modules), so a reader who has never seen the work can follow it without asking"
  - weight: !!int "4"
    description: "All required files included"
    preemerging: "Most of the required items are missing: the presentation slides, the codebase link, the demo video, and the links to every course document"
    beginning: "Several required items are missing or will not open: the presentation slides, the codebase link, the demo video, and the links to every course document"
    progressing: "All but one of the required items are present and open: the presentation slides, the codebase link, the demo video, and the links to every course document"
    proficient: "Every required item is present and opens: the presentation slides, the codebase link, the demo video, and the links to every course document"
  - weight: !!int "3"
    description: "Nothing extraneous"
    preemerging: "The submission is cluttered with unrelated material (build output, dependency folders (node_modules, venv), large data, credentials, or old copies of slides), or contains a secret or password"
    beginning: "Several unneeded items are included (build output, dependency folders (node_modules, venv), large data, credentials, or old copies of slides), or old and duplicate copies sit beside the final version"
    progressing: "One or two unneeded items are included (build output, dependency folders (node_modules, venv), large data, credentials, or old copies of slides), with no secrets"
    proficient: "Only what the assignment asks for is included: no build output, dependency folders (node_modules, venv), large data, credentials, or old copies of slides, no duplicates or old copies, and no secrets"
  - weight: !!int "4"
    description: "Organization"
    preemerging: "The repository and slides has no visible structure, so the grader must hunt for each part"
    beginning: "The repository and slides has some structure, but the order is illogical or formatting changes from section to section"
    progressing: "The repository and slides follows a sensible order with headings or folders, with a few inconsistencies"
    proficient: "The repository and slides follows the order the assignment lists, with clear headings or folders and consistent formatting throughout"
  - weight: !!int "3"
    description: "Naming"
    preemerging: "Names follow neither the names the assignment specifies (a title on each slide) nor a consistent convention, so the grader cannot tell what each item is"
    beginning: "Some names follow the names the assignment specifies (a title on each slide) or a consistent convention you chose, but many are generic (for example final2, untitled, or doc1)"
    progressing: "Most names follow the names the assignment specifies (a title on each slide) or a consistent convention you chose, with one or two unclear names"
    proficient: "Every name follows the names the assignment specifies (a title on each slide) or, where it specifies none, a reasonable convention you chose and applied consistently, and each name says what the item is"

tags:
  - project
  
---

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
