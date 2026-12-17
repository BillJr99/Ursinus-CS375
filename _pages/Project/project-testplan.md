---
layout: assignment
permalink: /Project/TestPlan
title: "CS375: Software Engineering - Test Plan"


info:
  coursenum: CS375
  points: 100
  goals:
    - To produce a test plan including unit tests, output tests, and user acceptance tests

  first_draft:
    description: "A short first draft, scored 1 to 3 in each category. Submit it by its due date and use the feedback in your final draft."
    rubric:
      - description: "Continuous integration workflow"
        one: "No workflow exists"
        two: "A workflow exists but does not run any tests"
        three: "A workflow runs the tests on each push, and its run is linked"
      - description: "White box and black box tests"
        one: "Few tests are planned"
        two: "Tests are planned for some components, with few boundary or erroneous inputs"
        three: "Tests are planned for each component, with boundary and erroneous inputs, as a draft"
      - description: "User acceptance scripts"
        one: "No acceptance scripts"
        two: "Scripts exist for some requirements, in technical language"
        three: "Scripts are drafted for each requirement in non-technical language with expected results"
      - description: "Coverage matrix"
        one: "No coverage plan or matrix"
        two: "A matrix is started, with gaps by layer"
        three: "A layer-by-strategy matrix shows where each test falls"
      - description: "Submitted on time"
        one: "Submitted more than 4 days after the due date, or not at all"
        two: "Submitted 1 to 4 days after the due date"
        three: "Submitted on or before the due date"
      - description: "Documentation"
        one: "There is no draft test plan and workflow notes, or it cannot be followed"
        two: "The draft test plan and workflow notes is present but has gaps a reader would trip on"
        three: "The draft test plan and workflow notes is complete and clear enough for a reader to follow it without help"
      - description: "Files and organization"
        one: "Most required items are missing (the draft plan, the workflow file, and a link to a run), or the layout is hard to follow"
        two: "Most items are present (the draft plan, the workflow file, and a link to a run), with some clutter (build output or unrelated files) or an unclear layout"
        three: "Every item is present (the draft plan, the workflow file, and a link to a run), in a clear order, with nothing extraneous (build output or unrelated files)"
  rubric:
  - weight: !!int "6"
    description: "CI workflow runs the tests on each push"
    preemerging: "No continuous integration workflow is present in the project repository"
    beginning: "A workflow exists but does not run the project test suite"
    progressing: "A workflow runs the test suite on each push, but not the coverage report"
    proficient: "A workflow runs the test suite and coverage report on every push"
  - weight: !!int "5"
    description: "CI is passing on main"
    preemerging: "The workflow fails on main, or never ran"
    beginning: "The workflow runs but fails on the current main branch"
    progressing: "The workflow passes on main, but the report does not link a run"
    proficient: "The workflow is green on main at the time of submission, and the report links to or shows a screenshot of the passing run from the Actions tab"
  - weight: !!int "8"
    description: "White box (unit) tests"
    preemerging: "Unit tests are generally unclear, missing, or inappropriate"
    beginning: "Unit tests are given for some methods or components"
    progressing: "Unit tests are given for nearly all methods or components, covering most decision branches"
    proficient: "A unit test exercises each component, method, decision branch, and line of code"
  - weight: !!int "5"
    description: "Boundary and erroneous inputs"
    preemerging: "No boundary or erroneous inputs are tested"
    beginning: "A few boundary inputs are tested"
    progressing: "Most methods test a boundary or erroneous input"
    proficient: "Each method has tests with appropriate inputs, including boundary and erroneous inputs"
  - weight: !!int "5"
    description: "Black box (output) tests"
    preemerging: "No output tests are given"
    beginning: "Output tests are described but not runnable"
    progressing: "Output tests are given for some hard-to-unit-test portions"
    proficient: "Output tests, preferably shell scripts, run a portion of the program and verify its output for each portion that is hard to unit test"
  - weight: !!int "5"
    description: "Layer-by-strategy test matrix"
    preemerging: "Tests are not organized by architectural layer"
    beginning: "Tests are listed by layer without the three strategies"
    progressing: "A matrix covers the layers, with gaps"
    proficient: "A layer-by-strategy matrix (model, controller or service, view by white box, black box, acceptance) shows where each test falls, and notes how coverage is measured in each column"
  - weight: !!int "8"
    description: "User acceptance test scripts"
    preemerging: "Acceptance scripts are missing, unclear, or missing dependencies"
    beginning: "Scripts are written for many requirements, but in technical language"
    progressing: "Scripts are written in a mostly non-technical voice for nearly all requirements"
    proficient: "A script is written for every functional requirement in a non-technical voice that an end user could follow"
  - weight: !!int "4"
    description: "Expected results in each acceptance script"
    preemerging: "No expected results are stated"
    beginning: "Expected results are given for some scripts"
    progressing: "Most scripts say what the user should observe"
    proficient: "Every script says what result the user should observe if the feature works"
  - weight: !!int "4"
    description: "Acceptance script dependencies"
    preemerging: "Dependencies between scripts are not cross-referenced"
    beginning: "A few scripts name a precondition"
    progressing: "Most dependent scripts refer to their preconditions"
    proficient: "Every script that depends on another refers to it by acceptance test number (for example, complete test 1 to log in)"
  - weight: !!int "4"
    description: "Requirements coverage"
    preemerging: "Many requirements have no test"
    beginning: "Several requirements have no acceptance or unit test"
    progressing: "Nearly all requirements have an acceptance test and a unit or output test"
    proficient: "Every requirement has at least one acceptance test and at least one unit or output test, traced by number"
  - weight: !!int "5"
    description: "Planned code coverage"
    preemerging: "Both the acceptance and software test plans lack coverage"
    beginning: "Either the acceptance or the software test plan lacks coverage"
    progressing: "The tests are expected to exercise nearly 100% of the code and nearly all requirements"
    proficient: "The tests are expected to exercise 100% of the code, with the coverage tool and report named, and all requirements"
  - weight: !!int "3"
    description: "Posted on the project website"
    preemerging: "The test plan is not on the website"
    beginning: "The test plan is linked but does not open"
    progressing: "The test plan is on the website with a broken link or two"
    proficient: "The test plan is posted on the project website and every link opens"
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
    preemerging: "Nothing is in the place the schedule names, with the link to your project website, or the grader cannot open what was submitted"
    beginning: "Something was submitted, but it is in the wrong place or format, or several of these checks fail: the plan is posted to the website, the repository is shared with every member, the workflow link opens, and the link to the passing run works"
    progressing: "Submitted in the place the schedule names, with the link to your project website with at most one small slip in these checks: the plan is posted to the website, the repository is shared with every member, the workflow link opens, and the link to the passing run works"
    proficient: "Submitted once, in the place the schedule names, with the link to your project website, and every check passes: the plan is posted to the website, the repository is shared with every member, the workflow link opens, and the link to the passing run works"
  - weight: !!int "5"
    description: "Documentation"
    preemerging: "There is no test plan, so a reader cannot tell how to read, build, or run the work"
    beginning: "The test plan is present but thin, and parts are missing or hard to follow: each test says what it checks, how to run it, and how to run the suite and coverage report, and acceptance scripts are numbered"
    progressing: "The test plan covers most of what a reader needs (each test says what it checks, how to run it, and how to run the suite and coverage report, and acceptance scripts are numbered), with one or two gaps or unclear steps"
    proficient: "The test plan is complete and clear (each test says what it checks, how to run it, and how to run the suite and coverage report, and acceptance scripts are numbered), so a reader who has never seen the work can follow it without asking"
  - weight: !!int "4"
    description: "All required files included"
    preemerging: "Most of the required items are missing: the test plan document, the workflow file, the unit and output tests, the acceptance scripts, the matrix, and the CI run link"
    beginning: "Several required items are missing or will not open: the test plan document, the workflow file, the unit and output tests, the acceptance scripts, the matrix, and the CI run link"
    progressing: "All but one of the required items are present and open: the test plan document, the workflow file, the unit and output tests, the acceptance scripts, the matrix, and the CI run link"
    proficient: "Every required item is present and opens: the test plan document, the workflow file, the unit and output tests, the acceptance scripts, the matrix, and the CI run link"
  - weight: !!int "3"
    description: "Nothing extraneous"
    preemerging: "The submission is cluttered with unrelated material (coverage output, build files, the virtual environment, node_modules, or old copies of the plan), or contains a secret or password"
    beginning: "Several unneeded items are included (coverage output, build files, the virtual environment, node_modules, or old copies of the plan), or old and duplicate copies sit beside the final version"
    progressing: "One or two unneeded items are included (coverage output, build files, the virtual environment, node_modules, or old copies of the plan), with no secrets"
    proficient: "Only what the assignment asks for is included: no coverage output, build files, the virtual environment, node_modules, or old copies of the plan, no duplicates or old copies, and no secrets"
  - weight: !!int "4"
    description: "Organization"
    preemerging: "The test plan and test folders has no visible structure, so the grader must hunt for each part"
    beginning: "The test plan and test folders has some structure, but the order is illogical or formatting changes from section to section"
    progressing: "The test plan and test folders follows a sensible order with headings or folders, with a few inconsistencies"
    proficient: "The test plan and test folders follows the order the assignment lists, with clear headings or folders and consistent formatting throughout"
  - weight: !!int "3"
    description: "Naming"
    preemerging: "Names follow neither the names the assignment specifies (your framework's test file convention (for example, test_*.py or *.test.js), test names that say what they check, and numbered acceptance tests) nor a consistent convention, so the grader cannot tell what each item is"
    beginning: "Some names follow the names the assignment specifies (your framework's test file convention (for example, test_*.py or *.test.js), test names that say what they check, and numbered acceptance tests) or a consistent convention you chose, but many are generic (for example final2, untitled, or doc1)"
    progressing: "Most names follow the names the assignment specifies (your framework's test file convention (for example, test_*.py or *.test.js), test names that say what they check, and numbered acceptance tests) or a consistent convention you chose, with one or two unclear names"
    proficient: "Every name follows the names the assignment specifies (your framework's test file convention (for example, test_*.py or *.test.js), test names that say what they check, and numbered acceptance tests) or, where it specifies none, a reasonable convention you chose and applied consistently, and each name says what the item is"
  readings:
    - rlink: "../files/exampledocs/NLiVE_TestPlan.pdf"
      rtitle: "Example test plan document"
    - rlink: "https://docs.github.com/en/actions/writing-workflows/about-workflows"
      rtitle: "GitHub Workflows"

tags:
  - project
  
---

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
