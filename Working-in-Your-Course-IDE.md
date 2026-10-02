# Working in Your Course IDE

An integrated development environment (IDE) brings together tools used to create software.

In IT 140, you use Visual Studio Code (VS Code) as the main editor and interface for your course development environment.

> This page is a reference, not a setup guide. You should already have completed the Module One Setup Tasks before beginning the Module Two Assignment.

If your course IDE is not configured or verified, return to:

https://github.com/GC-STEM/it140-m1-setup-tasks

## Work in Your Personal Repository

The public `GC-STEM/it140-m2-assignment` repository is the course template.

The root README tells you how to create a **personal private GitHub repository** and local clone. In VS Code, open the local clone of **your personal repository**, normally:

`~/Repos/it140-m2-assignment`

Do not edit the public course template, and do not use GitHub's **Fork** or **Use this template** buttons.

See [[Git and GitHub During the Assignment]] for the full repository model.

## Open the Assignment as a Folder

Open the complete `it140-m2-assignment` folder in VS Code rather than opening individual files from unrelated locations.

The repository should appear as the top-level folder in the Explorer. This matters because the assignment uses related files in `Part-A`, `Part-B`, and their subfolders.

Top-level assignment instructions:

https://github.com/GC-STEM/it140-m2-assignment

## Workspace Trust and Restricted Mode

VS Code can open an unfamiliar folder in **Restricted Mode**. Restricted Mode can limit extensions and workspace features.

If you completed Module One setup, your course `Repos` folder should normally already be trusted.

If this assignment opens in Restricted Mode:

1. Follow the **Workspace Trust** instructions in the current root README.
2. Trust the course `Repos` folder rather than only this one assignment folder.
3. Confirm that VS Code leaves Restricted Mode before relying on course extensions or workspace settings.

Do not trust unrelated folders or disable VS Code security features simply to remove a warning.

## Recommended Course Extensions

The repository includes `.vscode/extensions.json` recommendations. These help VS Code identify course-supported extensions for the workspace.

Important Python-related capabilities include:

* **Pylance** — completion suggestions, parameter information, navigation, and language analysis
* **Ruff** — code-quality and formatting feedback
* **Python Debugger** — debugging support
* **Python Environments** — environment identification and management support

The course also uses extensions for Markdown, Draw.io, pseudocode, spelling, and supported document viewing.

If expected extensions appear unavailable, first confirm that the folder is trusted and that Module One setup completed successfully.

## Explorer

The Explorer displays the files and folders in your open workspace.

You can use it to move among:

* README files
* The SDW
* SRS and SDD files
* Flowchart and pseudocode
* Python source code
* Test files
* The Part B reflection

The Explorer helps you see that a software project can contain much more than one `.py` file.

### File Paths Matter

Two files can have the same name in different folders.

For example, this repository contains several `README.md` files. Each README explains the folder it is stored in.

When instructions give a path such as:

`Part-A/src/name_age.py`

follow the complete path rather than searching only for `name_age.py`.

## Editor

The Editor is the main area where you read and modify files.

VS Code changes what it displays based on the file type. For example:

* `.py` files are Python source code.
* `.md` files are Markdown text.
* `.drawio` files can open as diagrams when the course extension is available.
* `.pseudo` files contain course pseudocode.

Part B asks you to notice IDE features that helped while you worked. The Editor is a good place to begin observing those features.

## Markdown Preview

README files, the SDW, SRS, SDD, and Part B reflection use Markdown.

Markdown is plain text that can be displayed as formatted headings, lists, links, code, tables, and other document elements.

Preview is useful because you can:

* Read headings and lists more easily
* Follow links
* View formatted code blocks
* See how your Part B reflection will render

For general Markdown help:

https://github.com/GC-STEM/it140-m1-setup-tasks/wiki/Explore-Your-Course-IDE

## Side-by-Side Work

VS Code can display more than one editor at a time.

For Module Two, side-by-side views can help you compare related information, such as:

* SRS and SDW
* SDD and flowchart
* Pseudocode and `name_age.py`
* Part B instructions and `ide_features.md`
* Markdown source and Markdown Preview

## Integrated Terminal

The integrated terminal lets you run command-line tools without leaving VS Code.

The assignment uses it for tasks such as:

* Checking GitHub authentication
* Working with your personal repository
* Running Git commands
* Running Python
* Optionally running the provided automated tests

Open it from:

> **Terminal → New Terminal**

### Windows: Use Git Bash for README Bash Blocks

The root README uses cross-platform command blocks labeled `bash`.

On Windows, run those `bash` blocks in **Git Bash**, not PowerShell or Command Prompt.

This keeps the same path and shell syntax working across Windows, macOS, Linux, and the CVD.

## Running a Python Program

During Construct and Test, you will run:

`Part-A/src/name_age.py`

Use the method identified by the assignment instructions and your configured course IDE.

When the program runs, pay attention to:

1. **Input** — what the program asks you to enter.
2. **Processing** — what the program does with the data.
3. **Output** — what the program displays.

If Python reports an error, read the error message before changing code. See [[Testing and Debugging]].

## Syntax Highlighting, Completion, and Problems

VS Code and its Python support can help you read and work with code through features such as:

* Syntax highlighting
* Completion suggestions
* Parameter information
* Underlines and diagnostic messages
* The Problems panel
* Indentation guides

These are development aids. They do not prove that a program is correct.

If you accept an outside or AI-assisted code suggestion that contributes to your work, follow the assignment's source and acknowledgement requirements. See [[Sources, Citations, and AI Use]].

## Draw.io Integration

The Design phase includes:

`Part-A/design/2-3_flowchart.drawio`

The course IDE includes Draw.io support so the diagram can be viewed in VS Code and compared with the SDD and pseudocode.

The flowchart is a provided reference file. Do not change it unless current assignment instructions tell you to do so.

## Source Control

VS Code includes a Source Control view for Git repositories.

The assignment README provides the supported terminal workflow for committing and pushing your work. You do not need to master every Source Control feature during Module Two.

The important distinction is:

> **Save** updates a file on your current device.  
> **Commit** records selected changes in the local Git repository.  
> **Push** sends committed changes to your personal GitHub repository.

See [[Git and GitHub During the Assignment]].

## GitHub Actions Is Separate from the Editor

After you push changes, GitHub may run **IT 140 Checks** online. For Module Two, a changed Python program can trigger the **Python program check**.

You review that feedback in the **Actions** tab of your personal GitHub repository. It is separate from VS Code's Problems panel and from local test output.

See [[Testing and Debugging]].

## IDE Features to Notice During Part A

Part B asks you to identify three IDE features that helped make programming easier or more effective.

During Part A, notice features that help you:

* Navigate files
* Read technical documents
* Understand code
* Write code
* Maintain indentation
* Find errors or warnings
* Run the program
* Run commands
* View diagrams
* Test or debug
* Organize project work

Part B instructions:

https://github.com/GC-STEM/it140-m2-assignment/blob/main/Part-B/README.md

## If the IDE Is Not Working

First identify whether the problem is:

* A Module Two assignment/repository problem
* A Git or GitHub workflow problem
* A Python program problem
* A course IDE setup/configuration problem

For setup or configuration problems, return to:

https://github.com/GC-STEM/it140-m1-setup-tasks/wiki/Setup-Problems-and-Support

For assignment-specific troubleshooting, see [[Assignment Problems and Support]].
