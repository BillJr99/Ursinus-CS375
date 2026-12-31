---
layout: assignment
permalink: /Project/TestPlan
title: "CS375: Software Engineering - Test Plan"


info:
  coursenum: CS375
  purpose: "Plan how you will show that your software works: unit tests, output tests and acceptance scripts that together cover every requirement."
  points: 100
  goals:
    - To produce a test plan including unit tests, output tests, and user acceptance tests

  first_draft:
    description: "A short first draft, scored 1 to 3 in each category. Submit it by its due date and use the feedback in your final draft."
    rubric:
      - description: "Continuous integration workflow"
        one: "You have no workflow"
        two: "You have a workflow, but it runs no tests"
        three: "Your workflow runs the tests on each push, and you link to its run"
      - description: "White box and black box tests"
        one: "You plan few tests"
        two: "You plan tests for some components, with few boundary or erroneous inputs"
        three: "You plan tests for each component, including boundary and erroneous inputs, as a draft"
      - description: "User acceptance scripts"
        one: "You write no acceptance scripts"
        two: "You write scripts for some requirements, in technical language"
        three: "You draft a script for each requirement in non-technical language, with the expected results"
      - description: "Coverage matrix"
        one: "You have no coverage plan or matrix"
        two: "You start a matrix, but it has gaps by layer"
        three: "Your layer-by-strategy matrix shows where each test falls"
      - description: "Submitted on time"
        one: "Submitted more than 4 days after the due date, or not at all"
        two: "Submitted 1 to 4 days after the due date"
        three: "Submitted on or before the due date"
      - description: "Documentation"
        one: "You wrote no draft test plan and workflow notes, or a reader cannot follow it"
        two: "Your draft test plan and workflow notes exist but has gaps a reader would trip on"
        three: "Your draft test plan and workflow notes are complete and clear enough for a reader to follow it without help"
      - description: "Files and organization"
        one: "You omit most required items (the draft plan, the workflow file, and a link to a run), or the layout is hard to follow"
        two: "You include most items (the draft plan, the workflow file, and a link to a run), but clutter (build output or unrelated files) or an unclear layout gets in the way"
        three: "You include every item (the draft plan, the workflow file, and a link to a run) in a clear order, with no extra files (build output or unrelated files)"
  rubric:
  - weight: !!int "6"
    description: "CI workflow runs the tests on each push"
    preemerging: "Your project repository has no continuous integration workflow"
    beginning: "You have a workflow, but it does not run your project test suite"
    progressing: "Your workflow runs the test suite on each push, but not the coverage report"
    proficient: "Your workflow runs the test suite and the coverage report on every push"
  - weight: !!int "5"
    description: "CI is passing on main"
    preemerging: "Your workflow fails on main, or it never ran"
    beginning: "Your workflow runs but fails on the current main branch"
    progressing: "Your workflow passes on main, but your report does not link to a run"
    proficient: "Your workflow is green on main when you submit, and your report links to or shows a screenshot of the passing run from the Actions tab"
  - weight: !!int "8"
    description: "White box (unit) tests"
    preemerging: "Your unit tests are unclear, missing, or inappropriate"
    beginning: "You write unit tests for some methods or components"
    progressing: "You write unit tests for nearly all methods or components, covering most decision branches"
    proficient: "You write a unit test that exercises each component, method, decision branch, and line of code"
  - weight: !!int "5"
    description: "Boundary and erroneous inputs"
    preemerging: "You test no boundary or erroneous inputs"
    beginning: "You test a few boundary inputs"
    progressing: "Most methods have a test with a boundary or erroneous input"
    proficient: "Each method has tests with appropriate inputs, including boundary and erroneous inputs"
  - weight: !!int "5"
    description: "Black box (output) tests"
    preemerging: "You write no output tests"
    beginning: "You describe output tests, but they cannot run"
    progressing: "You write output tests for some portions that are hard to unit test"
    proficient: "You write output tests, preferably shell scripts, that run a portion of the program and verify its output, for each portion that is hard to unit test"
  - weight: !!int "5"
    description: "Layer-by-strategy test matrix"
    preemerging: "You do not organize your tests by architectural layer"
    beginning: "You list tests by layer without the three strategies"
    progressing: "Your matrix covers the layers, with gaps"
    proficient: "Your layer-by-strategy matrix (model, controller or service, and view, by white box, black box, and acceptance) shows where each test falls, and you note how you measure coverage in each column"
  - weight: !!int "8"
    description: "User acceptance test scripts"
    preemerging: "Your acceptance scripts are missing, unclear, or leave out their dependencies"
    beginning: "You write scripts for many requirements, but in technical language"
    progressing: "You write scripts for nearly all requirements in a mostly non-technical voice"
    proficient: "You write a script for every functional requirement, in a non-technical voice that an end user could follow"
  - weight: !!int "4"
    description: "Expected results in each acceptance script"
    preemerging: "You state no expected results"
    beginning: "You give expected results for some scripts"
    progressing: "Most scripts say what the user should observe"
    proficient: "Every script says what result the user should observe if the feature works"
  - weight: !!int "4"
    description: "Acceptance script dependencies"
    preemerging: "You do not cross-reference dependencies between scripts"
    beginning: "A few scripts name a precondition"
    progressing: "Most dependent scripts refer to their preconditions"
    proficient: "Every script that depends on another refers to it by acceptance test number (for example, complete test 1 to log in)"
  - weight: !!int "4"
    description: "Requirements coverage"
    preemerging: "Many requirements have no test"
    beginning: "Several requirements have no acceptance test or unit test"
    progressing: "Nearly all requirements have an acceptance test and a unit or output test"
    proficient: "Every requirement has at least one acceptance test and at least one unit or output test, and you trace them by number"
  - weight: !!int "5"
    description: "Planned code coverage"
    preemerging: "Neither your acceptance plan nor your software test plan addresses coverage"
    beginning: "One of your two plans, acceptance or software, does not address coverage"
    progressing: "You expect your tests to exercise nearly 100% of the code and nearly all requirements"
    proficient: "You expect your tests to exercise 100% of the code and all requirements, and you name the coverage tool and report"
  - weight: !!int "3"
    description: "Posted on the project website"
    preemerging: "You did not post the test plan on your website"
    beginning: "You link to the test plan, but the link does not open"
    progressing: "You post the test plan on your website, with a broken link or two"
    proficient: "You post the test plan on your project website, and every link opens"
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
    preemerging: "Nothing is in the place the schedule names, with the link to your project website, or the grader cannot open what was submitted"
    beginning: "You submitted something, but it is in the wrong place or format, or several of these checks fail: the plan is posted to the website, the repository is shared with every member, the workflow link opens, and the link to the passing run works"
    progressing: "You submitted in the place the schedule names, with the link to your project website, with at most one small slip in these checks: the plan is posted to the website, the repository is shared with every member, the workflow link opens, and the link to the passing run works"
    proficient: "You submitted once, in the place the schedule names, with the link to your project website, and every check passes: the plan is posted to the website, the repository is shared with every member, the workflow link opens, and the link to the passing run works"
  - weight: !!int "5"
    description: "Documentation"
    preemerging: "You wrote no test plan, so a reader cannot follow your work"
    beginning: "Your test plan exists, but several parts of this standard are missing or unclear: each test says what it checks, how to run it, and how to run the suite and coverage report, and acceptance scripts are numbered"
    progressing: "Your test plan meets most of this standard, with one or two gaps or unclear steps: each test says what it checks, how to run it, and how to run the suite and coverage report, and acceptance scripts are numbered"
    proficient: "Your test plan meets all of this standard, so a reader who has never seen the work can follow it without asking you: each test says what it checks, how to run it, and how to run the suite and coverage report, and acceptance scripts are numbered"
  - weight: !!int "4"
    description: "All required files included"
    preemerging: "You are missing most of the required items: the test plan document, the workflow file, the unit and output tests, the acceptance scripts, the matrix, and the CI run link"
    beginning: "You are missing several required items, or they will not open: the test plan document, the workflow file, the unit and output tests, the acceptance scripts, the matrix, and the CI run link"
    progressing: "You included all but one required item, and each one opens: the test plan document, the workflow file, the unit and output tests, the acceptance scripts, the matrix, and the CI run link"
    proficient: "You included every required item, and each one opens: the test plan document, the workflow file, the unit and output tests, the acceptance scripts, the matrix, and the CI run link"
  - weight: !!int "3"
    description: "Nothing extraneous"
    preemerging: "Your submission is cluttered with unrelated material (coverage output, build files, the virtual environment, node_modules, or old copies of the plan), or it contains a secret or password"
    beginning: "Your submission includes several unneeded items (coverage output, build files, the virtual environment, node_modules, or old copies of the plan), or old and duplicate copies sit beside the final version"
    progressing: "Your submission includes one or two unneeded items (coverage output, build files, the virtual environment, node_modules, or old copies of the plan), and no secrets"
    proficient: "Your submission includes only what the assignment asks for. It has none of these: coverage output, build files, the virtual environment, node_modules, or old copies of the plan. It has no duplicates or old copies and no secrets."
  - weight: !!int "4"
    description: "Organization"
    preemerging: "Your test plan and test folders have no visible structure, so the grader must hunt for each part"
    beginning: "Your test plan and test folders have some structure, but the order is illogical or the formatting changes from section to section"
    progressing: "Your test plan and test folders follow a sensible order with headings or folders, with a few inconsistencies"
    proficient: "Your test plan and test folders follow the order the assignment lists, with clear headings or folders and consistent formatting throughout"
  - weight: !!int "3"
    description: "Naming"
    preemerging: "Your names follow neither the names the assignment specifies (test files named by your framework's convention, such as test_*.py or *.test.js, test names that say what they check, and numbered acceptance tests) nor a consistent convention, so the grader cannot tell what each item is"
    beginning: "Some of your names follow the names the assignment specifies (test files named by your framework's convention, such as test_*.py or *.test.js, test names that say what they check, and numbered acceptance tests) or a consistent convention you chose, but many are generic (for example final2, untitled, or doc1)"
    progressing: "Most of your names follow the names the assignment specifies (test files named by your framework's convention, such as test_*.py or *.test.js, test names that say what they check, and numbered acceptance tests) or a consistent convention you chose, with one or two unclear names"
    proficient: "Every name follows the names the assignment specifies (test files named by your framework's convention, such as test_*.py or *.test.js, test names that say what they check, and numbered acceptance tests) or, where the assignment specifies none, a reasonable convention you chose and applied consistently, and each name says what the item is"
  readings:
    - rlink: "../files/exampledocs/NLiVE_TestPlan.pdf"
      rtitle: "Example test plan document"
    - rlink: "https://docs.github.com/en/actions/writing-workflows/about-workflows"
      rtitle: "GitHub Workflows"

