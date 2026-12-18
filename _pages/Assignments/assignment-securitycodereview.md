---
layout: assignment
permalink: /Assignments/SecurityCodeReview
title: "CS375: Software Engineering - Secure Code Review Assessment"


info:
  coursenum: CS375
  points: 100
  purpose: "Practice reviewing code the way a security engineer does: find each flaw, name it with a shared vocabulary, rate it, and say exactly how to fix it."
  goals:
    - To audit a piece of code for security vulnerabilities and identify each concrete flaw
    - To classify each finding with its OWASP Top 10 category, CWE identifier, and a severity rating
    - To propose a correct, specific fix for each finding
    - To communicate the results as a clear, professional code-review report

  rubric:
  - weight: !!int "22"
    description: "Vulnerability identification (coverage)"
    preemerging: "You identify few or no genuine vulnerabilities, or the issues you report are not real security flaws"
    beginning: "You identify some vulnerabilities, but you miss several of the planted flaws (hardcoded secret, SQL injection, verbose errors, unsigned token, unverified decode, XSS, missing null check)"
    progressing: "You identify most of the planted vulnerabilities, with few false positives"
    proficient: "You identify nearly all planted vulnerabilities with essentially no false positives, and you note where a flaw has further downstream impact"
  - weight: !!int "6"
    description: "Location of each finding"
    preemerging: "Your findings do not say where in the code they are"
    beginning: "Some of your findings give a line or marker"
    progressing: "Most of your findings give the numbered marker and a one-line description"
    proficient: "Every finding names its line or numbered marker and gives a one-line description of the flaw"
  - weight: !!int "12"
    description: "Classification: OWASP category and CWE"
    preemerging: "You do not classify your findings, or most classifications are incorrect"
    beginning: "Some of your findings carry an OWASP or CWE label, but the categories are often wrong"
    progressing: "You correctly map most findings to an OWASP Top 10 category and CWE"
    proficient: "You correctly map every finding to its OWASP Top 10 category and CWE identifier"
  - weight: !!int "7"
    description: "Severity with justification"
    preemerging: "You give no severity"
    beginning: "You give severities without a reason, or they are often wrong"
    progressing: "Most of your findings have a reasonable severity with a one-sentence reason"
    proficient: "Every finding has a low, medium, high, or critical severity with a one-sentence justification (for example, a CVSS-style rationale)"
  - weight: !!int "7"
    description: "Impact in terms of the CIA triad"
    preemerging: "You describe no impact"
    beginning: "You describe impact in general terms for some findings"
    progressing: "For most findings, you describe the impact on at least one CIA property"
    proficient: "For each finding, you say what an attacker could actually do, in terms of confidentiality, integrity, and availability"
  - weight: !!int "14"
    description: "Proposed fixes"
    preemerging: "Your fixes are missing, or they would not resolve the vulnerability"
    beginning: "Your fixes are vague or incomplete, or they address symptoms and not the root cause"
    progressing: "Each significant finding has a specific fix that addresses the root cause"
    proficient: "Each finding has a specific, correct fix that addresses the root cause, with corrected code where helpful, and a test or defense-in-depth measure where one should accompany it"
  - weight: !!int "3"
    description: "Prioritization and accuracy"
    preemerging: "Your findings are in no order and padded with false positives"
    beginning: "Your findings are in no clear order, or several are false positives"
    progressing: "You mostly order your findings by severity, with few false positives"
    proficient: "You order your findings with the most serious first, with no padding and no false positives"
  - weight: !!int "5"
    description: "Submitted on time"
    preemerging: "The submission arrived after the deliverable closed (10 days past the due date, or in finals week), or never arrived, so it earns no credit"
    beginning: "The submission arrived 5 to 10 days after the due date, so the late penalty of 10% per day is at least 50%"
    progressing: "The submission arrived 1 to 4 days after the due date, so the late penalty of 10% per day applies"
    proficient: "The submission is time-stamped on or before the due date and time, with no late penalty"
  - weight: !!int "4"
    description: "Submission logistics"
    preemerging: "Nothing is in the place the assessment says to submit it (Markdown or PDF), or the grader cannot open what was submitted"
    beginning: "You submitted something, but it is in the wrong place or format, or several of these checks fail: the report is in Markdown or PDF, opens, and is one submission with your name on it"
    progressing: "You submitted in the place the assessment says to submit it (Markdown or PDF), with at most one small slip in these checks: the report is in Markdown or PDF, opens, and is one submission with your name on it"
    proficient: "You submitted once, in the place the assessment says to submit it (Markdown or PDF), and every check passes: the report is in Markdown or PDF, opens, and is one submission with your name on it"
  - weight: !!int "5"
    description: "Documentation"
    preemerging: "You wrote no report, so a reader cannot follow your work"
    beginning: "Your report exists, but several parts of this standard are missing or unclear: each finding has the five parts (location, classification, severity, impact, fix) and the report is written so a developer could remediate from it"
    progressing: "Your report meets most of this standard, with one or two gaps or unclear steps: each finding has the five parts (location, classification, severity, impact, fix) and the report is written so a developer could remediate from it"
    proficient: "Your report meets all of this standard, so a reader who has never seen the work can follow it without asking you: each finding has the five parts (location, classification, severity, impact, fix) and the report is written so a developer could remediate from it"
  - weight: !!int "4"
    description: "All required files included"
    preemerging: "You are missing most of the required items: the single report file with an entry for each finding"
    beginning: "You are missing several required items, or they will not open: the single report file with an entry for each finding"
    progressing: "You included all but one required item, and each one opens: the single report file with an entry for each finding"
    proficient: "You included every required item, and each one opens: the single report file with an entry for each finding"
  - weight: !!int "3"
    description: "Nothing extraneous"
    preemerging: "Your submission is cluttered with unrelated material (a copy of the code without comments, unrelated notes, or duplicate drafts), or it contains a secret or password"
    beginning: "Your submission includes several unneeded items (a copy of the code without comments, unrelated notes, or duplicate drafts), or old and duplicate copies sit beside the final version"
    progressing: "Your submission includes one or two unneeded items (a copy of the code without comments, unrelated notes, or duplicate drafts), and no secrets"
    proficient: "Your submission includes only what the assignment asks for. It has none of these: a copy of the code without comments, unrelated notes, or duplicate drafts. It has no duplicates or old copies and no secrets."
  - weight: !!int "4"
    description: "Organization"
    preemerging: "Your report has no visible structure, so the grader must hunt for each part"
    beginning: "Your report has some structure, but the order is illogical or the formatting changes from section to section"
    progressing: "Your report follows a sensible order with headings or folders, with a few inconsistencies"
    proficient: "Your report follows the order the assignment lists, with clear headings or folders and consistent formatting throughout"
  - weight: !!int "4"
    description: "Naming"
    preemerging: "Your names follow neither the names the assignment specifies (Finding numbers that match the code markers, such as Finding 2 for marker 2) nor a consistent convention, so the grader cannot tell what each item is"
    beginning: "Some of your names follow the names the assignment specifies (Finding numbers that match the code markers, such as Finding 2 for marker 2) or a consistent convention you chose, but many are generic (for example final2, untitled, or doc1)"
    progressing: "Most of your names follow the names the assignment specifies (Finding numbers that match the code markers, such as Finding 2 for marker 2) or a consistent convention you chose, with one or two unclear names"
    proficient: "Every name follows the names the assignment specifies (Finding numbers that match the code markers, such as Finding 2 for marker 2) or, where the assignment specifies none, a reasonable convention you chose and applied consistently, and each name says what the item is"

  readings:
    - rlink: "https://owasp.org/www-project-top-ten/"
      rtitle: "OWASP Top 10"
    - rlink: "https://cwe.mitre.org/"
      rtitle: "Common Weakness Enumeration (CWE) by MITRE"
    - rlink: "https://www.first.org/cvss/calculator/3.1"
      rtitle: "CVSS v3.1 Calculator by FIRST"

