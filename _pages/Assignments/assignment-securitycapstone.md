---
layout: assignment
permalink: /Assignments/SecurityCapstone
title: "CS375: Software Engineering - Cybersecurity Capstone: Secure Your System End to End"


info:
  coursenum: CS375
  points: 100
  goals:
    - To produce a complete STRIDE threat model of a software system, supported by a data-flow diagram
    - To integrate automated static analysis and dependency scanning into a continuous integration pipeline that must pass on the main branch
    - To conduct a penetration test following a documented, repeatable methodology and to rate findings by severity using CVSS
    - To build a security regression test suite of abuse cases that prevents fixed vulnerabilities from returning
    - To remediate discovered vulnerabilities and report the engagement in a professional format validated against the OWASP Application Security Verification Standard (ASVS)

  rubric:
  - weight: !!int "6"
    description: "Data-flow diagram with trust boundaries"
    preemerging: "No data-flow diagram is provided"
    beginning: "A diagram is provided but shows only part of the system or marks no trust boundaries"
    progressing: "A diagram shows the major components and flows and marks most trust boundaries (browser to server, server to database)"
    proficient: "A clear diagram shows every component, data store, and flow, and marks every trust boundary where data crosses from less-trusted to more-trusted"
  - weight: !!int "8"
    description: "STRIDE applied to each element and flow"
    preemerging: "No threat model is provided, or it lists generic risks not tied to the system"
    beginning: "STRIDE is applied to only part of the system, or threats are not tied to elements"
    progressing: "STRIDE is applied to the major components with plausible threats and mitigations"
    proficient: "STRIDE is applied systematically to each element and data flow, each threat names the CIA property it violates, is prioritized, and carries a mapped mitigation (OWASP and CWE) and where it is addressed"
  - weight: !!int "5"
    description: "Static analysis (SAST) in CI"
    preemerging: "No static analysis is configured"
    beginning: "CodeQL or Semgrep is configured but does not run on push"
    progressing: "Static analysis runs on each push, but findings are not triaged"
    proficient: "CodeQL or Semgrep runs on every push, gates the pipeline, and its findings are triaged as fixed or accepted risk with a reason"
  - weight: !!int "5"
    description: "Dependency and supply-chain scanning in CI"
    preemerging: "No dependency scanning is configured"
    beginning: "A scanner (Dependabot, npm audit, or dependency review) is configured but does not run on push"
    progressing: "Dependency scanning runs on each push, but findings are not triaged"
    proficient: "Dependency scanning runs on every push, gates the pipeline, and each finding is fixed or justified as accepted risk"
  - weight: !!int "4"
    description: "Passing CI run on the main branch"
    preemerging: "The security checks fail on main, or no run exists"
    beginning: "The checks pass on a branch but not on main"
    progressing: "The checks pass on main, but the report does not link the run"
    proficient: "The security checks pass on main, and the report links to the passing run"
  - weight: !!int "4"
    description: "Scope and rules of engagement"
    preemerging: "No scope or rules of engagement are stated"
    beginning: "Scope is stated without rules of engagement, or covers systems you are not authorized to test"
    progressing: "Scope and rules of engagement are stated before testing"
    proficient: "Scope, authorization, and rules of engagement are stated first, and only authorized systems are tested"
  - weight: !!int "4"
    description: "Documented methodology"
    preemerging: "No methodology is stated and testing cannot be repeated"
    beginning: "Testing is described but not tied to a methodology"
    progressing: "The OWASP Web Security Testing Guide or PTES is named and followed in part"
    proficient: "The OWASP Web Security Testing Guide or PTES is followed, with the phases or test categories listed so a reader can repeat the test"
  - weight: !!int "6"
    description: "Findings with evidence and reproduction steps"
    preemerging: "No findings are reported"
    beginning: "Findings are listed without evidence or steps"
    progressing: "Most findings have evidence (request and response, screenshot, or script) and reproduction steps"
    proficient: "Every finding has evidence, reproduction steps, and its vulnerability class (OWASP and CWE), and a reader can reproduce each"
  - weight: !!int "5"
    description: "CVSS rating and CIA impact"
    preemerging: "No severity rating is given"
    beginning: "Severities are given without a CVSS vector"
    progressing: "Most findings have a CVSS vector and score, with impact described in general terms"
    proficient: "Every finding has a CVSS vector and score and an impact described in terms of confidentiality, integrity, and availability"
  - weight: !!int "6"
    description: "Remediation in severity order"
    preemerging: "No findings are remediated"
    beginning: "Some findings are remediated, but not the most severe first"
    progressing: "The significant findings are remediated, mostly in severity order"
    proficient: "Findings are remediated in severity order (highest CVSS first), and the remediation of each is described in the report"
  - weight: !!int "5"
    description: "Abuse-case regression tests that fail before and pass after"
    preemerging: "No abuse-case tests are added"
    beginning: "Abuse-case tests exist but do not cover the findings"
    progressing: "Each significant finding has an abuse-case test, but the failing-before run is not shown"
    proficient: "Each remediated finding has an abuse-case test of what must not be allowed, and the report shows it failing before the fix and passing after"
  - weight: !!int "3"
    description: "Abuse-case tests run in CI"
    preemerging: "The tests do not run in CI"
    beginning: "Some tests run in CI"
    progressing: "Most tests run in CI and pass"
    proficient: "All abuse-case tests run in CI on every push and pass, so a fixed vulnerability cannot silently return"
  - weight: !!int "3"
    description: "Executive summary"
    preemerging: "No executive summary"
    beginning: "A summary is present but is too technical or omits the headline risks"
    progressing: "A non-technical summary names what was assessed and the main risks"
    proficient: "A non-technical summary states what was assessed, the headline risks, and their business and user impact"
  - weight: !!int "5"
    description: "ASVS validation"
    preemerging: "No ASVS mapping is given"
    beginning: "ASVS is mentioned without a level or a mapping"
    progressing: "An ASVS level is chosen and some requirements are marked pass or fail"
    proficient: "An ASVS level is chosen and justified, and pass or fail is recorded for each of its requirements against your system"
  - weight: !!int "3"
    description: "Residual risk and next steps"
    preemerging: "No residual risk is stated"
    beginning: "Residual risk is mentioned without detail"
    progressing: "Remaining risks are listed"
    proficient: "Remaining risks are listed with their severity and the next steps to address them"
  - weight: !!int "5"
    description: "Submitted on time"
    preemerging: "The submission arrived after the deliverable closed (10 days past the due date, or in finals week), or never arrived, so it earns no credit"
    beginning: "The submission arrived 5 to 10 days after the due date, so the late penalty of 10% per day is at least 50%"
    progressing: "The submission arrived 1 to 4 days after the due date, so the late penalty of 10% per day applies"
    proficient: "The submission is time-stamped on or before the due date and time, with no late penalty"
  - weight: !!int "4"
    description: "Submission logistics"
    preemerging: "Nothing is in your project repository, linked from your project website, or the grader cannot open what was submitted"
    beginning: "Something was submitted, but it is in the wrong place or format, or several of these checks fail: the report, diagram, CI run, and test links all open for the grader, and testing used only authorized systems"
    progressing: "Submitted in your project repository, linked from your project website with at most one small slip in these checks: the report, diagram, CI run, and test links all open for the grader, and testing used only authorized systems"
    proficient: "Submitted once, in your project repository, linked from your project website, and every check passes: the report, diagram, CI run, and test links all open for the grader, and testing used only authorized systems"
  - weight: !!int "5"
    description: "Documentation"
    preemerging: "There is no report, so a reader cannot tell how to read, build, or run the work"
    beginning: "The report is present but thin, and parts are missing or hard to follow: it follows a professional structure (summary, scope, methodology, findings, remediation, ASVS, residual risk) and everything is reproducible from it"
    progressing: "The report covers most of what a reader needs (it follows a professional structure (summary, scope, methodology, findings, remediation, ASVS, residual risk) and everything is reproducible from it), with one or two gaps or unclear steps"
    proficient: "The report is complete and clear (it follows a professional structure (summary, scope, methodology, findings, remediation, ASVS, residual risk) and everything is reproducible from it), so a reader who has never seen the work can follow it without asking"
  - weight: !!int "4"
    description: "All required files included"
    preemerging: "Most of the required items are missing: the report, the threat-model diagram, links to a passing CI run, and links to the abuse-case tests"
    beginning: "Several required items are missing or will not open: the report, the threat-model diagram, links to a passing CI run, and links to the abuse-case tests"
    progressing: "All but one of the required items are present and open: the report, the threat-model diagram, links to a passing CI run, and links to the abuse-case tests"
    proficient: "Every required item is present and opens: the report, the threat-model diagram, links to a passing CI run, and links to the abuse-case tests"
  - weight: !!int "3"
    description: "Nothing extraneous"
    preemerging: "The submission is cluttered with unrelated material (build output, exploit tools or captured data not needed to reproduce, real credentials, or personal data), or contains a secret or password"
    beginning: "Several unneeded items are included (build output, exploit tools or captured data not needed to reproduce, real credentials, or personal data), or old and duplicate copies sit beside the final version"
    progressing: "One or two unneeded items are included (build output, exploit tools or captured data not needed to reproduce, real credentials, or personal data), with no secrets"
    proficient: "Only what the assignment asks for is included: no build output, exploit tools or captured data not needed to reproduce, real credentials, or personal data, no duplicates or old copies, and no secrets"
  - weight: !!int "4"
    description: "Organization"
    preemerging: "The report and repository has no visible structure, so the grader must hunt for each part"
    beginning: "The report and repository has some structure, but the order is illogical or formatting changes from section to section"
    progressing: "The report and repository follows a sensible order with headings or folders, with a few inconsistencies"
    proficient: "The report and repository follows the order the assignment lists, with clear headings or folders and consistent formatting throughout"
  - weight: !!int "3"
    description: "Naming"
    preemerging: "Names follow neither the names the assignment specifies (test names that say the abuse case) nor a consistent convention, so the grader cannot tell what each item is"
    beginning: "Some names follow the names the assignment specifies (test names that say the abuse case) or a consistent convention you chose, but many are generic (for example final2, untitled, or doc1)"
    progressing: "Most names follow the names the assignment specifies (test names that say the abuse case) or a consistent convention you chose, with one or two unclear names"
    proficient: "Every name follows the names the assignment specifies (test names that say the abuse case) or, where it specifies none, a reasonable convention you chose and applied consistently, and each name says what the item is"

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

