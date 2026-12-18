<!--
author:   William Mongan
language: en
narrator: US English Male

comment: Render with https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS375/gh-pages/_pages/Activities/liascript-softwaresecurity.md

link:   https://cdn.jsdelivr.net/gh/BillJr99/Ursinus-Boilerplate-Assets@main/css/liascript-custom.css?v=2025-08-23-4
        https://fonts.googleapis.com/css2?family=Lexend+Deca&display=swap

-->
# Secure Software Engineering

Security is not a lock you install after the house is built. A missing ownership check is a design decision, a plaintext password is a coding decision, and a dependency with a known flaw is a deployment decision. Each lives in a different phase of the lifecycle.

**By the end of today you can:**

- Use the CIA triad to say what an attack violates
- Recognize the main OWASP Top 10 categories (injection, broken access control, cryptographic failures, vulnerable dependencies) in real code
- Apply core defenses: input validation, parameterized queries, output encoding, least privilege and keeping secrets out of source control
- Run a lightweight STRIDE threat model on a small web service and propose a mitigation for each threat
- Read a CVE and a CWE and explain how scanning fits into a CI pipeline

<details><summary>Speaker notes</summary>

This is a tour, not an encyclopedia. Most of the defenses are things students already used in this course: parameterized queries, verified JWTs, key pairs and escaped HTML. Today we name them and connect each to the attack it stops. The [NIST Secure Software Development Framework](https://csrc.nist.gov/pubs/sp/800/218/final) describes security practices for every phase, from requirements through response.

</details>

## The CIA Triad

| Property | Plain question | A violation |
|---|---|---|
| Confidentiality | Can only the right people read this? | Another user reads your private notes, or a password database leaks |
| Integrity | Can only the right people change this, and can we detect tampering? | A student edits a grade, or a JWT payload is forged |
| Availability | Is the system up and usable when needed? | A flood of requests takes the service offline during finals |

**Discuss:**

- For each row, name a feature in a system you built that depends on it. What would go wrong for a user if it failed?
- A developer says, "our app has no login, so it has no security requirements." Give a counterexample.
- Why is "100% secure" unrealistic? How is this like the point in the [testing deck](liascript-testingcodecoverage.md) that you cannot test every input?
- Which leg of the triad did the [Therac-25](liascript-ethicalcasetherac25.md) failures violate most? How does that connect security to safety and ethics?

<details><summary>Speaker notes</summary>

Security means reducing the attacker's options. The no-login app still has availability and integrity requirements, for example. For the Therac-25, integrity and the safety of patients are the main concern.

</details>

## Injection (OWASP A03)

The classic broken way to build a query is to paste user input into a SQL string:

```javascript
// UNSAFE: username comes straight from a web form
const q = "SELECT * FROM Users WHERE name = '" + username + "'";
db.query(q);
```

If a user types `'; DROP TABLE Students;--` as the name, the database runs something other than the query you meant.

![XKCD: Exploits of a Mom (Little Bobby Tables)](https://imgs.xkcd.com/comics/exploits_of_a_mom.png)

The fix is a parameterized query, which sends the input as data and never as code:

```javascript
// SAFE: the ? is a placeholder; the driver keeps username as data
db.query("SELECT * FROM Users WHERE name = ?", [username]);
```

**Discuss:**

- What is the root cause of injection? What did the unsafe code confuse that the safe code keeps apart?
- Injection is not only SQL. Name another place where user input becomes executable. (Hint: a note that contains `<script>` in the view test.) What is the matching defense?
- "Validate input" and "parameterize the query" are different defenses. Which one stops this attack? Why is rejecting apostrophes alone a weak defense?

<details><summary>Speaker notes</summary>

Students saw this comic in the [databases deck](liascript-cloud5-databases.md). The cause is mixing data and code. Output encoding is the matching defense for HTML. This category is [OWASP A03](https://owasp.org/Top10/A03_2021-Injection/) and [CWE-89](https://cwe.mitre.org/data/definitions/89.html). A shared catalog lets a team name a bug the same way.

</details>

## Broken Access Control and Authentication (OWASP A01, A07)

A JSON Web Token has three parts. The payload is readable by anyone, because it is only Base64-encoded:

```
header.payload.signature
// payload (decoded): {"sub": 1, "username": "alice", "exp": 1699999999}
```

The `requireAuth` middleware calls `jwt.verify(token, SECRET)`, which recomputes the signature with a secret only the server knows. A forged or edited token fails, and the request gets a `401` before any controller runs.

**Discuss:**

- If anyone can read and edit the payload, what stops a user from changing `"sub": 1` to `"sub": 2`?
- Authentication asks who you are. Authorization asks what you may do. In the MVC deck's "delete only your own notes" task, which check stops a logged-in user from deleting someone else's note? Which layer should enforce it?
- Broken access control is [OWASP A01](https://owasp.org/Top10/A01_2021-Broken_Access_Control/), the most common category in 2021. Why is "forgot to check ownership" easy to do as a team adds routes?
- Why is it good that an unauthenticated request stops at the middleware? Connect this to least privilege and failing closed.

<details><summary>Speaker notes</summary>

The signature stops the edit, since only the server can compute a new one. The ownership check belongs in the controller or model. Rejecting early means the controller and model never run for a stranger. See the [MVC deck](liascript-mvc.md).

</details>

## Secrets, Hashing and Signatures (OWASP A02)

From the [git assignment](https://www.billmongan.com/Ursinus-CS375/Assignments/git): you generated a key pair. Data encrypted with your public key can be decrypted only with your private key. A digital signature made with your private key can be checked by anyone with your public key, which shows you made it.

- Hashing is one-way. For passwords, store `hash(password + salt)` and hash again on login to compare. You never un-hash.
- Encryption is two-way. You encrypt so an authorized party can decrypt later.
- Encoding, such as Base64, is neither. Anyone can reverse it.

**Discuss:**

- Why should a password be hashed in your database? Why is `hash(password)` without a salt still weak?
- `JWT_SECRET`, a database password and an API key are secrets. What goes wrong if one lands in a public git repository? How do `.env` files, `.gitignore` and GitHub Actions `secrets.*` help?
- The JWT payload is only encoded. Why must you never put a password in it?

<details><summary>Speaker notes</summary>

A committed secret is [CWE-798, hardcoded credentials](https://cwe.mitre.org/data/definitions/798.html). Treat your private key like a password.

</details>

## Supply-Chain Security

OWASP A06 is vulnerable and outdated components. It happened to this course website. Look in the repository history for the commit "replace compromised polyfill.io with Cloudflare cdnjs mirror." In 2024 the polyfill.io script service was taken over and served malicious code to every site that embedded it. The fix was to stop trusting that source.

That is a supply-chain attack: you wrote no flawed code, but you included someone else's. Modern pipelines run dependency review, such as [GitHub Dependabot](https://docs.github.com/en/code-security/dependabot) and `npm audit`, which check your dependencies against the [National Vulnerability Database](https://nvd.nist.gov/vuln) on every push. This is a gate like the ones in the [CI/CD deck](liascript-cicd.md).

Three acronyms you will see:

- A CWE names a class of bug. SQL injection is [CWE-89](https://cwe.mitre.org/data/definitions/89.html).
- A CVE names one specific flaw in one product, such as CVE-2021-44228 (Log4Shell).
- A CVSS score from 0.0 to 10.0 says how bad a CVE is, so a team can decide what to fix first.

**Discuss:** Dependabot opens a pull request: "bump library X, fixes CVE-2023-1234 (CWE-79, CVSS 7.5)." What does each part tell you?

<details><summary>Speaker notes</summary>

A specific flaw, of a known weakness class, rated high severity. CVSS is maintained by [FIRST](https://www.first.org/cvss/).

</details>

## STRIDE Threat Modeling

Finding bugs one at a time is reactive. Threat modeling asks, before you build, how a design could be abused. STRIDE turns that into a checklist you run against each part of your system.

| Letter | Threat | Violates | Example on the note service |
|---|---|---|---|
| S | Spoofing | Authenticity | Forging a JWT to act as another user |
| T | Tampering | Integrity | Editing another user's note through a missing ownership check |
| R | Repudiation | Non-repudiation | No audit log of who deleted a note |
| I | Information disclosure | Confidentiality | An error message leaks a stack trace or another user's data |
| D | Denial of service | Availability | A giant note payload exhausts memory |
| E | Elevation of privilege | Authorization | A normal user reaches an admin-only route |

**Do:** Pick one functional requirement from your project. Run all six letters against it and write down at least three plausible threats. Some letters will not apply. Say why.

**Do:** Propose one mitigation for each threat. Label it with the OWASP category or CWE, and with the defense from this course it matches.

**Discuss:** Why is a threat found on a whiteboard cheaper to fix than the same threat found by an attacker in production?

<details><summary>Speaker notes</summary>

Threat modeling mostly organizes defenses students already know. It is cheapest at design time, like a requirements bug. Tools: [OWASP Threat Dragon](https://owasp.org/www-project-threat-dragon/) and [Microsoft's STRIDE categories](https://learn.microsoft.com/en-us/azure/security/develop/threat-modeling-tool-threats).

</details>

## Your Turn

These tie to your [Test Plan](https://www.billmongan.com/Ursinus-CS375/Project/TestPlan) and [Design](https://www.billmongan.com/Ursinus-CS375/Project/Design) deliverables, and set up the [Security assignment](https://www.billmongan.com/Ursinus-CS375/Assignments/Security) and the [Security Capstone](https://www.billmongan.com/Ursinus-CS375/Assignments/SecurityCapstone).

**Do:**

1. Finish the STRIDE model for your requirement.
2. Run `npm audit` (or your platform's equivalent) on your project, or turn on Dependabot. Pick one flagged dependency. What are its CVE, its CWE and its severity?
3. Write one abuse-case test, for what should not be allowed: "a request without a valid token gets `401`," or "Bob cannot read Alice's note." It belongs in your test plan.
4. Reflect: how does treating security as a lifecycle concern, and not a last checkbox, serve the professional and ethical obligations of an engineer? Use one question from the [Therac-25 deck](liascript-ethicalcasetherac25.md).

<details><summary>Speaker notes</summary>

More to explore: the [OWASP Top 10](https://owasp.org/www-project-top-ten/), the [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/), the [CWE Top 25](https://cwe.mitre.org/top25/archive/2023/2023_top25_list.html), [MITRE ATT&CK](https://attack.mitre.org/), [WebGoat](https://owasp.org/www-project-webgoat/) and [Juice Shop](https://owasp.org/www-project-juice-shop/) for hands-on practice. See also the NIST SP 800-218 by Murugiah Souppaya, Karen Scarfone and Donna Dodson linked on the first slide.

</details>
