---
layout: assignment
permalink: /Assignments/Participation/SecurityQuiz
title: "CS375: Software Engineering - Software Security Knowledge Check"


info:
  coursenum: CS375
  purpose: "Check that you can use the shared vocabulary of software security: the CIA triad, injection, access control, secrets and threat modeling."
  points: 10
  goals:
    - To recall the CIA triad and classify what a given attack violates
    - To match common vulnerabilities to their OWASP Top 10 category and their defense
    - To distinguish authentication from authorization, hashing from encryption, and encoding from encryption
  rubric:
  - weight: !!int "10"
    description: "CIA triad (question 1)"
    preemerging: "You do not name the CIA triad"
    beginning: "You name one or two properties and give no attack examples"
    progressing: "You name all three properties and give an attack example for most of them"
    proficient: "You name confidentiality, integrity, and availability, and give a concrete attack that violates each"
  - weight: !!int "10"
    description: "Injection (question 2)"
    preemerging: "You do not identify the vulnerability"
    beginning: "You name the vulnerability as injection, but you leave out the OWASP category, the CWE, or the fix"
    progressing: "You name injection, its OWASP category and CWE, and parameterized queries as the fix"
    proficient: "You name injection, its OWASP category and CWE, and parameterized queries as the fix, and you explain why rejecting apostrophes is a weaker defense"
  - weight: !!int "10"
    description: "Authentication vs. authorization (question 3)"
    preemerging: "You explain neither term"
    beginning: "You use both terms but mix them up"
    progressing: "You identify authorization as the control that should stop the request"
    proficient: "You identify authorization, distinguish it from authentication, and explain why being logged in is not enough"
  - weight: !!int "10"
    description: "JWT payloads (question 4)"
    preemerging: "You answer neither part (a) nor part (b)"
    beginning: "You answer one part, with a confused reason"
    progressing: "You answer both parts, and one reason is incomplete"
    proficient: "In part (a) you explain that the signature prevents edits, and in part (b) you explain why a readable payload must never hold a secret"
  - weight: !!int "10"
    description: "Hashing vs. encryption (question 5)"
    preemerging: "You match neither use to hashing or encryption"
    beginning: "You match one use correctly and give no reason"
    progressing: "You match both uses correctly and give a reason for each"
    proficient: "You match both uses correctly, give a reason for each, and explain why an unsalted hash is still weak"
  - weight: !!int "10"
    description: "Secrets and supply chain (question 6)"
    preemerging: "You answer neither part (a) nor part (b)"
    beginning: "You answer one part"
    progressing: "You answer both parts, and one answer is incomplete"
    proficient: "In part (a) you state the risk of a committed secret and the alternative, and in part (b) you define a supply-chain vulnerability and say how dependency scanning in CI helps"
  - weight: !!int "8"
    description: "Threat modeling with STRIDE (question 7)"
    preemerging: "You address no STRIDE letter"
    beginning: "You name one letter and give no example"
    progressing: "You name two letters with their threats and give a general example"
    proficient: "You name two letters with their threats and give an example against the note-taking service from the MVC activity"
  - weight: !!int "6"
    description: "Submitted on time"
    preemerging: "The submission arrived after the deliverable closed (10 days past the due date, or in finals week), or never arrived, so it earns no credit"
    beginning: "The submission arrived 5 to 10 days after the due date, so the late penalty of 10% per day is at least 50%"
    progressing: "The submission arrived 1 to 4 days after the due date, so the late penalty of 10% per day applies"
    proficient: "The submission is time-stamped on or before the due date and time, with no late penalty"
  - weight: !!int "5"
    description: "Submission logistics"
    preemerging: "Nothing is in the place the course names for participation activities (the class notebook or as instructed), or the grader cannot open what was submitted"
    beginning: "You submitted something, but it is in the wrong place or format, or several of these checks fail: the submission is where it was directed, opens, and is your own work"
    progressing: "You submitted in the place the course names for participation activities (the class notebook or as instructed), with at most one small slip in these checks: the submission is where it was directed, opens, and is your own work"
    proficient: "You submitted once, in the place the course names for participation activities (the class notebook or as instructed), and every check passes: the submission is where it was directed, opens, and is your own work"
  - weight: !!int "6"
    description: "Documentation"
    preemerging: "You wrote no written answers, so a reader cannot follow your work"
    beginning: "Your written answers exist, but several parts of this standard are missing or unclear: each answer is a few complete sentences, labeled with its question number, and uses the course vocabulary"
    progressing: "Your written answers meet most of this standard, with one or two gaps or unclear steps: each answer is a few complete sentences, labeled with its question number, and uses the course vocabulary"
    proficient: "Your written answers meet all of this standard, so a reader who has never seen the work can follow it without asking you: each answer is a few complete sentences, labeled with its question number, and uses the course vocabulary"
  - weight: !!int "4"
    description: "All required files included"
    preemerging: "You are missing most of the required items: answers to all 7 questions in one document or page"
    beginning: "You are missing several required items, or they will not open: answers to all 7 questions in one document or page"
    progressing: "You included all but one required item, and each one opens: answers to all 7 questions in one document or page"
    proficient: "You included every required item, and each one opens: answers to all 7 questions in one document or page"
  - weight: !!int "3"
    description: "Nothing extraneous"
    preemerging: "Your submission is cluttered with unrelated material (copied question text beyond a label, pasted web pages, or duplicate copies), or it contains a secret or password"
    beginning: "Your submission includes several unneeded items (copied question text beyond a label, pasted web pages, or duplicate copies), or old and duplicate copies sit beside the final version"
    progressing: "Your submission includes one or two unneeded items (copied question text beyond a label, pasted web pages, or duplicate copies), and no secrets"
    proficient: "Your submission includes only what the assignment asks for. It has none of these: copied question text beyond a label, pasted web pages, or duplicate copies. It has no duplicates or old copies and no secrets."
  - weight: !!int "4"
    description: "Organization"
    preemerging: "Your answers have no visible structure, so the grader must hunt for each part"
    beginning: "Your answers have some structure, but the order is illogical or the formatting changes from section to section"
    progressing: "Your answers follow a sensible order with headings or folders, with a few inconsistencies"
    proficient: "Your answers follow the order the assignment lists, with clear headings or folders and consistent formatting throughout"
  - weight: !!int "4"
    description: "Naming"
    preemerging: "Your names follow neither the names the assignment specifies (answers labeled 1 to 7) nor a consistent convention, so the grader cannot tell what each item is"
    beginning: "Some of your names follow the names the assignment specifies (answers labeled 1 to 7) or a consistent convention you chose, but many are generic (for example final2, untitled, or doc1)"
    progressing: "Most of your names follow the names the assignment specifies (answers labeled 1 to 7) or a consistent convention you chose, with one or two unclear names"
    proficient: "Every name follows the names the assignment specifies (answers labeled 1 to 7) or, where the assignment specifies none, a reasonable convention you chose and applied consistently, and each name says what the item is"

tags:
  - participation
  - security

---

## What to Do

This is a short, low-stakes knowledge check on the [Secure Software Engineering deck](../../Activities/SoftwareSecurity). It is graded on participation. Answer each question in a few sentences. The goal is to check that we share the vocabulary. You may use your notes and the linked references.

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

## Self-Check

- Are your answers labeled 1 to 7?
- Did you answer every part of each question (for example, 4a and 4b)?
