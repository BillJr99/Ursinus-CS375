---
layout: assignment
permalink: /Project/DocumentationFinalReport
title: "CS375: Software Engineering - User Manual and Technical Documentation"


info:
  coursenum: CS375
  points: 100
  goals:
    - To prepare a final user manual and technical manual for a medium-sized software project
    - To publish the project documentation as a GitHub Pages website

  contract:
    a: 
    - "Each item required for a grade of B is included"
    - "The user manual and technical documentation are published on the project's GitHub Pages website"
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
  rubric:
  - weight: !!int "6"
    description: "User manual: purpose and getting started"
    preemerging: "The manual does not say what the software is for or how to start"
    beginning: "The purpose is stated, but there are no steps to get started"
    progressing: "The purpose and the first steps are given, with a gap a new user would trip on"
    proficient: "The manual states what the software is for and how to get started, written so a newcomer can begin without help"
  - weight: !!int "7"
    description: "User manual: one task per functional requirement"
    preemerging: "No tasks are described"
    beginning: "Tasks are described for fewer than half of the functional requirements"
    progressing: "Tasks are described for most requirements, with steps that skip details"
    proficient: "How to perform each major task, one for each functional requirement, is given in numbered steps"
  - weight: !!int "5"
    description: "Screenshots and figures"
    preemerging: "No screenshots or figures are included"
    beginning: "A few screenshots are included but are unlabeled or unreadable"
    progressing: "Screenshots and figures illustrate most tasks"
    proficient: "Screenshots, figures, and tables illustrate each task and the architecture as appropriate for their audiences, each labeled"
  - weight: !!int "5"
    description: "Non-technical voice of the user manual"
    preemerging: "The user manual is written for developers"
    beginning: "The user manual mixes technical terms with no explanation"
    progressing: "The user manual is mostly non-technical, with a few unexplained terms"
    proficient: "The user manual is written without jargon, and someone from a stakeholder group could follow it without help from the team"
  - weight: !!int "6"
    description: "Technical documentation: obtaining and building"
    preemerging: "No instructions to get or build the system"
    beginning: "Some commands are given, with steps missing"
    progressing: "Obtain and build steps are given, with one missing prerequisite"
    proficient: "Steps to obtain, build, and test the system are complete, including prerequisites, so a new developer can build it from scratch"
  - weight: !!int "6"
    description: "Technical documentation: deployment"
    preemerging: "Deployment is not described"
    beginning: "Deployment is mentioned in a sentence"
    progressing: "Deployment is described, but the CI/CD pipeline is not referenced"
    proficient: "Deployment is described step by step and refers to the CI/CD pipeline, so someone else could deploy the system"
  - weight: !!int "5"
    description: "Architecture overview"
    preemerging: "No architecture overview"
    beginning: "A diagram or paragraph is given with no link to the design"
    progressing: "An overview is given but it does not reference the Objects/API Summary"
    proficient: "An overview of the architecture references the Objects/API Summary and shows how the pieces fit"
  - weight: !!int "3"
    description: "Configuration and environment variables"
    preemerging: "Configuration is not described"
    beginning: "Some environment variables or settings are listed"
    progressing: "All settings are listed, with no explanation"
    proficient: "Every environment variable, credential name, and setting is listed with what it does, and no secret values appear"
  - weight: !!int "5"
    description: "Unit test results"
    preemerging: "No test results are reported"
    beginning: "A test count is reported but not how many passed"
    progressing: "How many unit tests passed is reported"
    proficient: "The unit tests are run, and the count that passed and any that failed (with the reason) are reported"
  - weight: !!int "5"
    description: "Code coverage report"
    preemerging: "No coverage report is included"
    beginning: "Coverage is mentioned with no report"
    progressing: "A coverage report is included but shows less than full coverage with no explanation"
    proficient: "A coverage report from the test plan shows full coverage, or each uncovered part is explained"
  - weight: !!int "4"
    description: "Passing continuous integration run"
    preemerging: "No CI run is linked"
    beginning: "A CI run is linked but it is failing"
    progressing: "A link to a passing run is given, but it is not the latest"
    proficient: "A link to (or screenshot of) a passing CI run on the final main branch is included"
  - weight: !!int "5"
    description: "User acceptance test results"
    preemerging: "No acceptance test results are included"
    beginning: "Results are reported for some tests"
    progressing: "Results are reported for most tests, without saying who ran them"
    proficient: "The result of every user acceptance test is reported, and who executed it (stakeholders or group members)"
  - weight: !!int "6"
    description: "Published as a GitHub Pages website"
    preemerging: "The documentation is not published"
    beginning: "The documentation is in the repository but the site does not load"
    progressing: "The site loads, but some pages are missing or it is not at a public URL"
    proficient: "The manual and documentation are published as a GitHub Pages site at a live, public URL, placed at the top of the submission"
  - weight: !!int "4"
    description: "Landing page and links"
    preemerging: "There is no landing page"
    beginning: "A landing page exists, with several broken links"
    progressing: "A landing page describes the project and links to most documents"
    proficient: "A landing page describes the project and links to the user manual, the technical documentation, the Requirements, Objects/API Summary, and Test Plan, and the repository, and every link works"
  - weight: !!int "5"
    description: "Submitted on time"
    preemerging: "The group's submission arrived after the deliverable closed (10 days past the due date, or in finals week), or never arrived, so it earns no credit"
    beginning: "The group's submission arrived 5 to 10 days after the due date, so the late penalty of 10% per day is at least 50%"
    progressing: "The group's submission arrived 1 to 4 days after the due date, so the late penalty of 10% per day applies"
    proficient: "The group's submission is time-stamped on or before the due date and time, with no late penalty"
  - weight: !!int "4"
    description: "Submission logistics"
    preemerging: "Nothing is in the place the schedule names, with the live GitHub Pages URL at the top, or the grader cannot open what was submitted"
    beginning: "Something was submitted, but it is in the wrong place or format, or several of these checks fail: the URL opens for anyone without signing in, the repository is shared with every member, and the right branch is published"
    progressing: "Submitted in the place the schedule names, with the live GitHub Pages URL at the top with at most one small slip in these checks: the URL opens for anyone without signing in, the repository is shared with every member, and the right branch is published"
    proficient: "Submitted once, in the place the schedule names, with the live GitHub Pages URL at the top, and every check passes: the URL opens for anyone without signing in, the repository is shared with every member, and the right branch is published"
  - weight: !!int "5"
    description: "Documentation"
    preemerging: "There is no manual, so a reader cannot tell how to read, build, or run the work"
    beginning: "The manual is present but thin, and parts are missing or hard to follow: the manual is complete and written for a reader who has never used the project, and includes the project's README with how to run it"
    progressing: "The manual covers most of what a reader needs (the manual is complete and written for a reader who has never used the project, and includes the project's README with how to run it), with one or two gaps or unclear steps"
    proficient: "The manual is complete and clear (the manual is complete and written for a reader who has never used the project, and includes the project's README with how to run it), so a reader who has never seen the work can follow it without asking"
  - weight: !!int "4"
    description: "All required files included"
    preemerging: "Most of the required items are missing: the user manual, the technical documentation, the coverage report, the CI run link, the test results, and the landing page"
    beginning: "Several required items are missing or will not open: the user manual, the technical documentation, the coverage report, the CI run link, the test results, and the landing page"
    progressing: "All but one of the required items are present and open: the user manual, the technical documentation, the coverage report, the CI run link, the test results, and the landing page"
    proficient: "Every required item is present and opens: the user manual, the technical documentation, the coverage report, the CI run link, the test results, and the landing page"
  - weight: !!int "3"
    description: "Nothing extraneous"
    preemerging: "The submission is cluttered with unrelated material (build output, node_modules, large data, credentials, a .env file, or old drafts of the manual), or contains a secret or password"
    beginning: "Several unneeded items are included (build output, node_modules, large data, credentials, a .env file, or old drafts of the manual), or old and duplicate copies sit beside the final version"
    progressing: "One or two unneeded items are included (build output, node_modules, large data, credentials, a .env file, or old drafts of the manual), with no secrets"
    proficient: "Only what the assignment asks for is included: no build output, node_modules, large data, credentials, a .env file, or old drafts of the manual, no duplicates or old copies, and no secrets"
  - weight: !!int "4"
    description: "Organization"
    preemerging: "The published site has no visible structure, so the grader must hunt for each part"
    beginning: "The published site has some structure, but the order is illogical or formatting changes from section to section"
    progressing: "The published site follows a sensible order with headings or folders, with a few inconsistencies"
    proficient: "The published site follows the order the assignment lists, with clear headings or folders and consistent formatting throughout"
  - weight: !!int "3"
    description: "Naming"
    preemerging: "Names follow neither the names the assignment specifies (page names that match the links on your landing page) nor a consistent convention, so the grader cannot tell what each item is"
    beginning: "Some names follow the names the assignment specifies (page names that match the links on your landing page) or a consistent convention you chose, but many are generic (for example final2, untitled, or doc1)"
    progressing: "Most names follow the names the assignment specifies (page names that match the links on your landing page) or a consistent convention you chose, with one or two unclear names"
    proficient: "Every name follows the names the assignment specifies (page names that match the links on your landing page) or, where it specifies none, a reasonable convention you chose and applied consistently, and each name says what the item is"

  readings:
    - rlink: "https://docs.github.com/en/pages/quickstart"
      rtitle: "GitHub Pages Quickstart"

