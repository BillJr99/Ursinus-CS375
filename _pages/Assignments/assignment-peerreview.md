---
layout: assignment
permalink: /Assignments/PeerReview
title: "CS375: Software Engineering - Peer Review Survey"


info:
  coursenum: CS375
  points: 10
  purpose: "Evaluate your teammates fairly and specifically, so that each of them gets feedback they can use to grow as a professional, and receive the same from them."
  goals:
    - To objectively evaluate the performance of your peers to facilitate their professional development
    - To receive feedback from your peers
  rubric:
  - weight: !!int "12"
    description: "One form for each peer and one for yourself"
    preemerging: "You submit no forms, so the grade is 0 whatever feedback you received"
    beginning: "You leave out forms for several group members, or for yourself"
    progressing: "You submit a form for every peer but leave out your self-review (or the reverse)"
    proficient: "You submit one complete form for every peer and one for yourself, all together"
  - weight: !!int "4"
    description: "Names of reviewer and person evaluated (questions 1 and 2)"
    preemerging: "You give neither name on the forms"
    beginning: "You leave names off several forms"
    progressing: "You give both names on nearly every form"
    proficient: "You give both your name and the evaluated person's name on every form"
  - weight: !!int "5"
    description: "Efficiency rating, 1 to 5 (question 3)"
    preemerging: "You give no efficiency rating"
    beginning: "You give ratings on some forms only, or outside the 1 to 5 range"
    progressing: "You give a rating from 1 to 5 on every form, with no reason"
    proficient: "You give a rating from 1 to 5 on every form, and each rating is consistent with your comments elsewhere on the form"
  - weight: !!int "5"
    description: "Engagement rating, 1 to 10 (question 4)"
    preemerging: "You give no engagement rating"
    beginning: "You give ratings on some forms only, or outside the 1 to 10 range"
    progressing: "You give a rating from 1 to 10 on every form, with no reason"
    proficient: "On every form, you give a rating from 1 to 10 that covers the whole semester and is consistent with your comments on the form"
  - weight: !!int "5"
    description: "Would you hire this person (question 5)"
    preemerging: "You do not answer the hiring question"
    beginning: "You answer it on some forms only"
    progressing: "You answer yes or no on every form, with no reason"
    proficient: "You answer on every form with a short reason tied to the work you saw"
  - weight: !!int "10"
    description: "Three things done well (question 6)"
    preemerging: "You list no strengths"
    beginning: "You list one strength, or your strengths are vague (for example, good teammate)"
    progressing: "You list three strengths on most forms, and some are vague"
    proficient: "You list three specific strengths on every form, each tied to something the person did"
  - weight: !!int "10"
    description: "Three areas to improve (question 7)"
    preemerging: "You list no areas to improve"
    beginning: "You list one area, or your areas are vague"
    progressing: "You list three areas on most forms, and some are vague"
    proficient: "You list three specific, actionable areas to improve on every form, each with something the person could do differently"
  - weight: !!int "15"
    description: "Point allocation (question 8)"
    preemerging: "You allocate no points"
    beginning: "You allocate points, but the total is not 100 times (n minus 1)"
    progressing: "Your total is 100 times (n minus 1) across all forms, but every peer gets the same score with no sign of comparison"
    proficient: "Your points across all forms add up to exactly 100 times (n minus 1), and your scores differ where your evaluation says contributions differed"
  - weight: !!int "5"
    description: "Professional, constructive tone"
    preemerging: "Your comments are dismissive, personal, or unusable"
    beginning: "Your comments are blunt or vague enough that the person could not act on them"
    progressing: "Your comments are respectful, with one or two phrasings that are not constructive"
    proficient: "Your comments are respectful and specific, and your peer can use them for professional development"
  - weight: !!int "6"
    description: "Submitted on time"
    preemerging: "The submission arrived after the deliverable closed (10 days past the due date, or in finals week), or never arrived, so it earns no credit"
    beginning: "The submission arrived 5 to 10 days after the due date, so the late penalty of 10% per day is at least 50%"
    progressing: "The submission arrived 1 to 4 days after the due date, so the late penalty of 10% per day applies"
    proficient: "The submission is time-stamped on or before the due date and time, with no late penalty"
  - weight: !!int "5"
    description: "Submission logistics"
    preemerging: "Nothing is in the place the course names for the peer review, or the grader cannot open what was submitted"
    beginning: "You submitted something, but it is in the wrong place or format, or several of these checks fail: all forms are submitted together, at once, with every form attached to the right person"
    progressing: "You submitted in the place the course names for the peer review, with at most one small slip in these checks: all forms are submitted together, at once, with every form attached to the right person"
    proficient: "You submitted once, in the place the course names for the peer review, and every check passes: all forms are submitted together, at once, with every form attached to the right person"
  - weight: !!int "5"
    description: "Documentation"
    preemerging: "You wrote no written answers, so a reader cannot follow your work"
    beginning: "Your written answers exist, but several parts of this standard are missing or unclear: answers to questions 6 and 7 are complete sentences, and each rating states the scale (for example, 4 of 5)"
    progressing: "Your written answers meet most of this standard, with one or two gaps or unclear steps: answers to questions 6 and 7 are complete sentences, and each rating states the scale (for example, 4 of 5)"
    proficient: "Your written answers meet all of this standard, so a reader who has never seen the work can follow it without asking you: answers to questions 6 and 7 are complete sentences, and each rating states the scale (for example, 4 of 5)"
  - weight: !!int "4"
    description: "All required files included"
    preemerging: "You are missing most of the required items: one form per group member plus one for yourself"
    beginning: "You are missing several required items, or they will not open: one form per group member plus one for yourself"
    progressing: "You included all but one required item, and each one opens: one form per group member plus one for yourself"
    proficient: "You included every required item, and each one opens: one form per group member plus one for yourself"
  - weight: !!int "3"
    description: "Nothing extraneous"
    preemerging: "Your submission is cluttered with unrelated material (forms for people outside your group, duplicate or draft copies of a form), or it contains a secret or password"
    beginning: "Your submission includes several unneeded items (forms for people outside your group, duplicate or draft copies of a form), or old and duplicate copies sit beside the final version"
    progressing: "Your submission includes one or two unneeded items (forms for people outside your group, duplicate or draft copies of a form), and no secrets"
    proficient: "Your submission includes only what the assignment asks for. It has none of these: forms for people outside your group, duplicate or draft copies of a form. It has no duplicates or old copies and no secrets."
  - weight: !!int "3"
    description: "Organization"
    preemerging: "Your set of forms has no visible structure, so the grader must hunt for each part"
    beginning: "Your set of forms has some structure, but the order is illogical or the formatting changes from section to section"
    progressing: "Your set of forms follows a sensible order with headings or folders, with a few inconsistencies"
    proficient: "Your set of forms follows the order the assignment lists, with clear headings or folders and consistent formatting throughout"
  - weight: !!int "3"
    description: "Naming"
    preemerging: "Your names follow neither the names the assignment specifies (each form tied to the person it evaluates) nor a consistent convention, so the grader cannot tell what each item is"
    beginning: "Some of your names follow the names the assignment specifies (each form tied to the person it evaluates) or a consistent convention you chose, but many are generic (for example final2, untitled, or doc1)"
    progressing: "Most of your names follow the names the assignment specifies (each form tied to the person it evaluates) or a consistent convention you chose, with one or two unclear names"
    proficient: "Every name follows the names the assignment specifies (each form tied to the person it evaluates) or, where the assignment specifies none, a reasonable convention you chose and applied consistently, and each name says what the item is"

