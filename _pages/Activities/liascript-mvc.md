<!--
author:   William Mongan
language: en
narrator: US English Male

comment: Render with https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS375/gh-pages/_pages/Activities/liascript-mvc.md

link:   https://cdn.jsdelivr.net/gh/BillJr99/Ursinus-Boilerplate-Assets@main/css/liascript-custom.css?v=2025-08-23-4
        https://fonts.googleapis.com/css2?family=Lexend+Deca&display=swap

-->
# Model-View-Controller (MVC) Architecture

Put the button handler, the SQL and the HTML in one file and the program works once. Then the team grows, the designer restyles every page, and a mobile app is added. MVC splits the work so each part can change on its own.

**By the end of today you can:**

- Explain what the model, view and controller each do
- Trace one HTTP request through route, middleware, controller and model
- Explain how a JSON Web Token (JWT) protects a route
- Put default values, such as creation timestamps, in the model or controller and not in the view

<details><summary>Speaker notes</summary>

Layers can be built in parallel, tested alone, and replaced one at a time. That is the payoff for a team of three or four. The restaurant picture carries most of today.

</details>

## MVC as a Restaurant

| Layer | In a restaurant | In a web app | Never |
|---|---|---|---|
| View | The menu and the plated dish | HTML templates, a mobile app, or the JSON an API returns | Compute business logic or touch the database |
| Controller | The waiter | Functions that unpack a request, call the model and choose a response and status code | Contain SQL or produce HTML |
| Model | The kitchen | Functions that read and write the data store and enforce data rules | Know about HTTP or the user interface |

**Discuss:**

- The customer never walks into the kitchen and the chef never talks to the customer. What is the software version of each rule, and what goes wrong if it is broken?
- A tablet replaces the paper menu (a new view). What changes in the kitchen? Now your web app adds a mobile app. What changes in the model?
- With three developers, how does this split let you work on one feature at once? Which layer does each person own?
- Which layers can you unit test without a web server or a browser? Why does that matter for your test plan?

<details><summary>Speaker notes</summary>

A new view changes nothing in the kitchen, and a mobile app adds a second view over the same model. Testing the model alone is why the separation pays off in the test plan.

</details>

## Tracing One Request

Open the [Node JWT MVC example](https://www.billmongan.com/Ursinus-CS375/assets/code-viewer.html?zip=https%3A%2F%2Fraw.githubusercontent.com%2FBillJr99%2FUrsinus-CS375%2Fgh-pages%2Ffiles%2Freplit%2FNodeJWTMVCExample.zip&title=Node%20JWT%20MVC%20Example). It has two resources (`/auth` and `/notes`), a JSON-file model, and JWT login. Run it with `npm install && node server.js`.

| Step | File | What happens |
|---|---|---|
| 1 | `server.js` | `POST /notes` arrives and the `/notes` prefix goes to `noteRoutes` |
| 2 | `routes/noteRoutes.js` | The route matches `POST /` and runs `requireAuth`, then `noteController.createNote` |
| 3 | `middleware/authMiddleware.js` | `jwt.verify` checks the token from the `Authorization: Bearer` header. If valid, `req.user` is set and `next()` runs. If not, the answer is 401 and the chain stops |
| 4 | `controllers/noteController.js` | Checks `req.body.text` and calls `noteModel.createNote(req.user.sub, text)` |
| 5 | `models/noteModel.js` | Writes the note and stamps `createdAt` at insert time |
| 6 | back up the chain | The controller sends `201 Created` with the note as JSON, which is the view of an API |

**Discuss:** At which step is an unauthenticated request rejected? Which layers never run, and why is that a good security property?

**Do:** Open the files side by side with the table and find each step in the code.

<details><summary>Speaker notes</summary>

Steps 3 and 4 matter most. A rejected request never reaches the controller or the model, so a bug there cannot expose data.

</details>

## How the JWT Handshake Works

1. Login once. The client sends a username and password to `/auth/login`. On success the controller signs a token: `jwt.sign({ sub: user.id }, SECRET, { expiresIn: '1h' })`. The client keeps the string.
2. Present the token on every call. The client sends `Authorization: Bearer <token>`. No password goes again, and the server keeps no session. The token is the proof.
3. Verify at the door. `requireAuth` calls `jwt.verify(token, SECRET)`, which recomputes the signature. A forged or expired token throws, and the middleware answers 401 before any controller runs. A valid payload becomes `req.user`.

**Discuss:** A JWT has a header, a payload (such as `sub`, `username` and `exp`) and a signature made with a secret only the server knows. Anyone can read the payload. What stops a user from editing it to become someone else?

**Discuss:** Why does the controller take the note's owner from `req.user` and not from the request body?

**Do:** Follow the README's `curl` transcript: register, log in, create a note, then try again with a corrupted token. Then trace `POST /auth/login` the same way and list the files visited. See [Introduction to JSON Web Tokens](https://jwt.io/introduction) and [Using Express Middleware](https://expressjs.com/en/guide/using-middleware.html).

<details><summary>Speaker notes</summary>

If the payload changes, the signature no longer matches, and only the server can make a new one. The owner comes from the verified token because anything in the body can be forged.

</details>

## Defaults Belong in the Model

A table needs a `createDate` column. A common first attempt puts the timestamp in the form:

```html
<!-- add-note.html -->
<input type="hidden" id="createDate">
<script>
  document.getElementById("createDate").value = new Date().toISOString();
</script>
```

**Discuss:** What is wrong with this? Think about the user's clock, the dev tools, and a second view such as a mobile app.

The better version lets the model fill it in, in the schema:

```sql
CREATE TABLE notes (
  id         INTEGER PRIMARY KEY AUTOINCREMENT,
  text       TEXT NOT NULL,
  createDate TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
-- the INSERT simply omits createDate, and the database fills it in
INSERT INTO notes (text) VALUES (?);
```

The controller may also supply it when the value needs application logic the database cannot express:

```js
// noteController.js
const note = noteModel.createNote(req.user.sub, text); // model stamps createdAt
// or, in the controller: noteModel.insert({ text, createdAt: new Date() });
```

Any value the user did not choose belongs to the model or the controller: creation dates, record IDs, the owning user and starting status fields.

<details><summary>Speaker notes</summary>

The timestamp depends on the client clock, must be rewritten in every view, and is NULL in any view that forgets it. When was this row created is a fact about the data, so the data layer owns it.

</details>

## Your Turn

**Do:**

1. Open the [Database MVC example](https://www.billmongan.com/Ursinus-CS375/assets/code-viewer.html?zip=https%3A%2F%2Fraw.githubusercontent.com%2FBillJr99%2FUrsinus-CS375%2Fgh-pages%2Ffiles%2Freplit%2FDatabaseMVCExample.zip&title=Database%20MVC%20Example). It uses the schema from the [databases activity](liascript-cloud5-databases.md). Pick one requirement, such as a student enrolling in a course, and write its six-step trace.
2. In the JWT example, add `DELETE /notes/:id`. Which three files change, and why? Which layer makes sure a user deletes only their own notes?
3. List every field in your project schema that the user does not choose. Say which layer fills each one, in your Objects/API Summary.

<details><summary>Speaker notes</summary>

Further reading: [MVC on MDN](https://developer.mozilla.org/en-US/docs/Glossary/MVC). The ownership check belongs in the controller or model, since only the server can know who owns what.

</details>
