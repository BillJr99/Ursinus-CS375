---
layout: assignment
permalink: /Assignments/Security
title: "CS375: Software Engineering - Securing Your Software"


info:
  coursenum: CS375
  points: 100
  goals:
    - To identify and remediate a vulnerable dependency in your project using automated tooling
    - To find and fix an injection-class vulnerability using a parameterized query
    - To add an access-control check so that a user can only act on their own resources
    - To remove a hardcoded secret from source control and load it from the environment instead
    - To document each fix as a clear before/after so that a reviewer can verify the improvement

  first_draft:
    description: "A short first draft, scored 1 to 3 in each category. Submit it by its due date and use the feedback in your final draft."
    rubric:
      - description: "Plan for the four fixes"
        one: "You give no plan for the four fixes"
        two: "You plan some of the fixes, but you do not say how you will check that each one works"
        three: "You name the dependency, injection, access-control, and secret you will fix, and how you will check each"
      - description: "Working start"
        one: "You have not started any fix"
        two: "You have started one or two fixes, and the build or tests do not yet pass"
        three: "At least one of your fixes works, you captured its before and after, and the build and tests pass"
      - description: "Documentation and questions"
        one: "You wrote no notes and asked no questions"
        two: "You wrote notes, but you name no OWASP category and ask no question for feedback"
        three: "Your notes name the OWASP category for each fix, and you ask specific questions about what is hard"
      - description: "Submitted on time"
        one: "Submitted more than 4 days after the due date, or not at all"
        two: "Submitted 1 to 4 days after the due date"
        three: "Submitted on or before the due date"
      - description: "Files and organization"
        one: "You are missing most required items (the draft report and any links), or the layout is hard to follow"
        two: "You included most items (the draft report and any links), but some clutter (unrelated files or junk) or an unclear layout remains"
        three: "You included every item (the draft report and any links) in a clear order, with nothing extraneous (unrelated files or junk)"
      - description: "Naming"
        one: "Your names are generic (for example final2, untitled, or doc1) and follow neither the names the assignment specifies (a commit for each fix, named for the fix) nor a consistent convention"
        two: "Some of your names follow the names the assignment specifies (a commit for each fix, named for the fix) or a consistent convention you chose, and others are generic"
        three: "Every name follows the names the assignment specifies (a commit for each fix, named for the fix) or, where the assignment specifies none, a reasonable convention you chose and applied consistently"
  rubric:
  - weight: !!int "12"
    description: "Dependency remediation (OWASP A06)"
    preemerging: "You did not identify or update a vulnerable dependency"
    beginning: "You updated a dependency, but you give no scan result or advisory, or the project no longer builds"
    progressing: "You updated a flagged dependency and the project builds, but you do not cite the CVE or its severity"
    proficient: "Dependabot or an audit tool flags a dependency, you update or replace it, the build and tests still pass, and you cite the advisory (CVE) and its severity"
  - weight: !!int "12"
    description: "Injection fix (OWASP A03)"
    preemerging: "You did not identify an injection vulnerability"
    beginning: "You identify an injection point but do not fix it, or you fix it only by rejecting characters"
    progressing: "You convert a query to a parameterized one, but you do not explain the root cause"
    proficient: "You convert untrusted input concatenated into a query or command to a parameterized query, explain the root cause in one or two sentences, and say why input validation alone is fragile"
  - weight: !!int "12"
    description: "Access-control fix (OWASP A01)"
    preemerging: "You did not identify an access-control weakness"
    beginning: "You identify a weakness but add no check, or you put the check in the wrong layer"
    progressing: "You add an ownership check, but you write no test, or you do not distinguish authentication from authorization"
    proficient: "You add an ownership or authorization check in the appropriate layer, a test shows that a different user is denied, and your writeup distinguishes authentication from authorization"
  - weight: !!int "12"
    description: "Secrets management (OWASP A02/A05)"
    preemerging: "You did not identify a hardcoded secret"
    beginning: "You identify a secret, but it still appears in your source, or you only move it to another committed file"
    progressing: "You move the secret to an environment variable or CI secret, but the old value remains in your code or history, or your .gitignore is missing"
    proficient: "You move a hardcoded secret to an environment variable (.env excluded by .gitignore) or a CI secrets store, explain the risk (CWE-798), and say what you would do if a secret leaked"
  - weight: !!int "5"
    description: "Before and after evidence"
    preemerging: "You show no before and after for any fix"
    beginning: "You show a before and after for fewer than 3 of the 4 fixes"
    progressing: "You show a before and after for all four fixes, but some screenshots are too small to read"
    proficient: "Each of your four fixes has a before and after snippet, diff, or screenshot that clearly shows the vulnerable state and the fixed state"
  - weight: !!int "5"
    description: "OWASP, CWE, and STRIDE mapping"
    preemerging: "You name no category for your fixes"
    beginning: "You name an OWASP category for some fixes only"
    progressing: "Every fix names its OWASP category, and some name a CWE identifier"
    proficient: "Every fix names its OWASP category and, where one exists, its CWE, and you connect each fix to a threat from your STRIDE threat model"
  - weight: !!int "4"
    description: "Build and tests still pass"
    preemerging: "Your project does not build"
    beginning: "Your project builds, but tests fail"
    progressing: "Your project builds and the existing tests pass, but you add no new test"
    proficient: "Your project builds and its test suite passes, including the new access-control test from task 3"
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
    preemerging: "Nothing is in your project repository, linked from your project website, or the grader cannot open what was submitted"
    beginning: "You submitted something, but it is in the wrong place or format, or several of these checks fail: the report link opens for the grader, the repository is shared, and the right project is linked"
    progressing: "You submitted in your project repository, linked from your project website, with at most one small slip in these checks: the report link opens for the grader, the repository is shared, and the right project is linked"
    proficient: "You submitted once, in your project repository, linked from your project website, and every check passes: the report link opens for the grader, the repository is shared, and the right project is linked"
  - weight: !!int "5"
    description: "Documentation"
    preemerging: "You wrote no report, so a reader cannot follow your work"
    beginning: "Your report exists, but several parts of this standard are missing or unclear: each fix has a short writeup, and the README says how to run the build, the tests, and set the environment variable"
    progressing: "Your report meets most of this standard, with one or two gaps or unclear steps: each fix has a short writeup, and the README says how to run the build, the tests, and set the environment variable"
    proficient: "Your report meets all of this standard, so a reader who has never seen the work can follow it without asking you: each fix has a short writeup, and the README says how to run the build, the tests, and set the environment variable"
  - weight: !!int "4"
    description: "All required files included"
    preemerging: "You are missing most of the required items: the report with four before/after entries, the code changes, the new test, and the .gitignore entry"
    beginning: "You are missing several required items, or they will not open: the report with four before/after entries, the code changes, the new test, and the .gitignore entry"
    progressing: "You included all but one required item, and each one opens: the report with four before/after entries, the code changes, the new test, and the .gitignore entry"
    proficient: "You included every required item, and each one opens: the report with four before/after entries, the code changes, the new test, and the .gitignore entry"
  - weight: !!int "3"
    description: "Nothing extraneous"
    preemerging: "Your submission is cluttered with unrelated material (build output, node_modules, an .env file with real values, or a secret in the repository), or it contains a secret or password"
    beginning: "Your submission includes several unneeded items (build output, node_modules, an .env file with real values, or a secret in the repository), or old and duplicate copies sit beside the final version"
    progressing: "Your submission includes one or two unneeded items (build output, node_modules, an .env file with real values, or a secret in the repository), and no secrets"
    proficient: "Your submission includes only what the assignment asks for. It has none of these: build output, node_modules, an .env file with real values, or a secret in the repository. It has no duplicates or old copies and no secrets."
  - weight: !!int "4"
    description: "Organization"
    preemerging: "Your report has no visible structure, so the grader must hunt for each part"
    beginning: "Your report has some structure, but the order is illogical or the formatting changes from section to section"
    progressing: "Your report follows a sensible order with headings or folders, with a few inconsistencies"
    proficient: "Your report follows the order the assignment lists, with clear headings or folders and consistent formatting throughout"
  - weight: !!int "3"
    description: "Naming"
    preemerging: "Your names follow neither the names the assignment specifies (a commit for each fix, named for the fix) nor a consistent convention, so the grader cannot tell what each item is"
    beginning: "Some of your names follow the names the assignment specifies (a commit for each fix, named for the fix) or a consistent convention you chose, but many are generic (for example final2, untitled, or doc1)"
    progressing: "Most of your names follow the names the assignment specifies (a commit for each fix, named for the fix) or a consistent convention you chose, with one or two unclear names"
    proficient: "Every name follows the names the assignment specifies (a commit for each fix, named for the fix) or, where the assignment specifies none, a reasonable convention you chose and applied consistently, and each name says what the item is"
  readings:
    - rlink: "https://owasp.org/www-project-top-ten/"
      rtitle: "OWASP Top 10"
    - rlink: "https://cheatsheetseries.owasp.org/"
      rtitle: "OWASP Cheat Sheet Series"
    - rlink: "https://docs.github.com/en/code-security/dependabot/dependabot-alerts/about-dependabot-alerts"
      rtitle: "About Dependabot alerts by GitHub"
    - rlink: "https://cwe.mitre.org/"
      rtitle: "Common Weakness Enumeration (CWE) by MITRE"

