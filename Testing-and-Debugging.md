# Testing and Debugging

Testing and debugging are related, but they are not the same activity.

**Testing** checks whether software behaves as expected.

**Debugging** is the process of finding and correcting the cause of a problem.

> Use the Test README for the current Module Two steps. This page explains the testing and debugging ideas and the different feedback tools you encounter.

Test-phase instructions:

https://github.com/GC-STEM/it140-m2-assignment/blob/main/Part-A/tests/README.md

## You Have Been Testing Throughout Part A

Testing does not begin only after you finish writing the program.

During Part A:

* In Design, you follow a provided acceptance case through the planned solution.
* In Construct, you run the program after small changes.
* In Test, you check the completed program against requirements and expected results.

This progression helps you find problems closer to the point where they were introduced.

## Expected Result Versus Actual Result

A test compares:

> **Expected result** — what should happen  
> **Actual result** — what actually happened

If those results match, the test passes.

If they do not match, you have information that can help you locate a problem.

A failed test does not automatically tell you which line of code to change. It tells you which behavior needs investigation.

## Manual Testing

Manual testing means you run the program yourself and enter test data.

For the `name_age` program, manual testing lets you observe:

* The prompts
* The values you type
* Whether the program completes
* The displayed result
* Whether the output format matches the requirement

Before using other feedback tools, make sure the program can run normally.

## Acceptance Tests

An acceptance test checks whether software provides required behavior.

The Module Two SRS contains the shared acceptance test cases for the `name_age` program:

https://github.com/GC-STEM/it140-m2-assignment/blob/main/Part-A/analysis/2-3_requirements.md

The cases include typical values and edge cases.

When a test fails, compare the actual result with the corresponding acceptance case and requirement before changing code.

## Edge Cases

An edge case uses an unusual, extreme, or boundary value that can reveal assumptions in a solution.

The assignment asks you to identify provided edge cases during Analyze.

A useful rule is:

> **Test the behavior the requirements specify. Do not silently create new requirements while testing.**

## Incremental Testing

During Construct, change a small amount and run the program again.

This approach is useful because:

1. The program worked before your recent change.
2. You make one small change.
3. A new problem appears.
4. The recent change becomes a likely place to inspect first.

This does not prove the recent line is the only possible cause, but it narrows the search.

## The Instant Feedback Tool

The current Test README identifies the **2-3 Instant Feedback Tool** in D2L Brightspace as the official course feedback method for this assignment.

Use the current Test README and D2L instructions for:

* Where to open the tool
* What file to provide
* How to interpret its course-specific feedback

Sense feedback does **not** submit your assignment for grading.

## Optional Local Automated Tests

The repository contains:

`Part-A/tests/test_name_age.py`

Running this file locally is optional. You have not studied Python testing yet and are not expected to understand or modify the test code.

The local tests repeat the shared SRS acceptance cases.

If a local test fails:

1. Identify the failed test.
2. Read the corresponding SRS acceptance case.
3. Correct `name_age.py`.
4. Do not modify `test_name_age.py` to force a pass.

## GitHub Actions: Python Program Check

When you **push a changed `name_age.py`** to your personal GitHub repository, GitHub Actions can run:

> **IT 140 Checks → Python program check**

The current check can provide feedback about:

* Python syntax
* The provided acceptance tests
* Basic code style

To review it:

1. Open your **personal** `it140-m2-assignment` repository on GitHub.
2. Select **Actions**.
3. Open the most recent **IT 140 Checks** run.
4. Open **Python program check** and review its summary.

If the syntax check fails, fix the syntax problem before expecting acceptance tests to run successfully.

If an acceptance test fails, use the failed case and the SRS to identify the behavior that needs correction.

### What a Green Check Means

A green Python program check means the automated checks it ran passed.

It does **not** guarantee a particular grade, prove that every assignment requirement is satisfied, or submit anything to Brightspace.

## How the Feedback Methods Differ

| Feedback method | Where it runs | Main purpose | Required for submission? |
| --- | --- | --- | --- |
| Manual testing | Your course IDE | Observe program behavior yourself | Follow current course instructions |
| Local acceptance tests | Your course IDE | Optional repeatable checks against shared SRS cases | No |
| GitHub Actions Python program check | GitHub after push | Automated syntax, acceptance-test, and basic style feedback | No |
| Instant Feedback Tool | D2L Brightspace | Course-specific Sense feedback | Follow current Test README |
| Brightspace assignment submission | D2L Brightspace | Submit work for grading | **Yes** |

## Debugging Python Errors

When Python reports an error:

1. Read the last part of the error message.
2. Identify the file and line involved.
3. Look at the recent change near that location.
4. Correct one problem at a time.
5. Run the program again.

Do not rewrite course-provided structures that the assignment does not ask you to change.

## Syntax Problems Versus Logic Problems

A **syntax problem** means Python cannot correctly interpret the program structure.

A **logic problem** means the program runs but produces the wrong behavior or result.

Different tools can help with each:

* VS Code/Pylance may identify some problems while you edit.
* Ruff can identify basic code-quality issues.
* Running the program exposes runtime and behavior problems.
* Acceptance tests compare behavior with expected results.
* GitHub Actions repeats automated checks after a push.

No single tool proves the entire assignment is correct.

## If GitHub Actions Itself Seems Broken

If the Python program check fails because of your program, use the feedback to revise your work.

If the workflow appears unable to run because of a missing course file, workflow error, or repository problem that you did not cause, see [[Assignment Problems and Support]] and report the technical repository problem through GitHub Issues.

## Where to Go Next

* Test instructions: https://github.com/GC-STEM/it140-m2-assignment/blob/main/Part-A/tests/README.md
* Assignment documents: [[Understanding the Assignment Documents]]
* IDE help: [[Working in Your Course IDE]]
* Git/GitHub workflow: [[Git and GitHub During the Assignment]]
* Support: [[Assignment Problems and Support]]