tags:
  - project
  
---

The User Manual (formerly called the Final Report) is the last of the four graded project documents (Requirements, Objects/API Summary, Test Plan, and User Manual).  It documents the work that you've done so that a) non-technical audiences can use your software, and b) technical users can deploy, maintain, and enhance your project.

You might consider writing the manual in a way that would have benefitted you months ago when you first started the project, or in a way that would benefit you a year from now when you've forgotten all the details.  Screenshots and figures are essential here, as you are communicating your work to a broad audience.

### The User Manual Section

Written for a non-technical reader: what the software is for, how to get started, and how to perform each major task (one per functional requirement), illustrated with screenshots.  A good test: someone from your stakeholder group should be able to follow it without help from your team.

### The Technical Documentation Section

Written for the next developer: how to obtain, build, deploy (see your [CI/CD pipeline](../Activities/CICD)), and test the system; an overview of the architecture referencing your [Objects/API Summary](./Design); and any environment variables, credentials, or configuration the system needs.

### Code Coverage Report

In this manual, include the results of your test plans: execute your unit tests, and indicate how many passed.  Also include the code coverage report, and a link to (or screenshot of) a passing continuous integration run.  Indicate the results of each user acceptance test that your stakeholders (or, if they are unavailable, your project group members) executed.

### Publish It: Your Documentation as a GitHub Pages Website

