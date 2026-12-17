---
layout: assignment
permalink: /Assignments/Participation/SecurityQuiz
title: "CS375: Software Engineering - Software Security Knowledge Check"


info:
  coursenum: CS375
  points: 10
  goals:
    - To recall the CIA triad and classify what a given attack violates
    - To match common vulnerabilities to their OWASP Top 10 category and their defense
    - To distinguish authentication from authorization, hashing from encryption, and encoding from encryption
  rubric:
  - weight: !!int "10"
    description: "CIA triad (question 1)"
    preemerging: "The CIA triad is not named"
    beginning: "One or two properties are named, with no attack examples"
    progressing: "All three properties are named with an attack example for most of them"
    proficient: "Confidentiality, integrity, and availability are named, each with a concrete attack that violates it"
  - weight: !!int "10"
    description: "Injection (question 2)"
    preemerging: "The vulnerability is not identified"
    beginning: "The vulnerability is named as injection, but the OWASP category, CWE, or fix is missing"
    progressing: "Injection, its OWASP category and CWE, and parameterized queries as the fix are named"
    proficient: "Injection, its OWASP category and CWE, and parameterized queries as the fix are named, and you explain why rejecting apostrophes is a weaker defense"
  - weight: !!int "10"
    description: "Authentication vs. authorization (question 3)"
    preemerging: "Neither term is explained"
    beginning: "The terms are used but mixed up"
    progressing: "Authorization is identified as the control that should stop the request"
    proficient: "Authorization is identified, the two terms are distinguished, and you explain why being logged in is not enough"
  - weight: !!int "10"
    description: "JWT payloads (question 4)"
    preemerging: "Neither part (a) nor (b) is answered"
    beginning: "One part is answered, with a confused reason"
    progressing: "Both parts are answered, with one reason that is incomplete"
    proficient: "Part (a) explains that the signature prevents edits and part (b) explains why a readable payload must never hold a secret"
  - weight: !!int "10"
    description: "Hashing vs. encryption (question 5)"
    preemerging: "Neither use is matched to hashing or encryption"
    beginning: "One is matched correctly, without a reason"
    progressing: "Both are matched correctly with a reason"
    proficient: "Both are matched correctly with a reason, and you explain why an unsalted hash is still weak"
  - weight: !!int "10"
    description: "Secrets and supply chain (question 6)"
    preemerging: "Neither part (a) nor (b) is answered"
    beginning: "One part is answered"
    progressing: "Both parts are answered, with one incomplete"
    proficient: "Part (a) states the risk of a committed secret and the alternative, and part (b) defines supply-chain vulnerability and how dependency scanning in CI helps"
  - weight: !!int "8"
    description: "Threat modeling with STRIDE (question 7)"
    preemerging: "No STRIDE letter is addressed"
    beginning: "One letter is named without an example"
    progressing: "Two letters are named with the threat, with a general example"
    proficient: "Two letters are named with the threat and an example against the note-taking service from the MVC activity"
  - weight: !!int "6"
    description: "Submitted on time"
    preemerging: "The submission arrived after the deliverable closed (10 days past the due date, or in finals week), or never arrived, so it earns no credit"
    beginning: "The submission arrived 5 to 10 days after the due date, so the late penalty of 10% per day is at least 50%"
    progressing: "The submission arrived 1 to 4 days after the due date, so the late penalty of 10% per day applies"
    proficient: "The submission is time-stamped on or before the due date and time, with no late penalty"
  - weight: !!int "5"
    description: "Submission logistics"
    preemerging: "Nothing is in the place the course names for participation activities (the class notebook or as instructed), or the grader cannot open what was submitted"
    beginning: "Something was submitted, but it is in the wrong place or format, or several of these checks fail: the submission is where it was directed, opens, and is your own work"
    progressing: "Submitted in the place the course names for participation activities (the class notebook or as instructed) with at most one small slip in these checks: the submission is where it was directed, opens, and is your own work"
    proficient: "Submitted once, in the place the course names for participation activities (the class notebook or as instructed), and every check passes: the submission is where it was directed, opens, and is your own work"
  - weight: !!int "6"
    description: "Documentation"
    preemerging: "There is no written answers, so a reader cannot tell how to read, build, or run the work"
    beginning: "The written answers is present but thin, and parts are missing or hard to follow: each answer is a few complete sentences, labeled with its question number, and uses the course vocabulary"
    progressing: "The written answers covers most of what a reader needs (each answer is a few complete sentences, labeled with its question number, and uses the course vocabulary), with one or two gaps or unclear steps"
    proficient: "The written answers is complete and clear (each answer is a few complete sentences, labeled with its question number, and uses the course vocabulary), so a reader who has never seen the work can follow it without asking"
  - weight: !!int "4"
    description: "All required files included"
    preemerging: "Most of the required items are missing: answers to all 7 questions in one document or page"
    beginning: "Several required items are missing or will not open: answers to all 7 questions in one document or page"
    progressing: "All but one of the required items are present and open: answers to all 7 questions in one document or page"
    proficient: "Every required item is present and opens: answers to all 7 questions in one document or page"
  - weight: !!int "3"
    description: "Nothing extraneous"
    preemerging: "The submission is cluttered with unrelated material (copied question text beyond a label, pasted web pages, or duplicate copies), or contains a secret or password"
    beginning: "Several unneeded items are included (copied question text beyond a label, pasted web pages, or duplicate copies), or old and duplicate copies sit beside the final version"
    progressing: "One or two unneeded items are included (copied question text beyond a label, pasted web pages, or duplicate copies), with no secrets"
    proficient: "Only what the assignment asks for is included: no copied question text beyond a label, pasted web pages, or duplicate copies, no duplicates or old copies, and no secrets"
  - weight: !!int "4"
    description: "Organization"
    preemerging: "The the answers has no visible structure, so the grader must hunt for each part"
    beginning: "The the answers has some structure, but the order is illogical or formatting changes from section to section"
    progressing: "The the answers follows a sensible order with headings or folders, with a few inconsistencies"
    proficient: "The the answers follows the order the assignment lists, with clear headings or folders and consistent formatting throughout"
  - weight: !!int "4"
    description: "Naming"
    preemerging: "Names follow neither the names the assignment specifies (answers labeled 1 to 7) nor a consistent convention, so the grader cannot tell what each item is"
    beginning: "Some names follow the names the assignment specifies (answers labeled 1 to 7) or a consistent convention you chose, but many are generic (for example final2, untitled, or doc1)"
    progressing: "Most names follow the names the assignment specifies (answers labeled 1 to 7) or a consistent convention you chose, with one or two unclear names"
    proficient: "Every name follows the names the assignment specifies (answers labeled 1 to 7) or, where it specifies none, a reasonable convention you chose and applied consistently, and each name says what the item is"

