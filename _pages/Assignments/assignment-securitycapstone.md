---
layout: assignment
permalink: /Assignments/SecurityCapstone
title: "CS375: Software Engineering - Cybersecurity Capstone: Secure Your System End to End"


info:
  coursenum: CS375
  points: 100
  purpose: "Carry out a complete, professional security assessment of a real system: model the threats, automate scanning, test it the way an attacker would, fix what you find and report it so others can reproduce it."
  goals:
    - To produce a complete STRIDE threat model of a software system, supported by a data-flow diagram
    - To integrate automated static analysis and dependency scanning into a continuous integration pipeline that must pass on the main branch
    - To conduct a penetration test following a documented, repeatable methodology and to rate findings by severity using CVSS
    - To build a security regression test suite of abuse cases that prevents fixed vulnerabilities from returning
    - To remediate discovered vulnerabilities and report the engagement in a professional format validated against the OWASP Application Security Verification Standard (ASVS)

  first_draft:
    description: "A short first draft, scored 1 to 3 in each category. Submit it by its due date and use the feedback in your final draft."
    rubric:
      - description: "Scope and rules of engagement"
        one: "The scope and rules of engagement are missing, or the target is not approved."
        two: "A scope or a set of rules is stated, but not both, or the target is not approved."
        three: "The scope, authorization and rules of engagement are stated, and the target is approved."
      - description: "Data-flow diagram and STRIDE started"
        one: "No diagram or threat model is started."
        two: "A diagram or a partial threat model exists, with trust boundaries or flows missing."
        three: "A data-flow diagram marks the trust boundaries, and STRIDE threats are started for the main elements and flows."
      - description: "CI security scanning started"
        one: "No scanning is configured."
        two: "Static or dependency scanning is configured, but it does not run on push."
        three: "Static and dependency scanning run on push, and the findings are triaged or planned."
      - description: "Findings and remediation started"
        one: "No findings or fixes are started."
        two: "A test is started, with findings but no reproduction steps or fixes."
        three: "Findings have evidence and reproduction steps, and the top findings are fixed or planned in severity order."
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
    description: "Data-flow diagram with trust boundaries"
    preemerging: "You provide no data-flow diagram"
    beginning: "Your diagram shows only part of the system or marks no trust boundaries"
    progressing: "Your diagram shows the major components and flows and marks most trust boundaries (browser to server, server to database)"
    proficient: "Your clear diagram shows every component, data store, and flow, and marks every trust boundary where data crosses from less-trusted to more-trusted"
  - weight: !!int "7"
    description: "STRIDE applied to each element and flow"
    preemerging: "You provide no threat model, or it lists generic risks that you do not tie to the system"
    beginning: "You apply STRIDE to only part of the system, or your threats name no element"
    progressing: "You apply STRIDE to the major components with plausible threats and mitigations"
    proficient: "You apply STRIDE to each element and data flow. Each threat names the CIA property it violates, has a priority, and carries a mitigation mapped to OWASP and CWE, with where you address it"
  - weight: !!int "4"
    description: "Static analysis (SAST) in CI"
    preemerging: "You configure no static analysis"
    beginning: "You configure CodeQL or Semgrep, but it does not run on push"
    progressing: "Static analysis runs on each push, but you do not triage its findings"
    proficient: "CodeQL or Semgrep runs on every push and gates the pipeline, and you triage each finding as fixed or accepted risk, with a reason"
  - weight: !!int "4"
    description: "Dependency and supply-chain scanning in CI"
    preemerging: "You configure no dependency scanning"
    beginning: "You configure a scanner (Dependabot, npm audit, or dependency review), but it does not run on push"
    progressing: "Dependency scanning runs on each push, but you do not triage its findings"
    proficient: "Dependency scanning runs on every push and gates the pipeline, and you fix each finding or justify it as accepted risk"
  - weight: !!int "4"
    description: "Passing CI run on the main branch"
    preemerging: "The security checks fail on main, or no run exists"
    beginning: "The checks pass on a branch but not on main"
    progressing: "The checks pass on main, but your report does not link the run"
    proficient: "The security checks pass on main, and your report links to the passing run"
  - weight: !!int "4"
    description: "Scope and rules of engagement"
    preemerging: "You state no scope or rules of engagement"
    beginning: "You state a scope without rules of engagement, or your scope covers systems you are not authorized to test"
    progressing: "You state the scope and rules of engagement before you test"
    proficient: "You state the scope, authorization, and rules of engagement first, and you test only authorized systems"
  - weight: !!int "4"
    description: "Documented methodology"
    preemerging: "You state no methodology, so a reader cannot repeat your testing"
    beginning: "You describe your testing, but you do not tie it to a methodology"
    progressing: "You name the OWASP Web Security Testing Guide or PTES and follow it in part"
    proficient: "You follow the OWASP Web Security Testing Guide or PTES and list its phases or test categories, so a reader can repeat your test"
  - weight: !!int "5"
    description: "Findings with evidence and reproduction steps"
    preemerging: "You report no findings"
    beginning: "You list findings without evidence or steps"
    progressing: "Most of your findings have evidence (request and response, screenshot, or script) and reproduction steps"
    proficient: "Every finding has evidence, reproduction steps, and its vulnerability class (OWASP and CWE), and a reader can reproduce each one"
  - weight: !!int "4"
    description: "CVSS rating and CIA impact"
    preemerging: "You give no severity rating"
    beginning: "You give severities without a CVSS vector"
    progressing: "Most findings have a CVSS vector and score, and you describe impact in general terms"
    proficient: "Every finding has a CVSS vector and score, and you describe its impact in terms of confidentiality, integrity, and availability"
  - weight: !!int "5"
    description: "Remediation in severity order"
    preemerging: "You remediate no findings"
    beginning: "You remediate some findings, but not the most severe first"
    progressing: "You remediate the significant findings, mostly in severity order"
    proficient: "You remediate findings in severity order (highest CVSS first), and your report describes the remediation of each"
  - weight: !!int "4"
    description: "Abuse-case regression tests that fail before and pass after"
    preemerging: "You add no abuse-case tests"
    beginning: "You write abuse-case tests, but they do not cover your findings"
    progressing: "Each significant finding has an abuse-case test, but you do not show the run that fails before the fix"
    proficient: "Each remediated finding has an abuse-case test of what must not be allowed, and your report shows it failing before the fix and passing after"
  - weight: !!int "3"
    description: "Abuse-case tests run in CI"
    preemerging: "Your tests do not run in CI"
    beginning: "Some of your tests run in CI"
    progressing: "Most of your tests run in CI and pass"
    proficient: "All your abuse-case tests run in CI on every push and pass, so a fixed vulnerability cannot silently return"
  - weight: !!int "3"
    description: "Executive summary"
    preemerging: "You write no executive summary"
    beginning: "Your summary is too technical, or it omits the headline risks"
    progressing: "Your non-technical summary names what you assessed and the main risks"
    proficient: "Your non-technical summary states what you assessed, the headline risks, and their business and user impact"
  - weight: !!int "4"
    description: "ASVS validation"
    preemerging: "You give no ASVS mapping"
    beginning: "You mention ASVS without a level or a mapping"
    progressing: "You choose an ASVS level and mark some requirements pass or fail"
    proficient: "You choose and justify an ASVS level, and you record pass or fail for each of its requirements against your system"
  - weight: !!int "3"
    description: "Residual risk and next steps"
    preemerging: "You state no residual risk"
    beginning: "You mention residual risk without detail"
    progressing: "You list the remaining risks"
    proficient: "You list the remaining risks with their severity and the next steps to address them"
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
    preemerging: "Nothing is in your project repository, linked from your project website, or the grader cannot open what was submitted"
    beginning: "You submitted something, but it is in the wrong place or format, or several of these checks fail: the report, diagram, CI run, and test links all open for the grader, and testing used only authorized systems"
    progressing: "You submitted in your project repository, linked from your project website, with at most one small slip in these checks: the report, diagram, CI run, and test links all open for the grader, and testing used only authorized systems"
    proficient: "You submitted once, in your project repository, linked from your project website, and every check passes: the report, diagram, CI run, and test links all open for the grader, and testing used only authorized systems"
  - weight: !!int "4"
    description: "Documentation"
    preemerging: "You wrote no report, so a reader cannot follow your work"
    beginning: "Your report exists, but several parts of this standard are missing or unclear: it follows a professional structure (summary, scope, methodology, findings, remediation, ASVS, residual risk) and everything is reproducible from it"
    progressing: "Your report meets most of this standard, with one or two gaps or unclear steps: it follows a professional structure (summary, scope, methodology, findings, remediation, ASVS, residual risk) and everything is reproducible from it"
    proficient: "Your report meets all of this standard, so a reader who has never seen the work can follow it without asking you: it follows a professional structure (summary, scope, methodology, findings, remediation, ASVS, residual risk) and everything is reproducible from it"
  - weight: !!int "4"
    description: "All required files included"
    preemerging: "You are missing most of the required items: the report, the threat-model diagram, links to a passing CI run, and links to the abuse-case tests"
    beginning: "You are missing several required items, or they will not open: the report, the threat-model diagram, links to a passing CI run, and links to the abuse-case tests"
    progressing: "You included all but one required item, and each one opens: the report, the threat-model diagram, links to a passing CI run, and links to the abuse-case tests"
    proficient: "You included every required item, and each one opens: the report, the threat-model diagram, links to a passing CI run, and links to the abuse-case tests"
  - weight: !!int "3"
    description: "Nothing extraneous"
    preemerging: "Your submission is cluttered with unrelated material (build output, exploit tools or captured data not needed to reproduce, or personal data), or it contains a secret or password"
    beginning: "Your submission includes several unneeded items (build output, exploit tools or captured data not needed to reproduce, or personal data), or old and duplicate copies sit beside the final version"
    progressing: "Your submission includes one or two unneeded items (build output, exploit tools or captured data not needed to reproduce, or personal data), and no secrets"
    proficient: "Your submission includes only what the assignment asks for. It has none of these: build output, exploit tools or captured data not needed to reproduce, or personal data. It has no duplicates or old copies and no secrets."
  - weight: !!int "4"
    description: "Organization"
    preemerging: "Your report and repository have no visible structure, so the grader must hunt for each part"
    beginning: "Your report and repository have some structure, but the order is illogical or the formatting changes from section to section"
    progressing: "Your report and repository follow a sensible order with headings or folders, with a few inconsistencies"
    proficient: "Your report and repository follow the order the assignment lists, with clear headings or folders and consistent formatting throughout"
  - weight: !!int "3"
    description: "Naming"
    preemerging: "Your names follow neither the names the assignment specifies (test names that say the abuse case) nor a consistent convention, so the grader cannot tell what each item is"
    beginning: "Some of your names follow the names the assignment specifies (test names that say the abuse case) or a consistent convention you chose, but many are generic (for example final2, untitled, or doc1)"
    progressing: "Most of your names follow the names the assignment specifies (test names that say the abuse case) or a consistent convention you chose, with one or two unclear names"
    proficient: "Every name follows the names the assignment specifies (test names that say the abuse case) or, where the assignment specifies none, a reasonable convention you chose and applied consistently, and each name says what the item is"

  readings:
    - rlink: "https://owasp.org/www-project-web-security-testing-guide/"
      rtitle: "OWASP Web Security Testing Guide"
    - rlink: "https://owasp.org/www-project-application-security-verification-standard/"
      rtitle: "OWASP Application Security Verification Standard (ASVS)"
    - rlink: "https://web.archive.org/web/20261001065739/http://www.pentest-standard.org/index.php/Main_Page"
      rtitle: "Penetration Testing Execution Standard (PTES)"
    - rlink: "https://codeql.github.com/"
      rtitle: "CodeQL by GitHub"
    - rlink: "https://semgrep.dev/docs/"
      rtitle: "Semgrep Documentation"
    - rlink: "https://www.first.org/cvss/"
      rtitle: "Common Vulnerability Scoring System (CVSS) by FIRST"
    - rlink: "https://attack.mitre.org/"
      rtitle: "MITRE ATT&CK"

