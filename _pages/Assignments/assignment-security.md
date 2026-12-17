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
        one: "No plan for the four fixes"
        two: "A plan for some fixes, without how you will check each works"
        three: "A plan names the dependency, injection, access-control, and secret you will fix and how you will check each"
      - description: "Working start"
        one: "No fix is started"
        two: "One or two fixes are started, and the build or tests do not yet pass"
        three: "At least one fix is working with its before and after captured, and the build and tests pass"
      - description: "Documentation and questions"
        one: "No notes or questions"
        two: "Notes exist but no OWASP category or question for feedback"
        three: "Notes name the OWASP category for each fix and ask specific questions about what is hard"
      - description: "Submitted on time"
        one: "Submitted more than 4 days after the due date, or not at all"
        two: "Submitted 1 to 4 days after the due date"
        three: "Submitted on or before the due date"
      - description: "Files and organization"
        one: "Most required items are missing (the draft report and any links), or the layout is hard to follow"
        two: "Most items are present (the draft report and any links), with some clutter (unrelated files or junk) or an unclear layout"
        three: "Every item is present (the draft report and any links), in a clear order, with nothing extraneous (unrelated files or junk)"
      - description: "Naming"
        one: "Names are generic (for example final2, untitled, or doc1), and follow neither the names the assignment specifies (a commit for each fix, named for the fix) nor a consistent convention"
        two: "Some names follow the names the assignment specifies (a commit for each fix, named for the fix) or a consistent convention you chose, and others are generic"
        three: "Every name follows the names the assignment specifies (a commit for each fix, named for the fix) or, where it specifies none, a reasonable convention you chose and applied consistently"
  rubric:
  - weight: !!int "12"
    description: "Dependency remediation (OWASP A06)"
    preemerging: "No vulnerable dependency is identified or updated"
    beginning: "A dependency is updated, but without a scan result or advisory, or the project no longer builds"
    progressing: "A flagged dependency is updated and the project builds, but the CVE or severity is not cited"
    proficient: "Dependabot or an audit tool flags a dependency, the dependency is updated or replaced, the build and tests still pass, and the advisory (CVE) and severity are cited"
  - weight: !!int "12"
    description: "Injection fix (OWASP A03)"
    preemerging: "No injection vulnerability is identified"
    beginning: "An injection point is identified but not fixed, or is fixed only by rejecting characters"
    progressing: "A query is converted to a parameterized one, but the root cause is not explained"
    proficient: "Untrusted input concatenated into a query or command is converted to a parameterized query, the root cause is explained in one or two sentences, and you say why input validation alone is fragile"
  - weight: !!int "12"
    description: "Access-control fix (OWASP A01)"
    preemerging: "No access-control weakness is identified"
    beginning: "A weakness is identified but no check is added, or the check is in the wrong layer"
    progressing: "An ownership check is added, but there is no test, or authentication and authorization are not distinguished"
    proficient: "An ownership or authorization check is added in the appropriate layer, a test shows that a different user is denied, and the writeup distinguishes authentication from authorization"
  - weight: !!int "12"
    description: "Secrets management (OWASP A02/A05)"
    preemerging: "No hardcoded secret is identified"
    beginning: "A secret is identified but still appears in source, or is only moved to another committed file"
    progressing: "The secret is moved to an environment variable or CI secret, but the old value remains in the code or history, or the .gitignore is missing"
    proficient: "A hardcoded secret is moved to an environment variable (.env excluded by .gitignore) or a CI secrets store, the risk (CWE-798) is explained, and you say what you would do if a secret leaked"
  - weight: !!int "5"
    description: "Before and after evidence"
    preemerging: "No before/after is shown"
    beginning: "Before/after is shown for fewer than 3 of the 4 fixes"
    progressing: "Before/after is shown for all four fixes, but some are screenshots too small to read"
    proficient: "Each of the four fixes has a before/after snippet, diff, or screenshot that clearly shows the vulnerable and the fixed state"
  - weight: !!int "5"
    description: "OWASP, CWE, and STRIDE mapping"
    preemerging: "No category is named for the fixes"
    beginning: "OWASP categories are named for some fixes only"
    progressing: "Every fix names its OWASP category, with CWE identifiers for some"
    proficient: "Every fix names its OWASP category and, where available, its CWE, and connects to a threat from your STRIDE threat model"
  - weight: !!int "4"
    description: "Build and tests still pass"
    preemerging: "The project does not build"
    beginning: "The project builds but tests fail"
    progressing: "The project builds and existing tests pass, but there is no new test"
    proficient: "The project builds and its test suite, including the new access-control test from task 3, passes"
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
    beginning: "Something was submitted, but it is in the wrong place or format, or several of these checks fail: the report link opens for the grader, the repository is shared, and the right project is linked"
    progressing: "Submitted in your project repository, linked from your project website with at most one small slip in these checks: the report link opens for the grader, the repository is shared, and the right project is linked"
    proficient: "Submitted once, in your project repository, linked from your project website, and every check passes: the report link opens for the grader, the repository is shared, and the right project is linked"
  - weight: !!int "5"
    description: "Documentation"
    preemerging: "There is no report, so a reader cannot tell how to read, build, or run the work"
    beginning: "The report is present but thin, and parts are missing or hard to follow: each fix has a short writeup, and the README says how to run the build, the tests, and set the environment variable"
    progressing: "The report covers most of what a reader needs (each fix has a short writeup, and the README says how to run the build, the tests, and set the environment variable), with one or two gaps or unclear steps"
    proficient: "The report is complete and clear (each fix has a short writeup, and the README says how to run the build, the tests, and set the environment variable), so a reader who has never seen the work can follow it without asking"
  - weight: !!int "4"
    description: "All required files included"
    preemerging: "Most of the required items are missing: the report with four before/after entries, the code changes, the new test, and the .gitignore entry"
    beginning: "Several required items are missing or will not open: the report with four before/after entries, the code changes, the new test, and the .gitignore entry"
    progressing: "All but one of the required items are present and open: the report with four before/after entries, the code changes, the new test, and the .gitignore entry"
    proficient: "Every required item is present and opens: the report with four before/after entries, the code changes, the new test, and the .gitignore entry"
  - weight: !!int "3"
    description: "Nothing extraneous"
    preemerging: "The submission is cluttered with unrelated material (build output, node_modules, an .env file with real values, or a secret in the repository), or contains a secret or password"
    beginning: "Several unneeded items are included (build output, node_modules, an .env file with real values, or a secret in the repository), or old and duplicate copies sit beside the final version"
    progressing: "One or two unneeded items are included (build output, node_modules, an .env file with real values, or a secret in the repository), with no secrets"
    proficient: "Only what the assignment asks for is included: no build output, node_modules, an .env file with real values, or a secret in the repository, no duplicates or old copies, and no secrets"
  - weight: !!int "4"
    description: "Organization"
    preemerging: "The report has no visible structure, so the grader must hunt for each part"
    beginning: "The report has some structure, but the order is illogical or formatting changes from section to section"
    progressing: "The report follows a sensible order with headings or folders, with a few inconsistencies"
    proficient: "The report follows the order the assignment lists, with clear headings or folders and consistent formatting throughout"
  - weight: !!int "3"
    description: "Naming"
    preemerging: "Names follow neither the names the assignment specifies (a commit for each fix, named for the fix) nor a consistent convention, so the grader cannot tell what each item is"
    beginning: "Some names follow the names the assignment specifies (a commit for each fix, named for the fix) or a consistent convention you chose, but many are generic (for example final2, untitled, or doc1)"
    progressing: "Most names follow the names the assignment specifies (a commit for each fix, named for the fix) or a consistent convention you chose, with one or two unclear names"
    proficient: "Every name follows the names the assignment specifies (a commit for each fix, named for the fix) or, where it specifies none, a reasonable convention you chose and applied consistently, and each name says what the item is"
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