tags:
  - participation
  - security

---

This is a short, low-stakes knowledge check on the [Secure Software Engineering activity](../../Activities/SoftwareSecurity), graded on a participation basis. Answer in a few sentences each; the goal is to confirm the shared vocabulary, not to trick you. You may use your notes and the linked references.

### Software Security Knowledge Check

1. **The CIA triad.** Name the three properties of the CIA triad. For each, give one concrete example of an attack that violates it.

2. **Injection.** A colleague writes `"SELECT * FROM Users WHERE name = '" + input + "'"`. What vulnerability class is this, which OWASP Top 10 category and CWE does it fall under, and what is the single most effective fix? Why is "reject any input containing an apostrophe" a weaker defense than that fix?

3. **Authentication vs. authorization.** A logged-in user sends a request to delete a note that belongs to a *different* user. Which of the two -- authentication or authorization -- should stop this, and why is it not enough that the user is logged in?

4. **JWT payloads.** A JWT payload is only Base64-encoded, so anyone holding the token can read it. (a) Why, then, can a user *not* simply edit the payload to impersonate someone else? (b) Why must you never place a password or secret inside a JWT payload?

5. **Hashing vs. encryption.** You must store user passwords and you must store a session value you will later need to read back. Which one calls for *hashing* and which for *encryption*, and why? Why is a bare `hash(password)` without a salt still weak?

6. **Secrets and supply chain.** (a) What is the risk of committing a `JWT_SECRET` or API key to a git repository, and what should you use instead? (b) In one sentence, what is a *supply-chain* vulnerability, and how does automated dependency scanning in CI help? (This course's own site fixed one -- the compromised `polyfill.io` dependency.)

7. **Threat modeling.** STRIDE stands for six threat categories. Pick any two letters, name the threat, and give an example of that threat against the note-taking service from the [MVC activity](../../Activities/MVC).

## What to Turn In

Submit your answers as directed for participation activities (in the class notebook or as instructed). Full credit is awarded for a good-faith, complete attempt.

Your submission has these parts:

1. One document with your name on it and your answers labeled 1 to 7.
2. Leave out copied question text beyond a label, pasted web pages, and duplicate copies.

Name your file clearly.
