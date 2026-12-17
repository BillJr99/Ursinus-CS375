---
layout: assignment
permalink: /Assignments/PeerReview
title: "CS375: Software Engineering - Peer Review Survey"


info:
  coursenum: CS375
  points: 10
  goals:
    - To objectively evaluate the performance of your peers to facilitate their professional development
    - To receive feedback from your peers
  rubric:
  - weight: !!int "12"
    description: "One form for each peer and one for yourself"
    preemerging: "No forms are submitted, so the grade is 0 whatever feedback you received"
    beginning: "Forms are missing for several group members, or yourself"
    progressing: "A form is submitted for every peer, but your self-review is missing (or the reverse)"
    proficient: "One complete form is submitted for every peer and one for yourself, all submitted together"
  - weight: !!int "4"
    description: "Names of reviewer and person evaluated (questions 1 and 2)"
    preemerging: "Neither name is given on the forms"
    beginning: "Names are missing on several forms"
    progressing: "Both names appear on nearly every form"
    proficient: "Both your name and the evaluated person's name appear on every form"
  - weight: !!int "5"
    description: "Efficiency rating, 1 to 5 (question 3)"
    preemerging: "No efficiency rating is given"
    beginning: "Ratings are given on some forms only, or outside the 1 to 5 range"
    progressing: "Every form has a rating from 1 to 5, with no reason"
    proficient: "Every form has a rating from 1 to 5, and the ratings are consistent with the comments elsewhere on the form"
  - weight: !!int "5"
    description: "Engagement rating, 1 to 10 (question 4)"
    preemerging: "No engagement rating is given"
    beginning: "Ratings are given on some forms only, or outside the 1 to 10 range"
    progressing: "Every form has a rating from 1 to 10, with no reason"
    proficient: "Every form has a rating from 1 to 10 covering the whole semester, consistent with the comments on the form"
  - weight: !!int "5"
    description: "Would you hire this person (question 5)"
    preemerging: "The hiring question is not answered"
    beginning: "Answered on some forms only"
    progressing: "Answered yes or no on every form, with no reason"
    proficient: "Answered on every form with a short reason tied to the work you saw"
  - weight: !!int "10"
    description: "Three things done well (question 6)"
    preemerging: "No strengths are listed"
    beginning: "One strength is listed, or the strengths are vague (for example, good teammate)"
    progressing: "Three strengths are listed on most forms, some of them vague"
    proficient: "Three specific strengths are listed on every form, each tied to something the person actually did"
  - weight: !!int "10"
    description: "Three areas to improve (question 7)"
    preemerging: "No areas to improve are listed"
    beginning: "One area is listed, or the areas are vague"
    progressing: "Three areas are listed on most forms, some of them vague"
    proficient: "Three specific, actionable areas to improve are listed on every form, each with something the person could do differently"
  - weight: !!int "15"
    description: "Point allocation (question 8)"
    preemerging: "No points are allocated"
    beginning: "Points are allocated, but the total is not 100 times (n minus 1)"
    progressing: "The total is 100 times (n minus 1) across all forms, but every peer got the same score with no sign of comparison"
    proficient: "The points across all forms add up to exactly 100 times (n minus 1), and the scores differ where the evaluation says contributions differed"
  - weight: !!int "5"
    description: "Professional, constructive tone"
    preemerging: "Comments are dismissive, personal, or unusable"
    beginning: "Comments are blunt or vague enough that the person could not act on them"
    progressing: "Comments are respectful, with one or two phrasings that are not constructive"
    proficient: "Comments are respectful, specific, and written so the peer can use them for professional development"
  - weight: !!int "6"
    description: "Submitted on time"
    preemerging: "The submission arrived after the deliverable closed (10 days past the due date, or in finals week), or never arrived, so it earns no credit"
    beginning: "The submission arrived 5 to 10 days after the due date, so the late penalty of 10% per day is at least 50%"
    progressing: "The submission arrived 1 to 4 days after the due date, so the late penalty of 10% per day applies"
    proficient: "The submission is time-stamped on or before the due date and time, with no late penalty"
  - weight: !!int "5"
    description: "Submission logistics"
    preemerging: "Nothing is in the place the course names for the peer review, or the grader cannot open what was submitted"
    beginning: "Something was submitted, but it is in the wrong place or format, or several of these checks fail: all forms are submitted together, at once, with every form attached to the right person"
    progressing: "Submitted in the place the course names for the peer review with at most one small slip in these checks: all forms are submitted together, at once, with every form attached to the right person"
    proficient: "Submitted once, in the place the course names for the peer review, and every check passes: all forms are submitted together, at once, with every form attached to the right person"
  - weight: !!int "5"
    description: "Documentation"
    preemerging: "There is no written answers, so a reader cannot tell how to read, build, or run the work"
    beginning: "The written answers is present but thin, and parts are missing or hard to follow: answers to questions 6 and 7 are complete sentences, and each rating states the scale (for example, 4 of 5)"
    progressing: "The written answers covers most of what a reader needs (answers to questions 6 and 7 are complete sentences, and each rating states the scale (for example, 4 of 5)), with one or two gaps or unclear steps"
    proficient: "The written answers is complete and clear (answers to questions 6 and 7 are complete sentences, and each rating states the scale (for example, 4 of 5)), so a reader who has never seen the work can follow it without asking"
  - weight: !!int "4"
    description: "All required files included"
    preemerging: "Most of the required items are missing: one form per group member plus one for yourself"
    beginning: "Several required items are missing or will not open: one form per group member plus one for yourself"
    progressing: "All but one of the required items are present and open: one form per group member plus one for yourself"
    proficient: "Every required item is present and opens: one form per group member plus one for yourself"
  - weight: !!int "3"
    description: "Nothing extraneous"
    preemerging: "The submission is cluttered with unrelated material (forms for people outside your group, duplicate or draft copies of a form), or contains a secret or password"
    beginning: "Several unneeded items are included (forms for people outside your group, duplicate or draft copies of a form), or old and duplicate copies sit beside the final version"
    progressing: "One or two unneeded items are included (forms for people outside your group, duplicate or draft copies of a form), with no secrets"
    proficient: "Only what the assignment asks for is included: no forms for people outside your group, duplicate or draft copies of a form, no duplicates or old copies, and no secrets"
  - weight: !!int "3"
    description: "Organization"
    preemerging: "The the set of forms has no visible structure, so the grader must hunt for each part"
    beginning: "The the set of forms has some structure, but the order is illogical or formatting changes from section to section"
    progressing: "The the set of forms follows a sensible order with headings or folders, with a few inconsistencies"
    proficient: "The the set of forms follows the order the assignment lists, with clear headings or folders and consistent formatting throughout"
  - weight: !!int "3"
    description: "Naming"
    preemerging: "Names follow neither the names the assignment specifies (each form tied to the person it evaluates) nor a consistent convention, so the grader cannot tell what each item is"
    beginning: "Some names follow the names the assignment specifies (each form tied to the person it evaluates) or a consistent convention you chose, but many are generic (for example final2, untitled, or doc1)"
    progressing: "Most names follow the names the assignment specifies (each form tied to the person it evaluates) or a consistent convention you chose, with one or two unclear names"
    proficient: "Every name follows the names the assignment specifies (each form tied to the person it evaluates) or, where it specifies none, a reasonable convention you chose and applied consistently, and each name says what the item is"

