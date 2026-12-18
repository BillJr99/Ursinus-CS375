<!--
author:   William Mongan
language: en
narrator: US English Male

comment: Render with https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS375/gh-pages/_pages/Activities/liascript-testingcodecoverage.md

link:   https://cdn.jsdelivr.net/gh/BillJr99/Ursinus-Boilerplate-Assets@main/css/liascript-custom.css?v=2025-08-23-4
        https://fonts.googleapis.com/css2?family=Lexend+Deca&display=swap

-->
# Software Testing and Code Coverage

We cannot test every input. We can choose a small set of inputs that exercise every branch of the code, and then add inputs that exercise each branch in different ways. Today we write unit tests and measure how much of the code they reach.

**By the end of today you can:**

- Tell white box testing from black box testing and say when to use each
- Write unit tests with 100% code and control flow coverage
- Explain why 100% coverage is not enough
- Apply white box, black box and acceptance tests at each layer of an MVC application

<details><summary>Speaker notes</summary>

The Java examples are read-only: students design tests on paper and write them in lab. The Python example runs, so students run it and see a coverage report. The matrix near the end ties testing back to the MVC deck. See also [Software Testing by MIT](https://ocw.mit.edu/ans7870/6/6.005/s16/classes/03-testing/#blackbox_and_whitebox_testing).

</details>

## Choosing Unit Tests

```java
public class Main {
    public static int triangleArea(int base, int height) {
        // Broken Code!
        return 1 / 2 * base * height;
    }

    public static void main(String[] args) {
        System.out.println(triangleArea(5, 2));
        System.out.println(triangleArea(3, -2));
    }
}
```

**Discuss:** What is wrong with this code? There is more than one answer.

**Discuss:** How many calls would you make to `triangleArea` before you call it passing? Which inputs would you use?

**Do:** Design a unit test for `triangleArea` with the [JUnit guide](../NetBeans/JUnit). Write the code in your notes. You do not need to run it, because we do that in lab.

**Do:** Floating point values cannot always be compared for equality. Change the program to use `double`, and write the tests again. Where does a tolerance go in `assertEquals`?

<details><summary>Speaker notes</summary>

The first bug is integer division: 1 / 2 is 0. The second is that a negative height has no meaning. Good inputs include zero, a negative value and large values. The tolerance is the third argument to assertEquals.

</details>

## Thinking Critically about Code

```java
public class Main {
    public static double calculateIncomeTax(double income) {
        double result = 0;

        double base10 = 9950 * 0.1;
        double base12 = base10 + (40525 - 9950) * 0.12;
        double base22 = base12 + (86375 - 40525) * 0.22;
        double base24 = base22 + (164925 - 86375) * 0.24;
        double base32 = base24 + (209425 - 164925) * 0.32;
        double base35 = base32 + (523600 - 209425) * 0.35;

        if(income < 9950) {
            result = income * 0.1;
        } else if(income < 40525) {
            result = base10 + (income - 9950) * 0.12;
        } else if(income < 86375) {
            result = base12 + (income - 40525) * 0.22;
        } else if(income < 164925) {
            result = base22 + (income - 86375) * 0.24;
        } else if(income < 209425) {
            result = base24 + (income - 164925) * 0.32;
        } else if(income < 523600) {
            result = base32 + (income - 209425) * 0.35;
        } else {
            result = base35 + (income - 523600) * 0.37;
        }

        return result;
    }

    public static void main(String[] args) {
        double taxOwed = calculateIncomeTax(25000);

        System.out.println("I owe: $" + taxOwed);
    }
}
```

**Discuss:** What inputs would make this function fail or return values that make no sense? What can you do about that?

**Do:** List the smallest set of tests that exercises this function well.

<details><summary>Speaker notes</summary>

Look for a test in each bracket and tests on each boundary, such as 9950 itself. Also look for negative income. A function that returns a number for a negative income should reject it.

</details>

## Making Code Easy to Test

```java
import java.util.Random;

public class Main {
    public static boolean isHeads() {
        Random rng = new Random();

        // Use the random number generator (rng)
        // to generate a value >= 0.0 and < 1.0
        double randomValue = rng.nextDouble();

        boolean result = false;
        if(randomValue > 0.5) {
            result = true;
        }

        return result;
    }

    public static void main(String[] args) {
        System.out.println(isHeads());
        System.out.println(isHeads());
    }
}
```

**Discuss:** What makes this function hard to test? What could we change to make it easier? How would running the program and reading the output help? Can black box testing be automated?

<details><summary>Speaker notes</summary>

The result changes on every run. Pass the random value in as a parameter, or pass in a generator we control, so a test can choose the value. Black box tests can be automated by running the program and comparing its output.

</details>

## Unit Tests and Coverage in Python

```python
def get_grade(numgrade):
    """Returns the letter grade for a course given the numerical
    grade average.

    Parameters
    ----------
    numgrade : float, required
        The number grade between 0-100

    Returns
    -------
    The letter grade associated with that numeric grade on a
    90/80/70/60 scale
    """

    if numgrade >= 90:
    return "A"
    elif numgrade >= 80:
    return "B"
    elif numgrade >= 70:
    return "C"
    elif numgrade >= 60:
    return "D"
    else:
    return "F"
```

```python
import unittest
from main import get_grade

# run with python -m unittest test_grade
# generate coverage with coverage run -m unittest test_grade
# view coverage report with coverage report or coverage html
class TestGrades(unittest.TestCase):

  def test_A(self):
    self.assertEqual(get_grade(90), "A")

  def test_C(self):
    self.assertEqual(get_grade(75), "C")

if __name__ == '__main__':
  unittest.main()
```

**Do:** Open the [Python Testing and Coverage example](https://www.billmongan.com/Ursinus-CS375/assets/code-viewer.html?zip=https%3A%2F%2Fraw.githubusercontent.com%2FBillJr99%2FUrsinus-CS375%2Fgh-pages%2Ffiles%2Freplit%2FPyTestingAndCoverage.zip&title=Python%20Testing%20and%20Coverage%20Example). Run the tests and generate a coverage report. Then add tests until every branch is covered.

<details><summary>Speaker notes</summary>

The listing above is the original text and its indentation is broken (the returns are not indented). Students should use the indented version in the example project. The two tests cover two of five branches.

</details>

## Beyond 100% Coverage

**Discuss:**

- Should you keep writing tests after you reach 100% coverage? Give an example of why you might need to.
- Would you write the code first or the tests first? How might tests first help?
- How can a GitHub workflow run unit tests and coverage for you? When would the tests run? See the [GitHub workflow example](https://www.billmongan.com/Ursinus-CS375/assets/code-viewer.html?zip=https%3A%2F%2Fraw.githubusercontent.com%2FBillJr99%2FUrsinus-CS375%2Fgh-pages%2Ffiles%2Freplit%2FGithubWorkflowPythonTestExample.zip&title=Github%20Automated%20Testing%20Workflow%20Example).

<details><summary>Speaker notes</summary>

Coverage says every line ran, not that every line was checked. One input can reach a branch and still hide a bug that another input exposes. Writing the tests first forces us to say what the code should do. A workflow runs the tests on every push.

</details>

## Testing at Every Layer

White box, black box and acceptance testing are three lenses, and each applies to each layer of your [MVC application](liascript-mvc.md). If you test only the models, the controllers will crash on bad input. If you only click through the UI, you will not know which layer broke. This table uses the note-taking JWT example, `POST /notes`.

| | White box (see the code) | Black box (inputs and outputs only) | Acceptance (the requirement, in the stakeholder's terms) |
|---|---|---|---|
| Model | Unit test each branch of `createNote`: check `ownerId` and `createdAt`, and that empty text is rejected | Insert a row, restart, and read it back. Insert two notes and check the IDs are distinct and increasing | "The system shall remember my notes." Add a note, close the app, reopen, and see the note with a sensible date |
| Controller | Test with a mock model: no `text` returns 400 without calling the model, and valid input passes `req.user.sub` (not the body) as owner | Send real HTTP requests: with a token, 201 and the note; no token, 401; empty text, 400. A script of `curl` commands works well | "Only I can add notes to my account." Log in as alice, add a note, log in as bob, and check bob does not see it |
| View | Render the note list with 3 notes and expect 3 `<li>` elements, with 0 notes expect "No notes yet", and with `<script>` in a note expect it escaped | Drive the real UI by hand or with Selenium or Playwright: type a note, click Add, see it listed | "The app is usable for adding a note." Give a stakeholder the script: type a note and save it. Did you see confirmation? |

**Discuss:** If the black box controller test fails but every model test passes, where is the bug?

**Discuss:** Why can we test the controller without a database? What makes the mock possible?

**Discuss:** Coverage means something different in each column. What does it mean for white box, black box and acceptance tests?

<details><summary>Speaker notes</summary>

Failures localize to a layer. Mocks are possible because the controller receives its model as a dependency. White box coverage is statements and branches, aim for 100%. Black box coverage means every input class and boundary: valid, empty, missing, malicious. Acceptance coverage means every functional requirement has at least one script, which is a traceability matrix and not a coverage report.

</details>

## Your Turn

**Do:**

1. Fill in the same 3 by 3 table for one requirement of your project, with one concrete test in each cell.
2. Which cells can run in your [GitHub Actions workflow](liascript-cicd.md) on every push, and which need a person? How often should each run?
3. Your model tests reach 100% coverage, but the controller passes `req.body.ownerId` to the model and not `req.user.sub`. Which cell catches this bug? What does that say about relying on one row or column?

<details><summary>Speaker notes</summary>

The black box controller cell, or the white box controller test with a mock, catches it. No single row or column is enough.

</details>
