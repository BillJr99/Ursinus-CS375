---
layout: assignment
permalink: /Project/DocumentationFinalReport
title: "CS375: Software Engineering - User Manual and Technical Documentation"


info:
  coursenum: CS375
  purpose: "Document your software so that a non-technical user can use it and the next developer can build, deploy and test it."
  points: 100
  goals:
    - To prepare a final user manual and technical manual for a medium-sized software project
    - To organize the project documentation so the instructor can open every page

  contract:
    a: 
    - "Each item required for a grade of B is included"
    - "The instructor can open the user manual and technical documentation from the project index"
    - "The manual is written to a standard such that it represents the culmination of knowledge that the group would have wished for prior to starting the project."
    - "The manual includes results from stakeholders or group members executing the user acceptance test plan"
    b:
    - "Each item required for a grade of C is included"
    - "The manual includes figures and tables as appropriate to communicate with their respective audiences"
    - "The manual includes a code coverage report from the software test plan indicating full test coverage, and links to a passing continuous integration run"
    - "The user manual section is written in a non-technical way"
    c:
    - "Each item required for a grade of D is included"
    - "The technical documentation section describes how to deploy the system, and the user manual section describes how to operate the software"
    d:
    - "Both the user manual and technical documentation sections are included"
  first_draft:
    description: "A short first draft, scored 1 to 3 in each category. Submit it by its due date and use the feedback in your final draft."
    rubric:
      - description: "User manual: purpose and getting started"
        one: "The purpose and the first steps are missing."
        two: "The purpose is stated, with the first steps thin or missing."
        three: "The purpose and the getting-started steps let a newcomer begin without help."
      - description: "User manual: tasks and screenshots"
        one: "No tasks or screenshots are drafted."
        two: "Some tasks are drafted, with screenshots missing or unlabeled."
        three: "Each major task has numbered steps and a labeled screenshot or figure."
      - description: "Technical documentation: build and deployment"
        one: "No build or deployment instructions are drafted."
        two: "Build or deployment steps are started, with prerequisites or steps missing."
        three: "The build and deployment steps are complete enough for a new developer to follow."
      - description: "Architecture overview"
        one: "No architecture overview is drafted."
        two: "An overview names the parts, with the data flow or the deploy path missing."
        three: "The overview shows the parts and how they fit, with the deploy path."
      - description: "Submitted on time"
        one: "Submitted two or more days late, or not at all."
        two: "Submitted up to one day late."
        three: "Submitted on or before the due date and time."
      - description: "Files, organization and naming"
        one: "Files are missing, out of order, or named so a reader cannot tell whose work they are."
        two: "The main files are present and open, with one lapse in order or naming."
        three: "The draft files are present, open, and named in one consistent convention."
  rubric:
  - weight: !!int "5"
    description: "User manual: purpose and getting started"
    preemerging: "Your manual does not say what the software is for or how to start"
    beginning: "You state the purpose, but give no steps to get started"
    progressing: "You give the purpose and the first steps, with a gap a new user would trip on"
    proficient: "You state what the software is for and how to get started, so a newcomer can begin without help"
  - weight: !!int "6"
    description: "User manual: one task per functional requirement"
    preemerging: "You describe no tasks"
    beginning: "You describe tasks for fewer than half of the functional requirements"
    progressing: "You describe tasks for most requirements, with steps that skip details"
    proficient: "You give numbered steps for each major task, one task for each functional requirement"
  - weight: !!int "5"
    description: "Screenshots and figures"
    preemerging: "You include no screenshots or figures"
    beginning: "You include a few screenshots, but they are unlabeled or unreadable"
    progressing: "You illustrate most tasks with screenshots and figures"
    proficient: "You illustrate each task and the architecture with labeled screenshots, figures, and tables suited to their readers"
  - weight: !!int "5"
    description: "Non-technical voice of the user manual"
    preemerging: "You write your manual for developers"
    beginning: "You mix technical terms into your manual without explaining them"
    progressing: "You write your manual mostly in non-technical language, with a few unexplained terms"
    proficient: "You write your manual without jargon, so someone from a stakeholder group could follow it without help from your team"
  - weight: !!int "5"
    description: "Technical documentation: obtaining and building"
    preemerging: "You give no instructions to get or build the system"
    beginning: "You give some commands, with steps missing"
    progressing: "You give obtain and build steps, with one missing prerequisite"
    proficient: "You give complete steps to obtain, build, and test the system, including prerequisites, so a new developer can build it from scratch"
  - weight: !!int "5"
    description: "Technical documentation: deployment"
    preemerging: "You do not describe deployment"
    beginning: "You mention deployment in a sentence"
    progressing: "You describe deployment, but do not refer to the CI/CD pipeline"
    proficient: "You describe deployment step by step and refer to the CI/CD pipeline, so someone else could deploy the system"
  - weight: !!int "4"
    description: "Architecture overview"
    preemerging: "You give no architecture overview"
    beginning: "You give a diagram or paragraph with no link to your design"
    progressing: "You give an overview that does not reference the Objects/API Summary"
    proficient: "You give an overview that references the Objects/API Summary and shows how the pieces fit"
  - weight: !!int "3"
    description: "Configuration and environment variables"
    preemerging: "You do not describe configuration"
    beginning: "You list some environment variables or settings"
    progressing: "You list all settings without explaining them"
    proficient: "You list every environment variable, credential name, and setting with what it does, and show no secret values"
  - weight: !!int "4"
    description: "Unit test results"
    preemerging: "You report no test results"
    beginning: "You report a test count, but not how many passed"
    progressing: "You report how many unit tests passed"
    proficient: "You run the unit tests and report how many passed and how many failed, with the reason for each failure"
  - weight: !!int "4"
    description: "Code coverage report"
    preemerging: "You include no coverage report"
    beginning: "You mention coverage without a report"
    progressing: "You include a coverage report that shows less than full coverage and do not explain the gap"
    proficient: "You include the coverage report from your test plan, and it shows full coverage or you explain each uncovered part"
  - weight: !!int "4"
    description: "Passing continuous integration run"
    preemerging: "You link no CI run"
    beginning: "You link a CI run that is failing"
    progressing: "You link a passing run, but not the latest one"
    proficient: "You link to (or include a screenshot of) a passing CI run on your final main branch"
  - weight: !!int "4"
    description: "User acceptance test results"
    preemerging: "You include no acceptance test results"
    beginning: "You report results for some tests"
    progressing: "You report results for most tests, without saying who ran them"
    proficient: "You report the result of every user acceptance test and who ran it (stakeholders or group members)"
  - weight: !!int "5"
    description: "Access to the documentation index"
    preemerging: "You provide no documentation link"
    beginning: "You provide a link, but the instructor cannot open the documentation"
    progressing: "The instructor can open the index, but some required pages are missing or unreachable"
    proficient: "You place the documentation index link at the top of your submission. The instructor can open every required page from it with the access you granted"
  - weight: !!int "4"
    description: "Landing page and links"
    preemerging: "You have no landing page"
    beginning: "You have a landing page with several broken links"
    progressing: "Your landing page describes the project and links to most documents"
    proficient: "Your landing page describes the project and links to the user manual, the technical documentation, your Requirements, Objects/API Summary, and Test Plan, and the repository, and every link works"
  - weight: !!int "10"
    description: "Use of first-draft feedback"
    preemerging: "No sign that the first-draft feedback was read, and the revision does not mention it."
    beginning: "The feedback is mentioned, but the revision changes little."
    progressing: "The revision changes things in response to the feedback, and a short note says what changed and why."
    proficient: "The revision responds to the feedback throughout, and a short reflection says what changed, what did not, and why."
  - weight: !!int "5"
    description: "Submitted on time"
    preemerging: "Not submitted before it closes, 10 days after the due date."
    beginning: "Submitted two or more days late, before it closes. The 10% per day late penalty also applies."
    progressing: "Submitted up to one day late. The 10% late penalty also applies."
    proficient: "Submitted on or before the due date and time."
  - weight: !!int "4"
    description: "Submission logistics"
    preemerging: "Nothing is in the place the schedule names, with the documentation index link at the top, or the grader cannot open what was submitted"
    beginning: "You submitted something, but it is in the wrong place or format, or several of these checks fail: the instructor can open the index, the repository is shared with every member, and the index links to the submitted revision"
    progressing: "You submitted in the place the schedule names, with the documentation index link at the top, with at most one small slip in these checks: the instructor can open the index, the repository is shared with every member, and the index links to the submitted revision"
    proficient: "You submitted once, in the place the schedule names, with the documentation index link at the top, and every check passes: the instructor can open the index, the repository is shared with every member, and the index links to the submitted revision"
  - weight: !!int "4"
    description: "Documentation"
    preemerging: "You wrote no manual, so a reader cannot follow your work"
    beginning: "Your manual exists, but several parts of this standard are missing or unclear: the manual is complete and written for a reader who has never used the project, and includes the project's README with how to run it"
    progressing: "Your manual meets most of this standard, with one or two gaps or unclear steps: the manual is complete and written for a reader who has never used the project, and includes the project's README with how to run it"
    proficient: "Your manual meets all of this standard, so a reader who has never seen the work can follow it without asking you: the manual is complete and written for a reader who has never used the project, and includes the project's README with how to run it"
  - weight: !!int "4"
    description: "All required files included"
    preemerging: "You are missing most of the required items: the user manual, the technical documentation, the coverage report, the CI run link, the test results, and the landing page"
    beginning: "You are missing several required items, or they will not open: the user manual, the technical documentation, the coverage report, the CI run link, the test results, and the landing page"
    progressing: "You included all but one required item, and each one opens: the user manual, the technical documentation, the coverage report, the CI run link, the test results, and the landing page"
    proficient: "You included every required item, and each one opens: the user manual, the technical documentation, the coverage report, the CI run link, the test results, and the landing page"
  - weight: !!int "3"
    description: "Nothing extraneous"
    preemerging: "Your submission is cluttered with unrelated material (build output, node_modules, large data, or old drafts of the manual), or it contains a secret or password"
    beginning: "Your submission includes several unneeded items (build output, node_modules, large data, or old drafts of the manual), or old and duplicate copies sit beside the final version"
    progressing: "Your submission includes one or two unneeded items (build output, node_modules, large data, or old drafts of the manual), and no secrets"
    proficient: "Your submission includes only what the assignment asks for. It has none of these: build output, node_modules, large data, or old drafts of the manual. It has no duplicates or old copies and no secrets."
  - weight: !!int "4"
    description: "Organization"
    preemerging: "Your documentation index has no visible structure, so the grader must hunt for each part"
    beginning: "Your documentation index has some structure, but the order is illogical or the formatting changes from section to section"
    progressing: "Your documentation index follows a sensible order with headings or folders, with a few inconsistencies"
    proficient: "Your documentation index follows the order the assignment lists, with clear headings or folders and consistent formatting throughout"
  - weight: !!int "3"
    description: "Naming"
    preemerging: "Your names follow neither the names the assignment specifies (page names that match the links on your landing page) nor a consistent convention, so the grader cannot tell what each item is"
    beginning: "Some of your names follow the names the assignment specifies (page names that match the links on your landing page) or a consistent convention you chose, but many are generic (for example final2, untitled, or doc1)"
    progressing: "Most of your names follow the names the assignment specifies (page names that match the links on your landing page) or a consistent convention you chose, with one or two unclear names"
    proficient: "Every name follows the names the assignment specifies (page names that match the links on your landing page) or, where the assignment specifies none, a reasonable convention you chose and applied consistently, and each name says what the item is"

  readings:
    - rlink: "https://docs.github.com/en/pages/quickstart"
      rtitle: "GitHub Pages Quickstart"

