---
layout: assignment
permalink: /Assignments/SecurityCodeReview
title: "CS375: Software Engineering - Secure Code Review Assessment"


info:
  coursenum: CS375
  points: 100
  goals:
    - To audit a piece of code for security vulnerabilities and identify each concrete flaw
    - To classify each finding with its OWASP Top 10 category, CWE identifier, and a severity rating
    - To propose a correct, specific fix for each finding
    - To communicate the results as a clear, professional code-review report

  rubric:
  - weight: !!int "22"
    description: "Vulnerability identification (coverage)"
    preemerging: "Few or no genuine vulnerabilities are identified, or reported issues are not real security flaws"
    beginning: "Some vulnerabilities are identified, but several of the planted flaws (hardcoded secret, SQL injection, verbose errors, unsigned token, unverified decode, XSS, missing null check) are missed"
    progressing: "Most of the planted vulnerabilities are identified, with few false positives"
    proficient: "Nearly all planted vulnerabilities are identified with essentially no false positives, and you note where a flaw has further downstream impact"
  - weight: !!int "6"
    description: "Location of each finding"
    preemerging: "Findings do not say where in the code they are"
    beginning: "Some findings give a line or marker"
    progressing: "Most findings give the numbered marker and a one-line description"
    proficient: "Every finding names its line or numbered marker and gives a one-line description of the flaw"
  - weight: !!int "12"
    description: "Classification: OWASP category and CWE"
    preemerging: "Findings are not classified, or classifications are largely incorrect"
    beginning: "Some findings carry an OWASP or CWE label, but categories are frequently wrong"
    progressing: "Most findings are correctly mapped to an OWASP Top 10 category and CWE"
    proficient: "Every finding is correctly mapped to its OWASP Top 10 category and CWE identifier"
  - weight: !!int "7"
    description: "Severity with justification"
    preemerging: "No severity is given"
    beginning: "Severities are given without a reason or are frequently wrong"
    progressing: "Most findings have a reasonable severity with a one-sentence reason"
    proficient: "Every finding has a low, medium, high, or critical severity with a one-sentence justification (for example, a CVSS-style rationale)"
  - weight: !!int "7"
    description: "Impact in terms of the CIA triad"
    preemerging: "No impact is described"
    beginning: "Impact is described in general terms for some findings"
    progressing: "Impact on at least one CIA property is described for most findings"
    proficient: "Each finding says what an attacker could actually do, in terms of confidentiality, integrity, and availability"
  - weight: !!int "14"
    description: "Proposed fixes"
    preemerging: "Fixes are missing or would not resolve the vulnerability"
    beginning: "Fixes are suggested but are vague, incomplete, or address symptoms rather than the root cause"
    progressing: "Each significant finding has a specific fix that addresses the root cause"
    proficient: "Each finding has a specific, correct fix addressing the root cause, with corrected code where helpful, and a test or defense-in-depth measure where one should accompany it"
  - weight: !!int "3"
    description: "Prioritization and accuracy"
    preemerging: "Findings are in no order and padded with false positives"
    beginning: "Findings are in no clear order, or several are false positives"
    progressing: "Findings are mostly ordered by severity, with few false positives"
    proficient: "Findings are ordered most serious first, with no padding and no false positives"
  - weight: !!int "5"
    description: "Submitted on time"
    preemerging: "The submission arrived after the deliverable closed (10 days past the due date, or in finals week), or never arrived, so it earns no credit"
    beginning: "The submission arrived 5 to 10 days after the due date, so the late penalty of 10% per day is at least 50%"
    progressing: "The submission arrived 1 to 4 days after the due date, so the late penalty of 10% per day applies"
    proficient: "The submission is time-stamped on or before the due date and time, with no late penalty"
  - weight: !!int "4"
    description: "Submission logistics"
    preemerging: "Nothing is in the place the assessment says to submit it (Markdown or PDF), or the grader cannot open what was submitted"
    beginning: "Something was submitted, but it is in the wrong place or format, or several of these checks fail: the report is in Markdown or PDF, opens, and is one submission with your name on it"
    progressing: "Submitted in the place the assessment says to submit it (Markdown or PDF) with at most one small slip in these checks: the report is in Markdown or PDF, opens, and is one submission with your name on it"
    proficient: "Submitted once, in the place the assessment says to submit it (Markdown or PDF), and every check passes: the report is in Markdown or PDF, opens, and is one submission with your name on it"
  - weight: !!int "5"
    description: "Documentation"
    preemerging: "There is no report, so a reader cannot tell how to read, build, or run the work"
    beginning: "The report is present but thin, and parts are missing or hard to follow: each finding has the five parts (location, classification, severity, impact, fix) and the report is written so a developer could remediate from it"
    progressing: "The report covers most of what a reader needs (each finding has the five parts (location, classification, severity, impact, fix) and the report is written so a developer could remediate from it), with one or two gaps or unclear steps"
    proficient: "The report is complete and clear (each finding has the five parts (location, classification, severity, impact, fix) and the report is written so a developer could remediate from it), so a reader who has never seen the work can follow it without asking"
  - weight: !!int "4"
    description: "All required files included"
    preemerging: "Most of the required items are missing: the single report file with an entry for each finding"
    beginning: "Several required items are missing or will not open: the single report file with an entry for each finding"
    progressing: "All but one of the required items are present and open: the single report file with an entry for each finding"
    proficient: "Every required item is present and opens: the single report file with an entry for each finding"
  - weight: !!int "3"
    description: "Nothing extraneous"
    preemerging: "The submission is cluttered with unrelated material (a copy of the code without comments, unrelated notes, or duplicate drafts), or contains a secret or password"
    beginning: "Several unneeded items are included (a copy of the code without comments, unrelated notes, or duplicate drafts), or old and duplicate copies sit beside the final version"
    progressing: "One or two unneeded items are included (a copy of the code without comments, unrelated notes, or duplicate drafts), with no secrets"
    proficient: "Only what the assignment asks for is included: no a copy of the code without comments, unrelated notes, or duplicate drafts, no duplicates or old copies, and no secrets"
  - weight: !!int "4"
    description: "Organization"
    preemerging: "The report has no visible structure, so the grader must hunt for each part"
    beginning: "The report has some structure, but the order is illogical or formatting changes from section to section"
    progressing: "The report follows a sensible order with headings or folders, with a few inconsistencies"
    proficient: "The report follows the order the assignment lists, with clear headings or folders and consistent formatting throughout"
  - weight: !!int "4"
    description: "Naming"
    preemerging: "Names follow neither the names the assignment specifies (Finding numbers that match the code markers (for example, Finding 2 for marker 2)) nor a consistent convention, so the grader cannot tell what each item is"
    beginning: "Some names follow the names the assignment specifies (Finding numbers that match the code markers (for example, Finding 2 for marker 2)) or a consistent convention you chose, but many are generic (for example final2, untitled, or doc1)"
    progressing: "Most names follow the names the assignment specifies (Finding numbers that match the code markers (for example, Finding 2 for marker 2)) or a consistent convention you chose, with one or two unclear names"
    proficient: "Every name follows the names the assignment specifies (Finding numbers that match the code markers (for example, Finding 2 for marker 2)) or, where it specifies none, a reasonable convention you chose and applied consistently, and each name says what the item is"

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

