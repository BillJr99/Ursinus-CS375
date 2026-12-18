<!--
author:   William Mongan
language: en
narrator: US English Male

comment: Render with https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS375/gh-pages/_pages/Activities/liascript-ethicalcasetherac25.md

link:   https://cdn.jsdelivr.net/gh/BillJr99/Ursinus-Boilerplate-Assets@main/css/liascript-custom.css?v=2025-08-23-4
        https://fonts.googleapis.com/css2?family=Lexend+Deca&display=swap

-->
# Ethics Case Study: The Therac-25

The Therac-25 was a radiation therapy machine. Software errors and weak quality controls led it to give patients massive overdoses. Today we study what went wrong and what would have prevented it.

**By the end of today you can:**

- Describe the risks of poor engineering practice and weak quality controls
- Name the steps that could have mitigated these failures
- Suggest policy changes that would have raised the problems sooner

<details><summary>Speaker notes</summary>

Read the [case study](https://onlineethics.org/cases/therac-25/history-introduction-and-shut-down-therac-25) before class. Handle this case with care: people were seriously hurt and some died.

</details>

## What Happened

![Therac-25 Malfunction 54](https://commons.wikimedia.org/w/index.php?title=Special:Redirect/file/Therac_25_Malfunction_54_8_sec.gif)

Image by Ajzh2074, CC BY-SA 4.0, [via Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Therac_25_Malfunction_54_8_sec.gif).

**Discuss:** What was Malfunction 54? What steps reproduced it?

<details><summary>Speaker notes</summary>

Malfunction 54 was the error message the operators saw, and it did not explain the danger. Have students find the keystroke sequence in the case study.

</details>

## Risk and Regulation

**Discuss:**

- What incremental steps did the FDA take across the malfunctions? Why were they incremental, and why could the FDA not take stronger action?
- Where did analysts give a software failure a risk probability that was far too low?

<details><summary>Speaker notes</summary>

The key points: the earlier hardware interlocks were removed on the assumption that software was safe, and the failure probabilities were never measured.

</details>

## What Could We Do?

**Discuss:** What technical actions could have reduced these failures? What policy changes could have raised the issues in time?

**Do:** In two minutes, write one practice you will use in your own project to catch a failure like this.

<details><summary>Speaker notes</summary>

Technical: independent review, hardware interlocks, testing the full system and logging errors. Policy: mandatory reporting and faster recall powers.

</details>