tags:
  - project
  
---
## Cybersecurity project rubric

If you are doing a cybersecurity project, use these criteria in place of the standard final rubric below. See [project choice, repository access and scoring](./Requirements#cybersecurity-projects) for the three program outcomes and how to earn partial credit. All other projects use the standard rubric. A private documentation index shared with the instructor counts as your project website.

| Criterion | Points | What to show |
| --- | ---: | --- |
| Safeguards and evidence | 40 | Give reproducible instructions to configure and verify the implemented safeguards. Include expected results and known limits. |
| Policies and response | 30 | Document the routine procedure, escalation contact by role and recovery checklist. Cite the obligation each step supports. |
| People and rights | 30 | Explain what information the system retains, how a user can correct an error and where to request help. |

## What to Do

The User Manual (formerly called the Final Report) is the last of the four graded project documents (Requirements, Objects/API Summary, Test Plan, and User Manual).  It documents the work that you've done so that a) non-technical audiences can use your software, and b) technical users can deploy, maintain, and enhance your project.

You might consider writing the manual in a way that would have benefitted you months ago when you first started the project, or in a way that would benefit you a year from now when you've forgotten all the details.  Screenshots and figures are essential here, as you are communicating your work to a broad audience.

### The User Manual Section

Written for a non-technical reader: what the software is for, how to get started, and how to perform each major task (one per functional requirement), illustrated with screenshots.  A good test: someone from your stakeholder group should be able to follow it without help from your team.

### The Technical Documentation Section

Written for the next developer: how to obtain, build, deploy (see your [CI/CD pipeline](../Activities/CICD)), and test the system; an overview of the architecture referencing your [Objects/API Summary](./Design); and any environment variables, credentials, or configuration the system needs.

### Code Coverage Report

In this manual, include the results of your test plans: execute your unit tests, and indicate how many passed.  Also include the code coverage report, and a link to (or screenshot of) a passing continuous integration run.  Indicate the results of each user acceptance test that your stakeholders (or, if they are unavailable, your project group members) executed.

### Share your documentation

Link the manual, technical documentation, reports and test results from the README in your private team repository. Give every teammate and the instructor access. Ask a teammate to open each link. You can earn full credit without making any material public.

### Optional: publish your documentation

Publishing earns no points. Before making the repository or any pages public, check the full commit history and every file for private information and material you lack permission to share. Get every team member's agreement. If anyone prefers to keep the project private, use the private index above.

1. Put an `index.md` landing page and the Markdown reports you have permission to publish in the repository root or in `/docs`. Link the reports from the landing page.
2. On GitHub, open **Settings**, then **Pages**. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select `main` and either `/ (root)` or `/docs` to match the folder you used. Click **Save**.
4. When GitHub displays the site address, open it and test every link. You can include the site address alongside your private submission.

## First Draft

Submit a first draft of the manual by its due date. It goes to the same Canvas assignment as the final manual, so say in your README that it is the draft. The draft gives the purpose and getting-started steps, drafts the task sections with screenshots, and starts the technical build and deployment instructions. Bring your questions for feedback.

## What to Turn In

Submit in Canvas the link to your documentation index, placed at the top of your submission.

1. The documentation index, with a landing page, the user manual, the technical documentation, the code coverage report with your test results, and links to your Requirements Report, Objects/API Summary, and Test Plan and to the repository.
2. Share the repository with every member of your group, and make sure the instructor can open the index.
3. Leave out build output, `node_modules`, large data files, credentials, environment files, and old drafts of the manual. Use a `.gitignore` file to keep them out.
4. One person submits the URL for the group.

Name your pages clearly and use the same convention throughout, so the links on your landing page match the files.

## Self-Check

- Can someone from your stakeholder group follow the manual with no help?
- Can the instructor open the index, with every report linked from the landing page?
- Does it include the test results and the coverage report?