tags:
  - security
  - assessment

---

## What to Do

You are a security reviewer. Below is a small Node and Express login and notes handler, in the style of the [JWT and MVC example](../Activities/MVC) and the [databases activity](../Activities/Cloud5). It has several planted vulnerabilities. Find them, classify them and propose fixes, as you would when you review a teammate's pull request.

1. Read the code once for what it does, and a second time looking for flaws. Each numbered marker points at one suspect line, but some flaws are not marked.
2. Write a report with one entry for each vulnerability, in order of severity (most serious first).
3. In each entry, give these five things:
   - Location: the line or marker, and a one-line description of the flaw.
   - Classification: the [OWASP Top 10](https://owasp.org/www-project-top-ten/) category and the [CWE](https://cwe.mitre.org/) identifier.
   - Severity: low, medium, high or critical, with one sentence of reasoning. A [CVSS](https://www.first.org/cvss/calculator/3.1) rationale is welcome.
   - Impact: what an attacker could do, in terms of the CIA triad.
   - Fix: a specific fix for the root cause, with corrected code where it helps, and any test or extra defense that should go with it.
4. Cover the code thoroughly. There are more than three issues. Do not pad the report with false alarms: accuracy counts as much as coverage.

## The Code Under Review

```javascript
const express = require('express');
const jwt = require('jsonwebtoken');
const db = require('./db');
const app = express();
app.use(express.json());

const JWT_SECRET = "s3cr3t-do-not-share";   // (1)

// Log a user in
app.post('/login', (req, res) => {
  const { username, password } = req.body;
  const q = "SELECT * FROM Users WHERE name = '" + username +
            "' AND password = '" + password + "'";        // (2)
  db.query(q, (err, rows) => {
    if (err) return res.status(500).send(err.stack);       // (3)
    if (rows.length === 0) return res.status(401).send('bad login');
    const token = jwt.sign({ sub: rows[0].id, role: rows[0].role }, JWT_SECRET);  // (4)
    res.json({ token });
  });
});

// Read a note by id
app.get('/notes/:id', (req, res) => {
  const token = req.headers.authorization;
  const user = jwt.decode(token);                          // (5)
  db.query("SELECT * FROM Notes WHERE id = ?", [req.params.id], (err, rows) => {
    const note = rows[0];
    res.send('<h1>' + note.title + '</h1><p>' + note.body + '</p>');  // (6) (7)
  });
});

app.listen(3000);
```

## What to Turn In

Submit your report (Markdown or PDF) as directed. The rubric scores finding, classifying and fixing separately, so a finding you cannot classify or fix still earns partial credit, as in a real review.

Your submission has these parts:

1. One report file in Markdown or PDF, with your name on it, with one entry per finding, labeled to match the numbered markers in the code (for example, Finding 2 for marker 2).
2. Leave out a copy of the code without comments, unrelated notes, and duplicate drafts.

Name your report clearly.

## Self-Check

- Does every numbered marker in the code have an entry, or a sentence saying why it is not a flaw?
- Does each entry have all five parts: location, classification, severity, impact and fix?
- Could a teammate apply each fix from your description alone?
- Are the entries ordered from most to least serious?
