# Javascript Style Guide

## Situations in which it use comments
* Description of a function
* Description of a block of code
* Logic loops
* Describing constant variables

Note: Comments should be above their respective target and there should be a space between the double slashes (//) and the message.

## Rules of whitespace
* Tabs will be used for indenting (one tab equals two spaces).
* There will be one line of white space between code blocks as well as between functions.
* No white space between code and header.
* There is one space between the keywords ```if, for, catch```, and similarly styled keywords and the following parenthesis.

## Naming
* Variable and functions must have regular and intuitive names.
* Camel case for everything except for file names which use underscores between words and no capitals.
* Magic numbers or strings (never changing variables) should be named in all caps.
* Single digit dates should be converted to double digits for file names.
*       Ex. 5-23-2021 -> 05-23-2021
* New branch names should use hyphens (-) and not underscores (_).

## Coding patterns to follow
* Functions that are related should be placed next to each other if possible, and if not possible, should be as close as possible
* The curly bracket follows stroustrup style. That is to say that the opening curly bracket goes at the end of the line and the closing curly bracket goes on its own line (Except if the statement is one line. In this case, the opening and closing brackets can be on the same line.).
* The if else and else statements get their own line (the previous closing bracket is on the line above).

# HTML Style Guide

* Tabs will be used for indentation (one tab equals two spaces).
* Indent html elements that are nested in another element.
* Keep HTML and CSS in separate files.
* Keep HTML and Javascript in separate files.
* Use one line of white space to section out blocks on code.
* Comments should be used to improve the readability of dense code.

# CSS Style Guide

* Group together css elements that are similar.
* No whitespace between css elements.

# Pull Request and Issue Style Guide
* There should be a concise (3-6 words), descriptive title.
* There must be a more in-depth summary in the description area.
* Appropriate labels should be attached (1-5 labels).
* All involved parties should be assigned to the pull request or issue.
* When merging into the ```main``` branch, a pull request is required and the description should be exist.
* When a pull request is open and in need of review, do not allow it to wait too long.
* Pull requests and issues should be in present tense.

# Committing
* Each commit should have a concise, descriptive summary of the change.
* The first letter of the commit should be capitalized
* The commit should be in present tense.
* If a commit introduces a new feature or fixes a bug, they should be as follows:
*        FEATURE: ........
*        BUG FIX: ........
* See an example in the [Build Process page](https://github.com/Max-Edelson/cse110-sp21-group16/wiki/Build-Process).

# Creating a new branch
* Ensure that there are no redundant branches.
* Separate words in the branch using a hyphen (-).

# Dates
* Dates should be in the form of MM-DD-YYYY