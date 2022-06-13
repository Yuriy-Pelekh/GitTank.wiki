# Logging
### Verifying general GitTank log file
* Verify file name
* Check application started
* Log has a date stamp
* Log is readable 
* Log has info which repo is used while running command
* There is an Error type when app has crashed
* Log has detailed info about related error
* Log contains info when app is closed
* Log orderig.
### Verify repo log file
* Verify file name
* Log has timestamp 
* Log contains detailed info about each command in the current repo and status
* Log is readable
* Log is in JSON format
### Verify Errors log file
Verify file name
Log file contain only Errors
Error is recorded when the app has crashed
Log has a date stamp
Log has detailed info about related error

***
# Open terminal from the app
### Checklist for testing the terminal
* The terminal (currently, Git Bash) is opened after clicking the 'Terminal' button.
* The new terminal can be opened as many times as needed.
* The default repository's direction is opened at the start.
* Users can work in the terminal.
* The log is recorded in the general file after clicking on the 'Terminal' button.
* The terminal can be opened without an internet connection.
* The terminal can be opened when the user is unauthorized to repositories.
### Error conditions
* Git Bash is not installed on the PC.

***
# Enable GitTank Config from inside the app
### Checklist for testing the Settings window
* Clicking the 'Settings' button opens the Settings Window.
* On the Settings Window, there are all the required elements (the container for the list of repositories; 'Add', 'Remove', 'Save' buttons; 'Default Repository' and 'Default Branch' dropdowns):
* The Settings Window is responsive, the UI follows the defined standards.
* Clicking the 'Add' button opens the file navigator
   * What is the default first direction - Disk C.
   * If the file navigator was opened previously - the last direction is opened.
* Clicking the 'Select folder' button on the file navigator adds the folder to the list of repositories
   * Users cannot select the same folder a few times.
   * Do we need some validation? E.g., no folder is selected, the folder is not a git repository, the folder is a child of the git repository `IMPROVE`
* The list of repositories:
   * Correct repository name and path show up.
   * The checkbox against the newly added repository is checked.
   * Users can check and uncheck the checkbox.
* Checking the 'Default Repository' dropdown:
   * All added repositories appear in the dropdown.
   * Do we need a placeholder, e.g., 'Select one'? `IMPROVE`
* Checking the 'Default Branch' dropdown:
   * All branches from the selected Default Repository appear in the dropdown.  Only local or remote too? `QUESTION`
   * All newly created branches appear in the dropdown.
   * Do we need a placeholder, e.g., 'Select one'? `IMPROVE`
* Check the 'Remove' button: 
   * The button clears all selected repositories from the list and dropdown.
   * If the removed repository was selected as a default - the values in dropdowns should be cleared (a placeholder should be selected)? `IMPROVE`
   * The button does not clear unselected repositories.
   * Bulk delete `IMPROVE`
* All changes are saved only after clicking the 'Save' button
   * The settings cannot be saved with no repository selected
   * Add an asterisk to the repository and branch `IMPROVE`
* The Settings Window should work without an internet connection, without git.

***
# Separate pull, push, other commands (old logic)
### Checklist for testing each command
* The correct command is executed for all repositories.
* The button is inactive while the action is running.
* The main window with logs is cleared before running the new command.
* Each log has correct information: command, repository, details, status with duration and timestamp.
* The app does not crash due to error conditions, the correct errors display.
### Additional checklist for the 'Create branch' button:
* The new dialog window is opened after clicking the button.
* All required elements display on the window ('Branch name' text field; 'Create' and 'Cancel' buttons).
* The main window is disabled until the 'Create branch' is closed.
* Validation for the text field (for the future): `QUESTION`
   * empty field;
   * length limitation;
   * spaces;
   * special characters;
   * uniqueness.
### Common error conditions:
* No internet connection
* User is unauthorized
* Git is not installed on the device
* Invalid settings
* No connection between the remote and local repository
* Not a git repository

***
# Parallel execution for commands across repos
### Checklist for testing multi-threading
* The tab for each repository exists.
* All buttons are inactive while the action is running.
* The action is running simultaneously in all repositories (start at the same time).
* The message(s) only about the respective repository shows up on the tab.
* The logs for each repository are displayed correctly (git command, details, status with duration, and timestamp).