tags:
  - project
  
---
## Cybersecurity project rubric

If you are doing a cybersecurity project, use these criteria in place of the standard final rubric below. See [project choice, repository access and scoring](./Requirements#cybersecurity-projects) for the three program outcomes and how to earn partial credit. All other projects use the standard rubric. A private documentation index shared with the instructor counts as your project website.

| Criterion | Points | What to show |
| --- | ---: | --- |
| Safeguards and evidence | 40 | Map each safeguard to a normal case and a failure case. Specify synthetic inputs, expected evidence and a pass condition. |
| Policies and response | 30 | Walk through a simulated incident. State who makes each decision, what record they need and how to check recovery. |
| People and rights | 30 | Test a user-facing safeguard for clarity and accessibility. Explain how the test avoids exposing personal information. |

## What to Do

For the test plan, you will create a document that lists and describes all the tests that you will perform to validate your software project.  These will become unit tests, integration or output tests, and user acceptance test scripts (that a non-technical user could follow to validate the functionality of your project).

You will develop each of these tests so that they can be performed on your software project, and the results documented in your final software report when the project is finished.

It is important that you achieve appropriate coverage for your tests.  This means that your unit tests should achieve 100% code coverage for your project, and that your tests (unit tests and acceptance tests) should cover all of your requirements.

### White Box (Unit) Testing
For each software component/method, decision branch, and line of code, ensure that a unit test exercises the program.  A good way to start is to create a set of unit tests for each method that cover each code branch and potentially erroneous or boundary input.

### Black Box (Output) Testing
Methods that are difficult to test using unit tests can be tested with output tests.  Here, you can indicate that you will run a particular portion of the program and verify its output.  It is best if these are written in a shell script.

### Testing at Each Architectural Layer

Organize your black box and white box tests by architectural layer, as practiced in the [testing activity](../Activities/TestingCodeCoverage): for each layer of your system (model, controller/service, and view), your plan should identify white box (unit) tests, black box (input/output) tests, and the acceptance tests that exercise that layer.  A 3x3 layer-by-strategy matrix summarizing where each of your tests falls is an effective way to present this and to spot gaps (for example, a controller with no black box tests, or a view that is never exercised by an acceptance script).  Note how coverage is measured differently in each column: code coverage for white box tests, input classes and boundaries for black box tests, and requirements coverage for acceptance tests.

### User Acceptance Testing
For each functional requirement, write a script that is appropriate for giving to an end user (a non-technical user) that would allow them to exercise the functional requirement.  Indicate what result they should observe if the feature executed correctly.  If the requirement depends on other requirements, you can first write the acceptance test script for those requirements, and simply refer to them by acceptance test number (for example: "Precondition: complete user acceptance test #1 to log in").

### Automation: Continuous Integration Must Pass
Create GitHub workflows to execute your suite of tests and coverage reports on each checkin, as practiced in the [CI/CD activity](../Activities/CICD).  Examples for various language platforms can be found [here](https://docs.github.com/en/actions/use-cases-and-examples/building-and-testing).

A **passing CI workflow is a requirement of this deliverable**: your repository must contain a GitHub Actions workflow that runs your test suite on every push, and that workflow must be passing (green) on your main branch at the time you submit.  Include in your report a link to (or screenshot of) a passing workflow run from the **Actions** tab of your repository.  From this point forward in the project, treat a red X on main as a stop-the-line event: fixing the build takes priority over new feature work, just as it does on a professional team.

### Website

Include your report on the project website.

## What to Turn In

Submit in Canvas the link to your Test Plan on your project website. The same list applies to the first draft, with the parts it covers.

1. One test plan page with the white box and black box tests organized by architectural layer, the numbered user acceptance test scripts, and the coverage matrix.
2. Your test files, named by your framework's convention (for example, `test_*.py` or `*.test.js`), with test names that say what they check.
3. Your GitHub Actions workflow file (under `.github/workflows/`) and a link to, or screenshot of, a passing run from the Actions tab of your repository.
4. Share the repository with every member of your group, and make sure the links open for the grader.
5. Leave out coverage output, build files, the virtual environment, `node_modules`, and old copies of the plan. Use a `.gitignore` file to keep them out. One person submits the link for the group.

## Self-Check

- Is every requirement covered by at least one acceptance script?
- Is your CI workflow passing on main?
- Are white box and black box tests organized by layer?
