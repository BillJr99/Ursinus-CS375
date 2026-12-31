---
layout: assignment
permalink: /Project/Design
title: "CS375: Software Engineering - Objects/API Summary Report"


info:
  coursenum: CS375
  purpose: "Describe the objects and APIs of your system precisely enough that a teammate could build and test each part from your description alone."
  points: 100
  goals:
    - To prepare an Objects/API Summary that incorporates all collected software requirements in abstracted and independent software modules

  first_draft:
    description: "A short first draft, scored 1 to 3 in each category. Submit it by its due date and use the feedback in your final draft."
    rubric:
      - description: "Requirements cross-reference"
        one: "You show few requirements in the design"
        two: "You show most requirements, but some components do not name their requirement keys"
        three: "You map every requirement to a component, and every component names its requirement keys"
      - description: "Components and separation of concerns"
        one: "You identify no components or services"
        two: "You list components, but several do many unrelated jobs"
        three: "You give each component one job and keep the components loosely coupled"
      - description: "Data schema and endpoints"
        one: "You give no schema and no endpoint table"
        two: "You give a partial schema or a partial endpoint table"
        three: "You draft a schema and an endpoint table (or a class and method table)"
      - description: "Use case traces"
        one: "You give no use case traces"
        two: "You trace some requirements"
        three: "You trace every requirement you have drafted so far through the components"
      - description: "Submitted on time"
        one: "Submitted more than 4 days after the due date, or not at all"
        two: "Submitted 1 to 4 days after the due date"
        three: "Submitted on or before the due date"
      - description: "Documentation"
        one: "You wrote no document with UML diagrams and pre- and post-conditions, or a reader cannot follow it"
        two: "Your document with UML diagrams and pre- and post-conditions exists but has gaps a reader would trip on"
        three: "Your document with UML diagrams and pre- and post-conditions is complete and clear enough for a reader to follow it without help"
      - description: "Files and organization"
        one: "You are missing most of the required items (the draft design, diagrams, and schema), or your layout is hard to follow"
        two: "You included most items (the draft design, diagrams, and schema), with some clutter (build output or unrelated files) or an unclear layout"
        three: "You included every item (the draft design, diagrams, and schema), in a clear order, with nothing extraneous (build output or unrelated files)"
  rubric:
  - weight: !!int "4"
    description: "Summary of project goals and requirements"
    preemerging: "You give no summary of the project goals or requirements"
    beginning: "Your summary does not match your requirements report"
    progressing: "You summarize the goals and requirements from your prior report, with minor omissions"
    proficient: "You summarize the goals and the numbered requirements from your prior report accurately, as the starting point for the design"
  - weight: !!int "6"
    description: "Design for each requirement"
    preemerging: "You give no design for any requirement"
    beginning: "You design fewer than half of the requirements"
    progressing: "You assign each requirement a microservice or design pattern, but some designs are not modular"
    proficient: "You assign each requirement a named microservice or design pattern that is modular, abstract, and isolated"
  - weight: !!int "6"
    description: "Requirements cross-reference"
    preemerging: "You leave several requirements out of the Objects/API Summary"
    beginning: "You include most requirements, but some components name no key"
    progressing: "You place every requirement next to at least one component, and one or two components name no key"
    proficient: "You place every requirement key next to at least one class, method, or endpoint, and every component names a requirement"
  - weight: !!int "6"
    description: "UML diagrams"
    preemerging: "You include no UML diagrams"
    beginning: "You draw UML for some components, or your diagrams are unreadable"
    progressing: "You draw UML for most components and list their methods"
    proficient: "You draw a readable UML diagram for each class or service and list each method with its signature"
  - weight: !!int "7"
    description: "Pre- and post-conditions"
    preemerging: "You list no conditions for your methods"
    beginning: "You list conditions for a few methods"
    progressing: "You list pre- and post-conditions for most methods"
    proficient: "You list pre- and post-conditions for each method or microservice, written so they can become unit and acceptance tests"
  - weight: !!int "6"
    description: "Separation of concerns"
    preemerging: "Your design does not separate concerns into components"
    beginning: "You separate concerns into components, but several components do many unrelated jobs"
    progressing: "You group concerns into a few loosely coupled components, with one component overloaded"
    proficient: "You give each component one job, group a minimal set of concerns into a few loosely coupled components, and assign no component an unrelated cluster of requirements"
  - weight: !!int "5"
    description: "Data schema"
    preemerging: "Your data model does not support your design"
    beginning: "Your data model supports your design only after a major revision"
    progressing: "Your data model supports your design, with a few minor gaps"
    proficient: "You give a schema for each database or cloud data store, and your data model fits your design"
  - weight: !!int "3"
    description: "Default values live in the model or controller"
    preemerging: "You take defaults such as createDate or record IDs from the view or form"
    beginning: "You set some defaults in the schema, but take others from the view"
    progressing: "You set defaults in the model or controller, but your document does not identify them"
    proficient: "You identify every field the user does not choose (timestamps, IDs, owner, status), name the layer that supplies it, and supply it in the schema or controller, never the view"
  - weight: !!int "5"
    description: "API endpoint or method summary"
    preemerging: "You give no endpoint or method table"
    beginning: "You tabulate some endpoints and leave out columns"
    progressing: "You list every endpoint, but leave some columns (auth, request, response, requirement) blank"
    proficient: "You cover every endpoint (or every public class and method) with its method, path, auth, request, response, and requirement keys"
  - weight: !!int "3"
    description: "Sensitive routes name their guard"
    preemerging: "You do not mention authentication for any route"
    beginning: "You mark some routes Auth Required without naming a guard"
    progressing: "You name the middleware or check for most sensitive routes"
    proficient: "You name the middleware or check that enforces every route you mark Auth Required"
  - weight: !!int "7"
    description: "Use case traces"
    preemerging: "You do not trace your use cases or user stories through the components"
    beginning: "You trace some of them through the components, but not enough to check whether each is designed and isolated"
    progressing: "You trace most of them through the components"
    proficient: "You give each requirement a flowchart or a route-to-controller-to-model trace through the components, small and isolated"
  - weight: !!int "4"
    description: "Accessible UI color palette"
    preemerging: "You specify no palette"
    beginning: "You name a palette without hex codes or without the 60-30-10 allocation"
    progressing: "You give a palette with hex codes under the 60-30-10 rule, but you do not compute the contrast ratio"
    proficient: "You give a palette with hex codes under the 60-30-10 rule, compute a body text contrast of at least 4.5:1 (WCAG AA), and convey no meaning by color alone"
  - weight: !!int "10"
    description: "Revision from the first draft"
    preemerging: "No sign that the first-draft feedback was read, and the revision does not mention it."
    beginning: "The feedback is mentioned, but the revision changes little."
    progressing: "The revision changes things in response to the feedback, and a short note says what changed and why."
    proficient: "The revision responds to the feedback throughout, and a short reflection says what changed, what did not, and why."
  - weight: !!int "5"
    description: "Submitted on time"
    preemerging: "The group's submission arrived after the deliverable closed (10 days past the due date, or in finals week), or never arrived, so it earns no credit"
    beginning: "The group's submission arrived 5 to 10 days after the due date, so the late penalty of 10% per day is at least 50%"
    progressing: "The group's submission arrived 1 to 4 days after the due date, so the late penalty of 10% per day applies"
    proficient: "The group's submission is time-stamped on or before the due date and time, with no late penalty"
  - weight: !!int "4"
    description: "Submission logistics"
    preemerging: "Nothing is in the place the schedule names, with the link to your project website, or the grader cannot open what was submitted"
    beginning: "You submitted something, but it is in the wrong place or format, or several of these checks fail: the design is posted to the website, the link opens, the repository is shared with every member, and you note that the design review checklist was done"
    progressing: "You submitted in the place the schedule names, with the link to your project website, with at most one small slip in these checks: the design is posted to the website, the link opens, the repository is shared with every member, and you note that the design review checklist was done"
    proficient: "You submitted once, in the place the schedule names, with the link to your project website, and every check passes: the design is posted to the website, the link opens, the repository is shared with every member, and you note that the design review checklist was done"
  - weight: !!int "5"
    description: "Documentation"
    preemerging: "You wrote no document, so a reader cannot follow your work"
    beginning: "Your document exists, but several parts of this standard are missing or unclear: each diagram has a caption, abbreviations are defined, and the checklist review is noted so a new developer could use it"
    progressing: "Your document meets most of this standard, with one or two gaps or unclear steps: each diagram has a caption, abbreviations are defined, and the checklist review is noted so a new developer could use it"
    proficient: "Your document meets all of this standard, so a reader who has never seen the work can follow it without asking you: each diagram has a caption, abbreviations are defined, and the checklist review is noted so a new developer could use it"
  - weight: !!int "4"
    description: "All required files included"
    preemerging: "You are missing most of the required items: the design document, the UML diagrams, the schema, the endpoint table, the traces, and the website page"
    beginning: "You are missing several required items, or they will not open: the design document, the UML diagrams, the schema, the endpoint table, the traces, and the website page"
    progressing: "You included all but one required item, and each one opens: the design document, the UML diagrams, the schema, the endpoint table, the traces, and the website page"
    proficient: "You included every required item, and each one opens: the design document, the UML diagrams, the schema, the endpoint table, the traces, and the website page"
  - weight: !!int "3"
    description: "Nothing extraneous"
    preemerging: "Your submission is cluttered with unrelated material (drafts and old versions beside the final, build output, or unrelated files), or it contains a secret or password"
    beginning: "Your submission includes several unneeded items (drafts and old versions beside the final, build output, or unrelated files), or old and duplicate copies sit beside the final version"
    progressing: "Your submission includes one or two unneeded items (drafts and old versions beside the final, build output, or unrelated files), and no secrets"
    proficient: "Your submission includes only what the assignment asks for. It has none of these: drafts and old versions beside the final, build output, or unrelated files. It has no duplicates or old copies and no secrets."
  - weight: !!int "4"
    description: "Organization"
    preemerging: "Your document has no visible structure, so the grader must hunt for each part"
    beginning: "Your document has some structure, but the order is illogical or the formatting changes from section to section"
    progressing: "Your document follows a sensible order with headings or folders, with a few inconsistencies"
    proficient: "Your document follows the order the assignment lists, with clear headings or folders and consistent formatting throughout"
  - weight: !!int "3"
    description: "Naming"
    preemerging: "Your names follow neither the names the assignment specifies (requirement keys such as R1 and R2 that match across the UML, endpoints, and schema) nor a consistent convention, so the grader cannot tell what each item is"
    beginning: "Some of your names follow the names the assignment specifies (requirement keys such as R1 and R2 that match across the UML, endpoints, and schema) or a consistent convention you chose, but many are generic (for example final2, untitled, or doc1)"
    progressing: "Most of your names follow the names the assignment specifies (requirement keys such as R1 and R2 that match across the UML, endpoints, and schema) or a consistent convention you chose, with one or two unclear names"
    proficient: "Every name follows the names the assignment specifies (requirement keys such as R1 and R2 that match across the UML, endpoints, and schema) or, where the assignment specifies none, a reasonable convention you chose and applied consistently, and each name says what the item is"
  readings:
    - rlink: "../files/exampledocs/NLiVE_Design.pdf"
      rtitle: "Example design document"
    - rlink: "https://dbdiagram.io/home"
      rtitle: "DB Diagram for Schema Generation"

