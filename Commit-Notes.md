## Commit Message Convention
Here are the things to remember while writing a commit message for a coherent commit (message) history.
* _Will be updated._
* _Will be updated._

## Closing Issues via Commit Messages
Including one of the following keywords with `#<issue_id>` in a commit message (either in the title or the description) will automatically close the issue **_when_** the commit is merged into the default branch (which is `master` in our repo).

* `close`, `closes`, `closed`
* `fix`, `fixes`, `fixed`
* `resolve`, `resolves`, `resolved`

### Some examples from [here](https://help.github.com/articles/closing-issues-using-keywords/):

> A commit message with `Fixes #45` will close issue 45 in that repository once the commit is merged into the default branch.

> To close multiple issues, preface each issue reference with one of the above keywords. You must use the keyword before each issue you reference for the keyword to work.
> For example, `This closes #34, closes #23, and closes #42` would close issues #34, #23 and #42 in the repository.

#### It is important to close Issues that are related to the project via commit messages instead of closing them by hand. Consider the following example scenario:

* An Issue (say `#8`) is opened (with label `status:not-started`) which states that there is a bug in some part of the project.
* The assignee creates a new branch (say `B`) (or checks out to an existing branch other than `master`) to work on the Issue. (And updates the Issue with label `status:in-progress` to tell that the Issue is being worked on.)
* Here are 2 different paths:
  1. The assignee fixes the bug in branch `B` and pushes changes to the central repository (to branch `B`). Then, (s)he updates the Issue with label `status:completed` to tell that the Issue is solved. Then, _closes the Issue by hand_.
  2. The assignee fixes the bug in branch `B`, _adds a commit message containing `Fix #8`_ and pushes changes to the central repository. Then, (s)he updates the Issue with label `status:completed` to tell that the Issue is solved.
* In path (i), people will assume that the current `master` branch is bug-free since they see `Issue #8` as solved and closed. In fact, the fix to `Issue #8` exists only in branch `B`, it is not in `master` branch yet.
* In path (ii), GitHub automatically adds a message to `Issue #8` which states that _the Issue has been solved in a commit (in branch `B`) and will be closed once that commit is merged into `master` branch_. So, people will know that the current `master` branch does not contain the fix to `Issue #8`.

#### So, it is advised to follow path (ii) while dealing with the Issues that are related to the project.