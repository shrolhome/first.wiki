# Git instruction
Lera Kos edited this page on May 10, 2022 · [8 revisions](https://github.com/IT-Academy-Social-Projects-KRV/CMIYC/wiki/Git-instruction/_history)
Naming of branches:
feature_numberOfTask_ShortNameOfTask_DeveloperName
bugfix_numberOfTask_ShortNameOfTask_DeveloperName
# Card
Do not fix the errors when you do feature task and it not depends for your feature. Create new task for this error.
When you do big or important task create documentation of it (add to README.md file).
When card is closed as a result it should have (one of this variants):
merged pull request
# links
presentation
short conclusion at the comments for this task.
You mustn't close empty card.

# Desk
When you choose task, add yourself at Assignees
When you start working with task, it must be in the column InProgress.
When you done task, it must be in the column Review in Progress
When Review approved card must be in the column Reviewer approved
When you finish working with task you should click on Close issue button (at the bottom of card) and your card should be in the column Done.
image

# Pull request
Settings
Settings in the right part of Pull Request.

When you create Pull Request you should add:

reviewers - people who should check your code (better 3)
assignees - yourself
labels - your team
image

After you created Pull Request you should add:

development - your card (issue)
image

How to review
Click Add your review. image

Firstly you should pull this branch to your local repository and run project. To copy name of branch click button with 2 rectangles. image

Commands to copy and run project:

git checkout main 
git pull
git checkout branch_name
run project
Comment:

To comment some string of code, you should click +, add your comment and Start a Review. image
Your comment with code will be on the main page of card, after commits. image
Assigner can start discussion with you and when all resolved click Resolve conversation. image
Approve:

When all great you should click on review changes, select approve and click Submit review. image