tags:
  - project
  
---
## Cybersecurity project rubric

If you are doing a cybersecurity project, use these criteria in place of the standard final rubric below. See [project choice, repository access and scoring](./Requirements#cybersecurity-projects) for the three program outcomes and how to earn partial credit. All other projects use the standard rubric. A private documentation index shared with the instructor counts as your project website.

| Criterion | Points | What to show |
| --- | ---: | --- |
| Safeguards and evidence | 40 | Trace a synthetic record through the design. Mark where a safeguard acts and how the system reports failure. |
| Policies and response | 30 | Show which role can authorize an exception, what gets recorded and how ordinary service resumes. |
| People and rights | 30 | Compare two design options. Explain how mistakes, workload or unequal access affect the choice and what information you avoid collecting. |

## What to Do

The Objects/API Summary (formerly called the Design Report) is the second of the four graded project documents (Requirements, Objects/API Summary, Test Plan, and User Manual).  It is a catalog of the *things* your system is made of -- the classes/objects, the API endpoints or microservices, and the data schema -- and how your requirements map onto them.  Think of it as the document a new developer would read to learn what exists in your system and where each responsibility lives.

In your Objects/API Summary, include a summary of your project goals and requirements from the prior report.

Then, for each requirement, specify a software design (either a microservice, or design pattern) that accomplishes that requirement in a modular, abstract, and/or isolated way.  

Each method or microservice should include a list of pre- and post-conditions that will serve as your unit tests and acceptance tests to be discussed later in subsequent plans.  List each of these methods within your class or microservice design along with a UML diagram describing each.  You should specify which requirements keys each method, class, or microservice accomplishes.  If you find that a particular code module attempts to accomplish too many requirements, this may be a sign that you should consider breaking this design into smaller components.  Provide a schema for any database or cloud data storage.

### API Endpoint Summary

If your system exposes a web API (most projects do), summarize every endpoint in a table so that the entire surface of your system is visible at a glance, for example:

| Method | Path | Auth Required? | Request Body | Response | Requirement(s) |
|--------|------|----------------|--------------|----------|----------------|
| POST | /auth/login | No | `{username, password}` | `{token}` | R1 |
| GET | /notes | Yes (JWT) | -- | array of notes | R3 |
| POST | /notes | Yes (JWT) | `{text}` | created note | R4 |

For a non-web project, provide the equivalent: a table of public classes and methods with their signatures, callers, and requirement keys.

### Use Case Traces

Finally, for each requirement, show a flowchart that describes the trace through the services and components of your software system that are exercised by that requirement.  Ideally, this will be a relatively small trace for each requirement.  If your system follows the [MVC pattern](../Activities/MVC), a route-to-controller-to-model trace table is an effective format.

### Design Review Checklist

Before submitting, review your design against this checklist (and note in the document that you have); these are the mistakes most often caught in review:

- **Default values live in the model or controller, never the view.**  For every field the user does not consciously choose (creation timestamps such as `createDate`, record IDs, owning user, initial status), your schema or controller supplies the value -- for example `createDate TIMESTAMP DEFAULT CURRENT_TIMESTAMP` in the schema, rather than a value posted from a form.  See the [MVC activity's design guideline](../Activities/MVC) for the bad-vs-good example.  Identify each such field in your schema and state which layer supplies it.
- **Every requirement key appears** next to at least one class, method, or endpoint (and vice versa: no orphan components with no requirement).
- **Each component has one job**: no class or service accomplishes an unrelated cluster of requirements.
- **Sensitive routes name their guard**: any endpoint marked "Auth Required" identifies the middleware or check that enforces it.
- **UI color palette is specified and accessible**: your design names the palette (hex codes) allocated by the 60-30-10 rule, your body text/background pair meets the WCAG AA contrast ratio of at least 4.5:1 (record the computed ratio), and no meaning in the UI is conveyed by color alone.  See the [GUI activity's color section](../Activities/GUI) for the tools and the math.

### Website

Include your Objects/API Summary on the project website.

## What to Turn In

Submit in Canvas the link to your Objects/API Summary on your project website. The same list applies to the first draft, with the parts it covers.

1. One design page that includes the summary of your goals and requirements, the classes, objects, or microservices with their pre- and post-conditions and requirement keys, the UML diagrams, the data schema, the API endpoint summary table, and the use case traces.
2. A note on the page that you completed the Design Review Checklist.
3. Any diagram image files, placed next to the page and named for what they show. Use requirement keys (R1, R2) that match your Requirements Report.
4. Share the repository with every member of your group, and make sure the link opens for the grader.
5. Leave out old versions beside the final, build output, and unrelated files. One person submits the link for the group.

Name your pages and files clearly and use the same convention throughout.

## Self-Check

- Does every requirement key appear next to at least one component, and every component next to a key?
- Does each component have pre- and post-conditions, and one job?
- Did you complete the Design Review Checklist and note it on the page?
