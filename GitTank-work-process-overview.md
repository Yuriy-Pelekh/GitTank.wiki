## Board columns:
* The first column 'Ideas' is the list of all ideas related to the product, not groomed and not prioritized yet. The first card in this column is the legend of labels.
* The second column 'Backlog' is the list of Stories that are prioritized to work, in the grooming stage, or already groomed.
* The next columns are different 'In Progress' steps and the last column is for Done issues.

## Working on the Story
### Devs:
1. Working on the Story:
* move the card on the board to the 'In Progress' column;
* create a dev branch from the main and attach the branch to the card;
* keep the dev branch up to date.
2. When the work is done:
* create a PR;
* add other devs and QAs as reviewers;
* attach the PR to the Story card on the board and move the card to the 'PR review' column;
* inform the team in the Slack channel that the PR is ready for review.
3. PR review:
* other devs review the PR, and leave the comments if changes are needed (start reviewing via 'Add your review' button in the top right corner);
* update the PR, and let the team know about updates;
* other devs review the PR, and approve if no changes are required.
4. Internal demo:
when the PR is approved by dev(s) move the card on the Trello board to the 'Internal demo' column;
schedule the meeting with QAs and demo the Story (invite other teammates as optional).
### QAs:
1. Preparing the environment:
* check on GitHub if the PR is approved by dev(s);
* pull the dev branch on the local machine;
* check if the dev branch is not behind the main branch;
   - if the dev branch is behind the main branch - update the dev branch;
   - if there are merge conflicts - reach the developer to resolve them.
2. Validating: 
* move the card on the Trello board to the 'Validating' column;
* log the defects (to the 'Backlog' column), and assign them to the appropriate dev;
* provide more info if needed;
* when testing is completed and there are open defects - move the Story to 'In Progress' column.

## Fixing defects
### Devs:
1. Fixing the defects:
* move the Defect to the 'In Progress' state;
* push the changes to the previous dev branch (?);
* move the Defect card to the 'PR review' column;
* repeat a-c steps for each defect.
2. PR review of defects:
* when all defects are fixed - move the Story card to the 'PR review' column.
* ask other dev to review the updated PR;
* if the PR is approved by dev(s) - move the Story and Defects cards to the 'Internal demo' column.
* Demo the fixes for QAs if needed.
### QAs:
1. Preparing the environment (repeat steps from the previous QA section).
2. Validate the defects:
* move the Defect to the 'Validating' column.
* if the Defect is fixed - move the defect to the 'Accepted' column;
* if no - let the dev know and move the Defect back to the 'In Progress' column.
3. Regression:
* when all found defects are closed - move the Story card to the 'Validating' column and do the regression of the area.
* if regression is done and all defects are closed - move the Story card to the 'Tested' column.
* Approve the PR on GitHub, so that it can be merged.

## External demo
1. Stories in the 'Tested' column are ready for the external demo:
   * How often do we need the external demos?
   - gather a few Stories for one demo
   OR
   - demo each Story as soon as it is completed
2. After the external demo Story is moved to the 'Accepted' column.