tags:
  - security
  - capstone

---

## What to Do

This capstone is for students who want to specialize in cybersecurity. It extends the four fixes of [Securing Your Software](./Security) into a full security engagement against your team project. With the instructor's approval, you may use a target such as [OWASP Juice Shop](https://owasp.org/www-project-juice-shop/) instead. You will threat-model the system, automate scanning in your pipeline, run a methodical penetration test, fix what you find, and report it as a professional team would.

Act as if you were hired to assess the system. A reader should be able to reproduce every claim from your report. Work through the five parts in order.

### Part 1: Threat Model (Design)

Produce a **data-flow diagram** of your system that marks every **trust boundary** (where data crosses from less-trusted to more-trusted, e.g. browser → server, server → database). Then apply [STRIDE](../Activities/SoftwareSecurity) systematically to each element and data flow. For every plausible threat, record the property it violates (CIA), a mapped mitigation with its OWASP category and/or CWE, and where in the system it is addressed. A free tool such as [OWASP Threat Dragon](https://owasp.org/www-project-threat-dragon/) is ideal for the diagram.

### Part 2: Automate Security in CI (Deployment)

Extend the continuous integration workflow you built in the [CI/CD activity](../Activities/CICD) and required for your [Test Plan](../Project/TestPlan) so that, on every push, it runs:

- **Static application security testing (SAST)** -- [CodeQL](https://codeql.github.com/) or [Semgrep](https://semgrep.dev/docs/) -- to find vulnerable code patterns.
- **Dependency / supply-chain scanning** -- Dependabot, `npm audit`, or GitHub dependency review -- to catch components with known CVEs (recall the real `polyfill.io` supply-chain incident in this course's own history).

These checks must **pass (green) on your main branch**, and your report must link to a passing run. Triage every finding: fix it, or justify it as accepted risk with a reason.

### Part 3: Penetration Test (Verification)

Conduct a penetration test following a **documented methodology** -- the [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) or the [PTES](https://web.archive.org/web/20261001065739/http://www.pentest-standard.org/index.php/Main_Page). Define and state your **scope** and **rules of engagement** first (only test systems you are authorized to test). For each finding, record:

- reproduction steps and evidence (request/response, screenshot, or script);
- the vulnerability class (OWASP/CWE);
- a [CVSS](https://www.first.org/cvss/) vector and score;
- the impact, expressed in terms of the CIA triad.

Practicing against a deliberately vulnerable app first -- [WebGoat](https://owasp.org/www-project-webgoat/) or [Juice Shop](https://owasp.org/www-project-juice-shop/) -- is a good way to build technique before testing your own system.

### Part 4: Remediate and Add Abuse-Case Tests

Remediate findings in **severity order** (highest CVSS first). For each remediated finding, add an **abuse-case regression test** -- a test of what must *not* be allowed (e.g., "an unauthenticated request receives `401`", "user Bob cannot read user Alice's note", "a 10 MB note is rejected"). Each test should **fail before** your fix and **pass after**, and it should run in CI so the vulnerability cannot silently return. These extend the layered test matrix from the [testing activity](../Activities/TestingCodeCoverage) with a security lens.

### Part 5: Security Report (with ASVS Validation)

Write a professional security report containing:

- an **executive summary** (non-technical: what you assessed, the headline risks, and their business/user impact);
- **scope, methodology, and rules of engagement**;
- **findings**, each with evidence, CWE, CVSS, and remediation status;
- an **ASVS validation**: choose an appropriate level of the [OWASP Application Security Verification Standard](https://owasp.org/www-project-application-security-verification-standard/), justify the level, and record pass/fail against its requirements for your system;
- **residual risk and next steps.**

## First Draft

Submit a first draft of the security report by its due date. It goes to the same Canvas assignment as the final report, so say in your README that it is the draft. The draft states the scope and rules of engagement, starts the data-flow diagram and STRIDE threat model, shows the CI scanning you have configured, and lists the findings and fixes you have started. Bring your questions for feedback.

## What to Turn In

Submit the report, the threat-model diagram, and links to your passing CI run and your abuse-case tests, all in your project repository and linked from your project website. As with all professional security work, ensure everything is reproducible from your documentation, and only ever test systems you are authorized to test.

Your submission has these parts:

1. The security report, with the executive summary, findings, ASVS validation, and residual risk.
2. The threat model diagram, as an image or exported file.
3. Links to your passing CI run and to your abuse-case tests.
4. Leave out build output, exploit tools or captured data that the reader does not need to reproduce your results, real credentials, and personal data. Use a `.gitignore` file to keep them out.

Name your files clearly and use the same convention throughout.

## Self-Check

- Does your data-flow diagram mark every trust boundary?
- Is your CI run green on the main branch, and is every finding fixed or justified?
- Does each penetration-test finding have steps, evidence, a CWE and a CVSS score?
- Does each abuse-case test fail before its fix and pass after?
- Did you test only systems you are authorized to test?
