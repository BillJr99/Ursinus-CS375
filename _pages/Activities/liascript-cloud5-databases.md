<!--
author:   William Mongan
language: en
narrator: US English Male

comment: Render with https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS375/gh-pages/_pages/Activities/liascript-cloud5-databases.md

link:   https://cdn.jsdelivr.net/gh/BillJr99/Ursinus-Boilerplate-Assets@main/css/liascript-custom.css?v=2025-08-23-4
        https://fonts.googleapis.com/css2?family=Lexend+Deca&display=swap

-->
# Databases for Web Services

Most web services keep their data in a database. Today we read relational tables, join them with SQL, and see why user input must never be pasted into a query.

**By the end of today you can:**

- Say what a primary key and a foreign key are
- Read and predict the result of a SQL join
- Explain SQL injection and how to prevent it in Node.js
- Compare callbacks, promises and `await` for database calls

<details><summary>Speaker notes</summary>

Some students will have seen SQL before and some will not. Slow down at the join.

</details>

## Tables

**People**

| PersonID | Name | Age |
|---|---|---|
| 1 | Bill | 38 |
| 2 | Alex | 25 |
| 3 | Lee | 19 |

**Do:** Open the [Express MySQL Example](https://www.billmongan.com/Ursinus-CS375-Spring2025/assets/code-viewer.html?zip=https%3A%2F%2Fraw.githubusercontent.com%2FBillJr99%2FUrsinus-CS375%2Fgh-pages%2Ffiles%2Freplit%2FExpressMySQLExample.zip&title=Express%20MySQL%20Example) and draw a flow chart of the function calls in the program.

<details><summary>Speaker notes</summary>

The flow chart shows who calls whom: the route, the query, then the callback with rows. It sets up the question about callbacks later in the deck.

</details>

## The SQL Join

**Courses**

| CourseID | Name | CourseNumber |
|---|---|---|
| 1 | Introduction to Computer Science | CS173 |
| 2 | Object Oriented Programming | CS174 |
| 3 | Web and Mobile Development | CS471 |

**Enrollments**

| EnrollmentID | CourseID | PersonID |
|---|---|---|
| 1 | 1 | 1 |
| 2 | 2 | 1 |
| 3 | 2 | 2 |
| 4 | 2 | 3 |

```sql
SELECT * FROM Enrollments
  INNER JOIN Courses ON Enrollments.CourseID = Courses.CourseID
  INNER JOIN People ON Enrollments.PersonID = People.PersonID;
```

**Discuss:** Which columns are primary keys and which are foreign keys? What do you think `JOIN` means?

**Do:** Write the table the query returns.

**Discuss:** Why not keep one big table with the course name and person name already in it?

<details><summary>Speaker notes</summary>

A join lines up rows whose key values match. Splitting the data avoids storing a name many times, so a change happens in one place. This is normalization.

</details>

## Sanitizing Input

![XKCD: Exploits of a Mom](https://imgs.xkcd.com/comics/exploits_of_a_mom.png)

**Discuss:** What problem does the comic show? How might you write a program that is open to this attack?

**Do:** Read how a [Node.js library prevents SQL injection](https://www.veracode.com/blog/secure-development/how-prevent-sql-injection-nodejs). Use it whenever you put user input into a query.

<details><summary>Speaker notes</summary>

The attack works when we build the query by gluing strings together. The fix is a parameterized query, where the library sends the data separately from the command.

</details>

## Promises, Revisited

Open the [first](https://www.billmongan.com/Ursinus-CS375/assets/code-viewer.html?zip=https%3A%2F%2Fraw.githubusercontent.com%2FBillJr99%2FUrsinus-CS375%2Fgh-pages%2Ffiles%2Freplit%2FMySQLExample.zip&title=My%20SQLExample) example and the [promise and await versions](https://www.billmongan.com/Ursinus-CS375/assets/code-viewer.html?zip=https%3A%2F%2Fraw.githubusercontent.com%2FBillJr99%2FUrsinus-CS375%2Fgh-pages%2Ffiles%2Freplit%2FMySQLPromiseExample.zip&title=My%20SQLPromise%20Example).

**Discuss:**

- In the first example, why is the code hard to follow?
- If you put `process.exit()` at the bottom of the first example, what would happen?
- In the second example, why is there a `return` in the middle? It does not return from the function. What does it do?
- What are the advantages and disadvantages of `await` in the third example?

<details><summary>Speaker notes</summary>

The first example nests callbacks, and `process.exit()` would stop the program before the queries finish. The mid-function return ends that callback early. Await reads top to bottom but hides where the program waits.

</details>

## Wrap-Up

**After class:** Sketch a schema for your project with [dbdiagram.io](https://dbdiagram.io/home) (see [Design a DB Schema and Generate SQL](https://dev.to/techschoolguru/design-db-schema-and-generate-sql-code-with-dbdiagram-io-4ko5)).