In this assessment you play the role of a security reviewer. Below is a small Node/Express login-and-notes handler, in the same style as the [JWT/MVC example](../Activities/MVC) and the [databases activity](../Activities/Cloud5) you studied. It contains **several deliberately planted vulnerabilities**. Your job is to find them, classify them, and propose fixes -- exactly the skill you would apply reviewing a teammate's pull request.

### The Code Under Review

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

### What to Do

Write a **secure code-review report**. For **each** vulnerability you find, provide an entry with:

1. **Location** -- the line or numbered marker, and a one-line description of the flaw.
2. **Classification** -- the [OWASP Top 10](https://owasp.org/www-project-top-ten/) category and the [CWE](https://cwe.mitre.org/) identifier.
3. **Severity** -- low / medium / high / critical, with a one-sentence justification (a [CVSS](https://www.first.org/cvss/calculator/3.1)-style rationale is welcome).
4. **Impact** -- what an attacker could actually do, in terms of the CIA triad.
5. **Fix** -- a specific, root-cause remediation (show corrected code where helpful), and note any test or defense-in-depth measure that should accompany it.

Prioritize your report by severity (most serious first). There are more than three issues here; aim for thorough coverage, and do not pad your report with false positives -- accuracy counts as much as coverage.

## What to Turn In

Submit your report (Markdown or PDF) as directed. This assessment is graded with the rubric above; note that identification, correct classification, and correct fixes are weighted separately, so a finding you cannot classify or fix is worth partial, not full, credit -- just as in a real review.

Your submission has these parts:

1. One report file in Markdown or PDF, with your name on it, with one entry per finding, labeled to match the numbered markers in the code (for example, Finding 2 for marker 2).
2. Leave out a copy of the code without comments, unrelated notes, and duplicate drafts.

Name your report clearly.
