<!--
author:   William Mongan
language: en
narrator: US English Male

comment: Render with https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS375/gh-pages/_pages/Activities/liascript-cloud.md

link:   https://cdn.jsdelivr.net/gh/BillJr99/Ursinus-Boilerplate-Assets@main/css/liascript-custom.css?v=2025-08-23-4
        https://fonts.googleapis.com/css2?family=Lexend+Deca&display=swap

-->
# Cloud Architectures: Why Move to the Cloud?

A program that keeps its data in one local file works well for one user. It struggles when many devices need the same data at once. Today we look at a small system that has this problem and ask how to move it to a cloud architecture.

**By the end of today you can:**

- Name the limits of a file-based database such as SQLite
- Describe what must change to move data from a local file to a shared service
- Sketch how a sensor system could run in the cloud

<details><summary>Speaker notes</summary>

This is the first of five short activities on cloud services. Today is only about the question: why leave the single machine? The next four build the answer step by step: JSON, REST calls, authenticated clients, and databases.

</details>

## The IoT Sensor Framework

Read the two listings of the sensor framework: [the first](https://gist.github.com/BillJr99/4526be2fe6b8bda999447cac6e8c6d13) and [the second](https://gist.github.com/BillJr99/54efcc2cae328e5d9a5671bdb53a74a1). Sensors write readings to a SQLite database file.

**Discuss:** What are the limits of SQLite, given that it is mainly a file-based system? Think about two sensors writing at the same moment, and about a second computer that wants the data.

**Do:** List the lines of code that touch the database file. These are the lines a migration would have to change.

<details><summary>Speaker notes</summary>

Let teams find the answers: one writer at a time, no network access, the file lives on one disk. Then ask what a service in front of the data would give us.

</details>

## Migrating the System

**Discuss:** How might you move this to a scalable in-memory database? What code would need to be rewritten?

**Discuss:** How might you move the whole system to a cloud solution?

**Do:** Draw a box-and-arrow sketch of the sensors, the service and the data store. Label what travels along each arrow.

<details><summary>Speaker notes</summary>

There is no single right answer. Look for teams that put a service between the sensors and the data, because that is the idea the next activities build on.

</details>

## Wrap-Up

**After class:** Continue with [RESTful Services](liascript-cloud2-restfulservice.md).