tags:
  - security

---

In this assignment, you will make four concrete security improvements to your team project. Each one corresponds to a category from the [OWASP Top 10](https://owasp.org/www-project-top-ten/) and to a defense you practiced in the [Secure Software Engineering activity](../Activities/SoftwareSecurity). The point is not to make your project "perfectly secure" -- no software is -- but to practice reaching for the right defense deliberately, and to document your work so a reviewer can verify it.

If your project genuinely does not contain one of these vulnerability classes (for example, it has no database), you may instead **introduce** a small, clearly-labeled example in a branch and fix it there, or apply the fix to one of the course's example projects (the [databases example](../Activities/Cloud5) or the [JWT/MVC example](../Activities/MVC)). State clearly in your writeup which approach you took.

### What to Do

For each of the four tasks below, capture a **before/after**: a short code snippet, a diff, or a screenshot showing the vulnerable state and the fixed state.

1. **Remediate a vulnerable dependency (OWASP A06).** Enable [GitHub Dependabot](https://docs.github.com/en/code-security/dependabot/dependabot-alerts/about-dependabot-alerts) on your repository, or run `npm audit` (or your language's equivalent, such as `pip-audit` or `mvn dependency-check`). Pick one flagged dependency, update or replace it, and confirm your project still builds and its tests still pass. In your writeup, cite the advisory (CVE) and its severity. Recall the real supply-chain incident described in the activity: this course's own website had to replace a compromised `polyfill.io` dependency.

2. **Fix an injection vulnerability (OWASP A03).** Find a place where untrusted input is concatenated into a query or command, and convert it to a **parameterized query** (prepared statement), as practiced in the [databases activity](../Activities/Cloud5). Explain the root cause in one or two sentences, and note why simply rejecting suspicious characters (input validation alone) is a fragile defense compared to parameterization.

3. **Add an access-control check (OWASP A01).** Find a route or action where a logged-in user could act on a resource they do not own (the classic example from the [MVC activity](../Activities/MVC): deleting or reading *someone else's* note). Add an **ownership/authorization** check in the appropriate layer. In your writeup, distinguish *authentication* (who you are) from *authorization* (what you may do). Add a test showing that a different user is denied.

4. **Remove a hardcoded secret (OWASP A02/A05).** Find a secret in your source -- an API key, a database password, or a `JWT_SECRET` like the one in the MVC example -- and move it to an environment variable (a `.env` file, excluded via `.gitignore`) or to your CI's secrets store (GitHub Actions `secrets.*`, as used in the [CI/CD activity](../Activities/CICD)). Explain the risk of committing a secret to a repository ([CWE-798](https://cwe.mitre.org/data/definitions/798.html)) and what you would do if a secret were leaked.

## What to Turn In

Submit a short report (in your project repository, linked from your project website) with the four before/after entries. For each, name the OWASP category and, where you can, the CWE identifier, and connect the fix to a threat from the STRIDE threat model you built in the activity. Ensure your project still builds and its test suite (including any new test from task 3) passes.

Your submission has these parts:

1. The short report with the four before and after entries, in your project repository and linked from your project website.
2. The new test from task 3, and a build that passes.
3. Leave out build output, `node_modules`, environment files with real values, and secrets. Use a `.gitignore` file to keep them out.

Name your report and files clearly and use the same convention throughout.

### Going Further

Students specializing in cybersecurity can extend this work into a full, professional security engagement in the [Security Capstone](./SecurityCapstone): a complete STRIDE threat model, automated static analysis and dependency scanning wired into CI, a methodology-driven penetration test, and a security report validated against the OWASP Application Security Verification Standard.