tags:
  - peerreview

---

## What to Do

Fill out the survey below once for each teammate, and once for yourself. Then submit all the forms together. A missing form earns a 0 for the whole assignment, whatever feedback your peers gave you. Part of your grade also comes from the reviews your peers write about you.

1. Write your own name and the name of the person you are evaluating (questions 1 and 2).
2. Rate efficiency from 1 (poor) to 5 (excellent) and engagement from 1 (very little) to 10 (very high) (questions 3 and 4). Base engagement on the whole semester.
3. Say whether you would hire this person for a software project, and why (question 5).
4. List three things they did well and three things they could improve (questions 6 and 7). Make each one specific, such as "wrote clear tests for the login code," and not "good teammate."
5. Split the points (question 8). With `n` people in your group, you give out `100*(n-1)` points in total across all the forms, so you cannot give everyone 100. A group of 4 gives out 300 points. Give more points to people who contributed more.

## Peer Review Survey

1. What is your name?
2. What is the name of the person you are evaluating?
3. On a scale of 1 (poor) to 5 (excellent), please evaluate the efficiency with which your partner completed assigned tasks.
4. On a scale of 1 (very little) to 10 (very high), please evaluate the level of engagement of your partner throughout the entire semester.
5. If you were in a management position, would you hire your partner to work with you on a software project?
6. List three things your partner did well this year.
7. List three areas in which your partner could improve.
8. Suppose there were `n` people in your group, and you could give out a total of `100*(n-1)` points as a final grade. How many points would this partner receive?

## What to Turn In

Submit all of your forms together, in one Canvas submission, at the same time. A missing form means a grade of 0 for the assignment.

1. Complete one Peer Review Survey for each member of your group, and one for yourself.
2. Put the name of the person you are evaluating at the top of each form, so every form is tied to the right person.
3. Check that the points you give across all forms add up to `100*(n-1)`.
4. Leave out drafts, duplicate copies of a form, and forms for people outside your group.

Name your files clearly and use the same convention throughout, so the grader can tell which form belongs to whom.

## Self-Check

- Is there one form for each teammate and one for you?
- Do the points across all forms add up to `100*(n-1)`?
- Does every strength and every area to improve name something the person did or could do?
- Is every comment something you would say to a coworker?