This capstone is for students who want to specialize in cybersecurity. It takes the four-fix [Securing Your Software](./Security) assignment and turns it into a complete, professional security engagement against your team project (or, with the instructor's approval, against a designated target such as [OWASP Juice Shop](https://owasp.org/www-project-juice-shop/)). You will threat-model the whole system, automate security scanning in your pipeline, run a methodical penetration test, remediate what you find, and report it the way a professional security team would.

Treat this as if you were hired to assess the system. Everything you claim should be **reproducible** by the reader from your report.

### 1. Threat Model (Design)

Produce a **data-flow diagram** of your system that marks every **trust boundary** (where data crosses from less-trusted to more-trusted, e.g. browser → server, server → database). Then apply [STRIDE](../Activities/SoftwareSecurity) systematically to each element and data flow. For every plausible threat, record the property it violates (CIA), a mapped mitigation with its OWASP category and/or CWE, and where in the system it is addressed. A free tool such as [OWASP Threat Dragon](https://owasp.org/www-project-threat-dragon/) is ideal for the diagram.

### 2. Automate Security in CI (Deployment)

Extend the continuous integration workflow you built in the [CI/CD activity](../Activities/CICD) and required for your [Test Plan](../Project/TestPlan) so that, on every push, it runs:

* **Static application security testing (SAST)** -- [CodeQL](https://codeql.github.com/) or [Semgrep](https://semgrep.dev/docs/) -- to find vulnerable code patterns.
* **Dependency / supply-chain scanning** -- Dependabot, `npm audit`, or GitHub dependency review -- to catch components with known CVEs (recall the real `polyfill.io` supply-chain incident in this course's own history).

These checks must **pass (green) on your main branch**, and your report must link to a passing run. Triage every finding: fix it, or justify it as accepted risk with a reason.

### 3. Penetration Test (Verification)

Conduct a penetration test following a **documented methodology** -- the [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) or the [PTES](https://web.archive.org/web/20261001065739/http://www.pentest-standard.org/index.php/Main_Page). Define and state your **scope** and **rules of engagement** first (only test systems you are authorized to test). For each finding, record:

* reproduction steps and evidence (request/response, screenshot, or script);
* the vulnerability class (OWASP/CWE);
* a [CVSS](https://www.first.org/cvss/) vector and score;
* the impact, expressed in terms of the CIA triad.

Practicing against a deliberately vulnerable app first -- [WebGoat](https://owasp.org/www-project-webgoat/) or [Juice Shop](https://owasp.org/www-project-juice-shop/) -- is a good way to build technique before testing your own system.

### 4. Remediate and Add Abuse-Case Tests

Remediate findings in **severity order** (highest CVSS first). For each remediated finding, add an **abuse-case regression test** -- a test of what must *not* be allowed (e.g., "an unauthenticated request receives `401`", "user Bob cannot read user Alice's note", "a 10 MB note is rejected"). Each test should **fail before** your fix and **pass after**, and it should run in CI so the vulnerability cannot silently return. These extend the layered test matrix from the [testing activity](../Activities/TestingCodeCoverage) with a security lens.

### 5. Security Report (with ASVS Validation)

Write a professional security report containing:

* an **executive summary** (non-technical: what you assessed, the headline risks, and their business/user impact);
* **scope, methodology, and rules of engagement**;
* **findings**, each with evidence, CWE, CVSS, and remediation status;
* an **ASVS validation**: choose an appropriate level of the [OWASP Application Security Verification Standard](https://owasp.org/www-project-application-security-verification-standard/), justify the level, and record pass/fail against its requirements for your system;
* **residual risk and next steps.**

## What to Turn In

Submit the report, the threat-model diagram, and links to your passing CI run and your abuse-case tests, all in your project repository and linked from your project website. As with all professional security work, ensure everything is reproducible from your documentation, and only ever test systems you are authorized to test.

Your submission has these parts:

1. The security report, with the executive summary, findings, ASVS validation, and residual risk.
2. The threat model diagram, as an image or exported file.
3. Links to your passing CI run and to your abuse-case tests.
4. Leave out build output, exploit tools or captured data that the reader does not need to reproduce your results, real credentials, and personal data. Use a `.gitignore` file to keep them out.

Name your files clearly and use the same convention throughout.