tags:
  - peerreview

---

### What to Do

Complete this review form for each of your peers, and one for yourself, and submit them together.  You should submit several copies of this form, one for each person.

Your grade for this assignment will be based in part upon the evaluation you received from your peers.  However, failing to submit this assignment in its entirety will result in a grade of 0 for this assignment, regardless of the peer feedback received for you.

#### Peer Review Survey

1. What is your name?
2. What is the name of the person you are evaluating?
3. On a scale of 1 (poor) to 5 (excellent), please evaluate the efficiency with which your partner completed assigned tasks
4. On a scale of 1 (very little) to 10 (very high), please evaluate the level of engagement of your partner throughout the entire semester.
5. If you were in a management position, would you hire your partner to work with you on a software project?
6. List three things your partner did well this year.
7. List three areas in which your partner could improve.
8. Suppose there were `n` people in your group, and you could give out a total of `100*(n-1)` points as a final grade.  How many points would this partner receive?  Note that the total number of points you give across all these forms should add up to `100*(n-1)`, so it is impossible to give everyone 100 points!  For example, a group of 4 could allocate scores to a sum total of 300 points.

## What to Turn In

Submit all of your forms together, in one Canvas submission, at the same time. A missing form means a grade of 0 for the assignment.

1. Complete one Peer Review Survey for each member of your group, and one for yourself.
2. Put the name of the person you are evaluating at the top of each form, so every form is tied to the right person.
3. Check that the points you give across all forms add up to `100*(n-1)`.
4. Leave out drafts, duplicate copies of a form, and forms for people outside your group.

Name your files clearly and use the same convention throughout, so the grader can tell which form belongs to whom.
