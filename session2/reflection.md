# Session 2 Reflection

## Q1. How do Issues and pull requests support change control?
The Issue records the reason for the change and the acceptance criteria. The pull request shows the real change and keeps the review discussion. I wrote "Closes #1" in my pull request, so GitHub linked it to the Issue and closed the Issue after the merge. This way, anyone can see why a change was made, who checked it, and when it was merged.

## Q2. Why did the conflict happen, and how can a team reduce conflicts?
In Part 4, branch-a and branch-b both started from the same commit. Both changed the same line in conflict-demo.md, one to staging and one to production. Git could not choose, so I had to choose the final text myself. A team can reduce conflicts by running git pull often, using small branches, and working on different files.

## Q3. What would be lost without a pull request?
Without a pull request, nobody reviews the change before it goes into main. A wrong change could go into main directly. There would also be no record of the reason for the change and no discussion. It would be hard to find out later why the file was changed.
