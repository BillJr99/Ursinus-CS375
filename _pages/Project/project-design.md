---
layout: assignment
permalink: /Project/Design
title: "CS375: Software Engineering - Objects/API Summary Report"


info:
  coursenum: CS375
  points: 100
  goals:
    - To prepare an Objects/API Summary that incorporates all collected software requirements in abstracted and independent software modules

  first_draft:
    description: "A short first draft, scored 1 to 3 in each category. Submit it by its due date and use the feedback in your final draft."
    rubric:
      - description: "Requirements cross-reference"
        one: "Few requirements appear in the design"
        two: "Most requirements appear, but not every component names its requirement keys"
        three: "Every requirement maps to a component and every component names its requirement keys"
      - description: "Components and separation of concerns"
        one: "No components or services are identified"
        two: "Components are listed but several do many unrelated jobs"
        three: "Components each have one job and are loosely coupled"
      - description: "Data schema and endpoints"
        one: "No schema or endpoint table"
        two: "A partial schema or endpoint table exists"
        three: "A schema and an endpoint table (or class and method table) are drafted"
      - description: "Use case traces"
        one: "No use case traces"
        two: "Traces exist for some requirements"
        three: "A trace through the components exists for each requirement drafted so far"
      - description: "Submitted on time"
        one: "Submitted more than 4 days after the due date, or not at all"
        two: "Submitted 1 to 4 days after the due date"
        three: "Submitted on or before the due date"
      - description: "Documentation"
        one: "There is no document with UML diagrams and pre- and post-conditions, or it cannot be followed"
        two: "The document with UML diagrams and pre- and post-conditions is present but has gaps a reader would trip on"
        three: "The document with UML diagrams and pre- and post-conditions is complete and clear enough for a reader to follow it without help"
      - description: "Files and organization"
        one: "Most required items are missing (the draft design, diagrams, and schema), or the layout is hard to follow"
        two: "Most items are present (the draft design, diagrams, and schema), with some clutter (build output or unrelated files) or an unclear layout"
        three: "Every item is present (the draft design, diagrams, and schema), in a clear order, with nothing extraneous (build output or unrelated files)"
  rubric:
  - weight: !!int "4"
    description: "Summary of project goals and requirements"
    preemerging: "No summary of the project goals or requirements"
    beginning: "A summary is given, but it does not match the requirements report"
    progressing: "The goals and requirements from the prior report are summarized with minor omissions"
    proficient: "The goals and the numbered requirements from the prior report are accurately summarized as the starting point"
  - weight: !!int "6"
    description: "Design for each requirement"
    preemerging: "Requirements have no design"
    beginning: "Designs are given for fewer than half of the requirements"
    progressing: "Each requirement has a microservice or design pattern, with some designs that are not modular"
    proficient: "Each requirement is accomplished by a named microservice or design pattern that is modular, abstract, and isolated"
  - weight: !!int "6"
    description: "Requirements cross-reference"
    preemerging: "The Objects/API Summary is missing references to several requirements"
    beginning: "The Objects/API Summary incorporates most requirements, with components that name no key"
    progressing: "Every requirement appears next to at least one component, with one or two components naming no key"
    proficient: "Every requirement key appears next to at least one class, method, or endpoint, and no component is without a requirement"
  - weight: !!int "6"
    description: "UML diagrams"
    preemerging: "No UML diagrams are included"
    beginning: "UML is given for some components, or it is unreadable"
    progressing: "UML is given for most components, listing their methods"
    proficient: "A readable UML diagram is given for each class or service, listing each method with its signature"
  - weight: !!int "7"
    description: "Pre- and post-conditions"
    preemerging: "No conditions are listed for the methods"
    beginning: "Conditions are listed for a few methods"
    progressing: "Pre- and post-conditions are listed for most methods"
    proficient: "Each method or microservice lists its pre- and post-conditions, written so they can become unit and acceptance tests"
  - weight: !!int "6"
    description: "Separation of concerns"
    preemerging: "The proposed design does not isolate concerns into components"
    beginning: "Concerns are separated into components, but several do many unrelated jobs"
    progressing: "Concerns are captured by a few loosely coupled components, with one component overloaded"
    proficient: "Each component has one job, a minimal set of concerns is captured by a few loosely coupled components, and none accomplishes an unrelated cluster of requirements"
  - weight: !!int "5"
    description: "Data schema"
    preemerging: "The data model does not support the proposed software design"
    beginning: "The data model supports the design only after a major revision"
    progressing: "The data model supports the design except for a few minor suggestions"
    proficient: "A schema for each database or cloud data store is given, and the data model is appropriate for the design"
  - weight: !!int "3"
    description: "Default values live in the model or controller"
    preemerging: "Defaults such as createDate or record IDs come from the view or form"
    beginning: "Some defaults are in the schema, but others come from the view"
    progressing: "Defaults are supplied by the model or controller, but the document does not identify them"
    proficient: "Every field the user does not choose (timestamps, IDs, owner, status) is identified, with the layer that supplies it, in the schema or controller, never the view"
  - weight: !!int "5"
    description: "API endpoint or method summary"
    preemerging: "No endpoint or method table"
    beginning: "A table is given for some endpoints, missing columns"
    progressing: "A table lists every endpoint, but some columns (auth, request, response, requirement) are blank"
    proficient: "A table covers every endpoint (or every public class and method) with method, path, auth, request, response, and requirement keys"
  - weight: !!int "3"
    description: "Sensitive routes name their guard"
    preemerging: "Authentication is not mentioned for any route"
    beginning: "Some routes are marked Auth Required, with no guard named"
    progressing: "Most sensitive routes name the middleware or check that enforces them"
    proficient: "Every route marked Auth Required names the middleware or check that enforces it"
  - weight: !!int "7"
    description: "Use case traces"
    preemerging: "Use cases or user stories are not traced through the software components"
    beginning: "Some are traced through the components to check that they are adequately designed and isolated"
    progressing: "Most are traced through the components"
    proficient: "Each requirement has a flowchart or route-to-controller-to-model trace through the components, which is small and isolated"
  - weight: !!int "4"
    description: "Accessible UI color palette"
    preemerging: "No palette is specified"
    beginning: "A palette is named without hex codes or without the 60-30-10 allocation"
    progressing: "A palette with hex codes under the 60-30-10 rule is given, but the contrast ratio is not computed"
    proficient: "A palette with hex codes under the 60-30-10 rule, a computed body text contrast of at least 4.5:1 (WCAG AA), and no meaning conveyed by color alone is given"
  - weight: !!int "10"
    description: "Use of first-draft feedback"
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
    beginning: "Something was submitted, but it is in the wrong place or format, or several of these checks fail: the design is posted to the website, the link opens, the repository is shared with every member, and you note that the design review checklist was done"
    progressing: "Submitted in the place the schedule names, with the link to your project website with at most one small slip in these checks: the design is posted to the website, the link opens, the repository is shared with every member, and you note that the design review checklist was done"
    proficient: "Submitted once, in the place the schedule names, with the link to your project website, and every check passes: the design is posted to the website, the link opens, the repository is shared with every member, and you note that the design review checklist was done"
  - weight: !!int "5"
    description: "Documentation"
    preemerging: "There is no document, so a reader cannot tell how to read, build, or run the work"
    beginning: "The document is present but thin, and parts are missing or hard to follow: each diagram has a caption, abbreviations are defined, and the checklist review is noted so a new developer could use it"
    progressing: "The document covers most of what a reader needs (each diagram has a caption, abbreviations are defined, and the checklist review is noted so a new developer could use it), with one or two gaps or unclear steps"
    proficient: "The document is complete and clear (each diagram has a caption, abbreviations are defined, and the checklist review is noted so a new developer could use it), so a reader who has never seen the work can follow it without asking"
  - weight: !!int "4"
    description: "All required files included"
    preemerging: "Most of the required items are missing: the design document, the UML diagrams, the schema, the endpoint table, the traces, and the website page"
    beginning: "Several required items are missing or will not open: the design document, the UML diagrams, the schema, the endpoint table, the traces, and the website page"
    progressing: "All but one of the required items are present and open: the design document, the UML diagrams, the schema, the endpoint table, the traces, and the website page"
    proficient: "Every required item is present and opens: the design document, the UML diagrams, the schema, the endpoint table, the traces, and the website page"
  - weight: !!int "3"
    description: "Nothing extraneous"
    preemerging: "The submission is cluttered with unrelated material (drafts and old versions beside the final, build output, or unrelated files), or contains a secret or password"
    beginning: "Several unneeded items are included (drafts and old versions beside the final, build output, or unrelated files), or old and duplicate copies sit beside the final version"
    progressing: "One or two unneeded items are included (drafts and old versions beside the final, build output, or unrelated files), with no secrets"
    proficient: "Only what the assignment asks for is included: no drafts and old versions beside the final, build output, or unrelated files, no duplicates or old copies, and no secrets"
  - weight: !!int "4"
    description: "Organization"
    preemerging: "The document has no visible structure, so the grader must hunt for each part"
    beginning: "The document has some structure, but the order is illogical or formatting changes from section to section"
    progressing: "The document follows a sensible order with headings or folders, with a few inconsistencies"
    proficient: "The document follows the order the assignment lists, with clear headings or folders and consistent formatting throughout"
  - weight: !!int "3"
    description: "Naming"
    preemerging: "Names follow neither the names the assignment specifies (requirement keys (R1, R2) that match across the UML, endpoints, and schema) nor a consistent convention, so the grader cannot tell what each item is"
    beginning: "Some names follow the names the assignment specifies (requirement keys (R1, R2) that match across the UML, endpoints, and schema) or a consistent convention you chose, but many are generic (for example final2, untitled, or doc1)"
    progressing: "Most names follow the names the assignment specifies (requirement keys (R1, R2) that match across the UML, endpoints, and schema) or a consistent convention you chose, with one or two unclear names"
    proficient: "Every name follows the names the assignment specifies (requirement keys (R1, R2) that match across the UML, endpoints, and schema) or, where it specifies none, a reasonable convention you chose and applied consistently, and each name says what the item is"
  readings:
    - rlink: "../files/exampledocs/NLiVE_Design.pdf"
      rtitle: "Example design document"
    - rlink: "https://dbdiagram.io/home"
      rtitle: "DB Diagram for Schema Generation"

tags:
  - project
  
---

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

* **Default values live in the model or controller, never the view.**  For every field the user does not consciously choose (creation timestamps such as `createDate`, record IDs, owning user, initial status), your schema or controller supplies the value -- for example `createDate TIMESTAMP DEFAULT CURRENT_TIMESTAMP` in the schema, rather than a value posted from a form.  See the [MVC activity's design guideline](../Activities/MVC) for the bad-vs-good example.  Identify each such field in your schema and state which layer supplies it.
* **Every requirement key appears** next to at least one class, method, or endpoint (and vice versa: no orphan components with no requirement).
* **Each component has one job**: no class or service accomplishes an unrelated cluster of requirements.
* **Sensitive routes name their guard**: any endpoint marked "Auth Required" identifies the middleware or check that enforces it.
* **UI color palette is specified and accessible**: your design names the palette (hex codes) allocated by the 60-30-10 rule, your body text/background pair meets the WCAG AA contrast ratio of at least 4.5:1 (record the computed ratio), and no meaning in the UI is conveyed by color alone.  See the [GUI activity's color section](../Activities/GUI) for the tools and the math.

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
