## Things to Remember While Opening an Issue

* First of all, try to avoid opening duplicate Issues. There is a filter/search bar at the top of Issues section.
* Write a clear and short title. Give details (if any) in the description.
* Add labels (details below).
* Add assignees. (**NOTE:** The teacher and the assistants are also shown in the assignee list. So, do **NOT** blindly select everyone in that list while opening an Issue which is related to every group member.)

Detailed information about **Issues** can be found [here](https://guides.github.com/features/issues/).


## Labels and Their Intended Meanings

### Priority Labels

* `priortiy:urgent`
* `priortiy:high`
* `priortiy:medium`
* `priortiy:low`

***

### Relation Labels

#### Project Related

* `relation:api` The Issue is related to the API parts of the project.
* `relation:back-end` The Issue is related to the back-end parts of the project.
* `relation:front-end` The Issue is related to the front-end parts of the project.
* `relation:documentation` The Issue is related to the documentation (e.g. _README_) parts of the project.
* `relation:test` The Issue is related to the test parts of the project.

#### Non-Project Related
* `relation:wiki` The Issue is related to the Wiki section of the repository.

***

### Status Labels
* `status:not-started` No action has been taken for the Issue yet.
* `status:in-progress` Assignees of the Issue started to work on it.
* `status:needs-review` Assignees of the Issue need a review for the Issue.
* `status:completed` Assignees of the Issue solved it. This is generally shows that the Issue should be closed.
* `status:invalid` The Issue is not related to anyting about the project or the repository. (e.g. _It was opened as a mistake._)
* `status:duplicate` Another Issue for the purpose of this one has already been opened (and maybe has been closed).
* `status:wontfix` The assignee of the Issue refuses to fix the specified bug/error.

#### Lifecycle of an Issue
* When a new Issue is opened, it should be given `status:not-started` label.
* When an assignee of the Issue starts to work on it, (s)he should update the Issue with `status:in-progress`. This step might be unnecessary if the working on the Issue will take a short time. However, if the working on the Issue will take a long time, updating the Issue with this label will be an indication for other group members that the assignee started to work on the Issue.
* When an Issue is closed, it should be updated with one of `status:completed`, `status:invalid`, `status:duplicate` or `status:wontfix`.

**NOTE:** There should **NOT** be more than one `status` label at any time on an Issue.

#### Closing an Issue with a Commit
Try to avoid closing a **project-related** Issue by hand, if it is **NOT** one of `invalid`, `duplicate` and `wontfix`. Instead, refer to the Issue in your commit message with the keyword `Fix`. (Read the section titled **References** [here](https://guides.github.com/features/issues/#notifications).) Doing so will automatically close the Issue **when** your commit is merged into `master` branch. After you solved the Issue on a separate branch, don't forget to update the Issue with label `status:completed`.

***

### Type Labels
* `type:bug` There is a bug in the specified part(s) of the project.
* `type:enhancement` Some enhancement needs to be (or will be) done to the specified part(s) of the project.
* `type:new-feature` A new feature needs to be (or will be) designed/implemented in the project.
* `type:project-task` A task which is related to the project but isn't suitable for `type` labels above.
* `type:question` A question about the project or the repository related part(s).
* `type:suggestion` A suggestion about the project or the repository related part(s).
* `type:non-project-task` A task which is not related to the project. (e.g. _Opening a Wiki page for a meeting note_)