Your user manual and documentation must be **published as a GitHub Pages website** from your project repository -- a live, public URL you can put on a resume, not just a PDF in a folder.  Since your reports are already Markdown files in your repository, this takes about five minutes:

1. In your project repository on GitHub, make sure your documentation pages are Markdown files (for example, `index.md` for the landing page, plus `usermanual.md`, `requirements.md`, and so on) either at the repository root or in a `/docs` folder.
2. Go to **Settings**, then **Pages** (in the left sidebar).
3. Under **Build and deployment**, set **Source** to "Deploy from a branch," choose your `main` branch (and `/` root or `/docs`, matching step 1), and click **Save**.
4. Within a minute or two, your site is live at `https://<username>.github.io/<repository>/`.  GitHub renders your Markdown with a default Jekyll theme automatically; you can pick a different theme by adding a one-line `_config.yml` (see the Quickstart in the readings).
5. Confirm every report is reachable by link from your landing page, then put the URL at the top of your submission.

(Alternatively, teams who want full control can deploy with a GitHub Actions Pages workflow -- **Settings**, **Pages**, **Source: GitHub Actions** -- which is the same mechanism your CI already uses; the deploy-from-branch route is entirely sufficient for this course.)

Your published site should include, at minimum: a landing page describing the project, the user manual, the technical documentation, and links to your other three project documents (Requirements, Objects/API Summary, and Test Plan) and to the repository itself.

## What to Turn In

Submit in Canvas the live URL of your GitHub Pages website, placed at the top of your submission.

1. The published site, with a landing page, the user manual, the technical documentation, the code coverage report with your test results, and links to your Requirements Report, Objects/API Summary, and Test Plan and to the repository.
2. Share the repository with every member of your group, and make sure the site opens for anyone without signing in.
3. Leave out build output, `node_modules`, large data files, credentials, environment files, and old drafts of the manual. Use a `.gitignore` file to keep them out.
4. One person submits the URL for the group.

Name your pages clearly and use the same convention throughout, so the links on your landing page match the files.
