# Welcome to the LAST_issues wiki! #

The purpose of this repository is to describe and track all sorts of problems encountered in LAST, like plant/system issues, hardware failures, software bugs.

(For AstroPack/pipeline related bugs use the <a href="https://github.com/EranOfek/AstroPack/issues">AstroPack issues</a> tracker instead).

For software issues unambiguously related to one of the other repos (e.g. [LAST_OCS](https://github.com/PolishookDavid/LAST_OCS), [LAST_XerxesMount](https://github.com/EastEriq/LAST_XerxesMount), [LAST_QHYccd](https://github.com/EastEriq/https://github.com/EastEriq/LAST_XerxesMount), etc.), open the issue there. If uncertain, it is ok to open the issue here, someone will look at it and eventually transfer to the specific repository.

# Instructions:

## Whenever you encounter a problem with the operations of LAST

1. Search for an existing issue. Don't create duplicate issues just for that.
2. If an issue exists - add any new critical information you have. For example, if you are working on issue "*Focuser stuck*" - indicate the date and time you encountered a problem, and if how it was fixed. "*Me too*" reports are worth, because they help us tracking recurring problems which need treatment.
3. If an issue already exist and was closed, but you ran exactly into the same problem, reopen the issue, stating the new information.
4. If the issue does not exist, then open a new issue.
5. Give meaningful names to issues. For example "*mount problem*" is not explanatory; however, "*Mount 3 failed going home*" or "*mount 3 did not reach the requested target*" are good names. If the issue is specific of a particular piece of hardware e.g Mount 3 camera 2, say that explicitly in the title.  
6. If a problem appeared after some steps have been performed, describe them. If the mount didn't behave, for example, describe in which state and position it was, and what it should have done. If there are software error messages, copy them.
In general provide full information that enable to reproduce the problem, including computer name, git branch, the matlab commands given and in which sequence, etc.
7. Whenever an issue is or might be related to another one, **reference it**. The correct way to do it is to write in the ticket text **#** + issue number, e.g. [#1](https://github.com/blumzi/LAST_issues/issues/1) for issues in this repository, or the full url to the issue https://github.com/EastEriq/LAST_XerxesMount/issues/7 if on another repository.
8. Use [labels](https://github.com/blumzi/LAST_issues/issues/labels), wherever appropriate.

## For issue maintainers:

- Mark duplicates when found, and quote the duplicated issue #
- Set labels and assign the issue to who can take care of it, if relevant
- When committing code to the repos, which addresses an issue, **include the issue url** in the commit message. Github will recognize it
  across repos, and add a line of reference in the issue conversation. This is very useful for tracking changes!
- Close the issues which have been certainly resolved




