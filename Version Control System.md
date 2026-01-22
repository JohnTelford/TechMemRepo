# Version Control System

[Vcs](https://git-scm.com/book)

[GitHub Desktop](https://docs.github.com/en/desktop)
pwd

In GitHub Desktop, the commit **Summary** is the short title of the change, and the **Description** is an optional, longer explanation that adds context.[1][2]

## Where summary and description appear

- At the bottom left of GitHub Desktop, the top field is **Summary** (single line); below it is **Description** (multi-line text box).[2]
- The Summary becomes the commit title you see in history; the Description becomes the body shown when you open that commit.[3][2]

## How to read the Summary

- Treat the Summary as a concise label that answers “What changed?” in about 50 characters, usually in imperative mood (for example, “Add search to header”).[4][2]
- When scanning the commit list, use the Summary to quickly understand the main purpose of each commit without opening the diff.[3]

## How to read the Description

- Use the Description to understand **why** the change was made, any important design decisions, and extra details that do not fit in the Summary.[5][2]
- When reviewing someone else’s commit, read the Description before the diff to see intent and context, then use the diff to check that the code matches that intent.[6][3]

## Practical reading tips

- If the Summary is clear but the change seems large, always expand the commit to read the Description for rationale, links to issues, or breaking-change notes.[2][5]
- If a commit has no Description, rely more on the Summary plus the file/diff view; consider encouraging collaborators to add descriptions for complex changes.[6][3]

[1](https://stackoverflow.com/questions/36369602/what-is-the-difference-between-summary-and-description-in-github-desktop/36369627)
[2](https://docs.github.com/en/enterprise-server@3.13/desktop/making-changes-in-a-branch/committing-and-reviewing-changes-to-your-project-in-github-desktop)
[3](https://docs.github.com/en/pull-requests/committing-changes-to-your-project/creating-and-editing-commits/about-commits)
[4](https://hslguides.med.nyu.edu/c.php?g=1429737&p=10610735)
[5](https://www.geeksforgeeks.org/git/how-to-write-good-commit-messages-in-github/)
[6](https://gist.github.com/mrliptontea/4e594492147d71ccc69571ae16dd0e7c)
[7](https://beantin.net/the-hidden-curves-of-the-gartner-hype-cycle/?utm_source=perplexity)
[8](https://docs.github.com/en/desktop/making-changes-in-a-branch/committing-and-reviewing-changes-to-your-project-in-github-desktop)
[9](https://gist.github.com/lisawolderiksen/a7b99d94c92c6671181611be1641c733)
[10](https://docs.github.com/en/enterprise-server@3.10/desktop/making-changes-in-a-branch/committing-and-reviewing-changes-to-your-project-in-github-desktop)
[11](https://dev.to/hoangquochung1110/commit-message-with-title-and-body-with-one-liner-git-command-2k90)