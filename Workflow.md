# Workflow

### Step 1 :

Get a task on the project's board.

### Step 2 : 

Create a branch from `dev`.

Example : git checkout -b [TYPE]/[TASK NAME]

Possible types:
- feature
- hotfix
- bugfix
- experimental

### Step 3 :

When the work is done, make a pull request on dev and assign at least 2 reviewers.

### Step 4 :

If changes are asked, back to step 3.

Else merge on dev.

## Commit norm:
[TYPE] CATEGORY : message

Possible types:
- ADD : add
- FIX : correction
- REM : deletion

Example: [ADD] Encoder: new function to encode files in the IEncoder class