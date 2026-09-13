# Git and GitHub During the Assignment

Module Two uses Git and GitHub to help you manage and back up your assignment work.

You completed the initial GitHub and course IDE setup in Module One. During Module Two, you begin using those tools as part of a programming workflow.

> **Use the top-level assignment README for the exact commands.** This page explains what the commands and systems are doing.

Assignment README:

https://github.com/GC-STEM/it140-m2-assignment

## Git and GitHub Are Different

**Git** is the version-control system installed in your course IDE.

Git records changes to project files in a local repository.

**GitHub** is the web service that stores a remote copy of a Git repository and provides repository tools such as Actions, Issues, and Discussions.

During this assignment:

* You edit files in the local clone on your CVD or supported local computer.
* Git can record versions of those files.
* GitHub can store the commits you push.
* GitHub Actions can provide automated technical feedback.
* D2L Brightspace remains the assignment submission and grading system.

For the course-wide introduction to Git and GitHub, see:

https://github.com/GC-STEM/it140-m1-setup-tasks/wiki/GitHub-in-IT-140

## The Course Template, Personal Repository, and Local Clone

The public course repository is:

`GC-STEM/it140-m2-assignment`

It is the **public course template** containing the starting assignment files.

The assignment README guides you through creating your own personal private repository from that course template.

That gives you three related copies:

1. **Public course repository on GitHub** — the course-provided starting point
2. **Your personal private GitHub repository** — stores commits you push
3. **A local clone of your personal repository** — normally `~/Repos/it140-m2-assignment`, where you work in VS Code

You normally do your work in the **local clone of your personal repository**.

Do not edit the public course template.

## Do Not Fork or Use This Template

GitHub may display **Fork** and **Use this template** controls on the public course repository.

For this assignment:

> **Do not select Fork or Use this template.**

The root README contains the supported setup workflow. Using a different GitHub creation path can interfere with later commands, troubleshooting, or automated checks.

## Create Your Personal Repository Only Once

You create the personal `it140-m2-assignment` repository only once.

When you return later:

* If the local clone exists on the device, open it.
* If your personal GitHub repository exists but the device does not have a local clone, clone the **existing personal repository**.
* Do not create a new repository from the public course template simply because you changed devices.

The root README contains current recovery and existing-repository guidance.

## Save Versus Commit Versus Push

These actions are related, but they are not the same.

### Save

Saving writes your current edits to the file on the device where you are working.

A saved file is not automatically backed up to GitHub.

### Commit

A **commit** records selected changes in the local Git repository.

A commit creates a point in the project's version history.

The assignment README identifies the student-editable files that should be staged and committed.

### Push

A **push** sends local commits to the GitHub repository connected to your clone.

After a successful push, your personal GitHub repository contains those committed changes.

A useful model is:

> **Edit → Save → Commit → Push**

## `git status`

The root README uses `git status` throughout the workflow.

`git status` helps you see whether files are:

* Modified
* Staged for a commit
* Untracked
* Already committed
* Ahead of or behind the remote repository

Read the output before running more Git commands.

## GitHub Push Is Not Assignment Submission

Pushing work to GitHub gives you an online copy of your repository history and can start automated checks.

It does **not** submit the assignment for grading.

The assignment workflow is:

> **Develop locally → save history and backup with Git/GitHub → review feedback → submit the required files in D2L Brightspace**

Always use the current Module Two Assignment Guidelines and Rubric and the root README to determine what must be submitted.

## GitHub Actions After a Push

If `name_age.py` changed, a push can start:

> **IT 140 Checks → Python program check**

That check can provide feedback about Python syntax, the provided acceptance tests, and basic code style.

A green check is **not a grade** and **not a Brightspace submission**.

See [[Testing and Debugging]] for how to interpret this feedback.

## Working on More Than One Device

Using one device for the assignment is the simplest and safest approach.

If you must switch devices, the important rule is:

> **Synchronize the same personal repository before and after the switch.**

Before leaving the first device, save, commit, and push current work.

On the other device, use the existing personal repository and synchronize from GitHub before editing.

If Git reports that a pull or push cannot be fast-forwarded, histories have diverged, or a merge is required, **stop making changes on both devices and get help**. Do not try random merge, reset, or force-push commands.

The exact tested commands remain in the root README.

## Keep Your Personal Repository Private

The supported setup workflow creates your assignment repository as **private**.

Keep graded work private unless current course policy or your instructor explicitly directs otherwise.

Do not post a complete graded solution in public Issues or Discussions.

## If Your Repository Already Exists or Is Damaged

Do not immediately delete your local folder or GitHub repository.

The current root README contains recovery guidance under **Get Help and Support**, including situations where:

* Your personal repository and local clone already exist
* Your personal GitHub repository exists but the current device has no local clone
* The local copy is damaged or confusing
* You intentionally want to start over while preserving existing work

Use the current section here rather than an old bookmarked recovery anchor:

https://github.com/GC-STEM/it140-m2-assignment#get-help-and-support

If you are unsure which copy contains your newest work, stop before deleting or renaming anything and ask for help.

## Before Submitting

Before submitting in Brightspace:

1. Save your files.
2. Follow the root README's commit and push workflow.
3. Confirm `git status` is consistent with your expected work.
4. Review the latest GitHub Actions feedback when applicable.
5. Submit the files identified by the current D2L instructions and repository README.

GitHub provides history, backup, and feedback. The files uploaded to D2L Brightspace are what enter the grading workflow.
