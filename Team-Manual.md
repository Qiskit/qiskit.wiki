This document includes a collection of procedures and recommendations aiming at increasing the team efficiency while developing Qiskit Terra by evenly distributing the effort, avoiding duplication of work, making the most of team meetings, stabilizing the release cycle and improving issue tracking and project monitoring. The document extends and elaborates on the ETX Development Guidelines' workflow (latest revision by 26/07/2018) and its open for modification and further optimization.

## Workflow overview

For evolving the project, we use [GitHub](https://github.com/), the [GitHub Flow](https://guides.github.com/introduction/flow/), and the [Semantic Versioning](https://semver.org/).

We keep the conversations in the issues/pull requests. In this way, the historical decisions will remain in time. Private conversations tend to be forgotten. If something is agreed in a private conversation, one of the attendees should paste a summary in the issue.

## Issues

We should have an issue for each bug, feature request, question, ...

To manage and track the issues, we must use:

* **Labels**

  All the issues must have, at least, the three basic labels: type, status & priority.


* **Assignees**

  All the issues should have the people assigned to solve it. If you are working on an issue, assign it to yourself. If you know who is working on an issue, assign it to them.


* **Milestones & Projects**

  The issues should have a milestone or project associated.

Regardless of who creates an issue, the release manager must ensure all the issues are properly tracked by providing these things. Don't leave it for later; if many issues accumulate, managing them becomes tedious.

* **Backlog**

  Issues with no milestone are considered to be part of the backlog.

* **Priority**

  The foundation of prioritization is differentiation, be cautious when assigning higher priorities: if everything is high-priority, nothing is it. Issues with no priority are considered to be "medium priority". 

* **New issues**

  When creating an issue which introduces a breaking change or a feature request, expose the use case motivating the change and focus on the problem statement and the high-level solution. Avoid providing a specific implementation or opening a PR directly. Try to complete your written exposition with code samples, diagrams and pictures.

## Weekly issue review meeting

Once a week, the core team meets for an issue review. The goals of this meeting are:

1. Review the [version issues]() and PR of the current milestone, adjusting the due-date accordingly.
2. Review other issues and PR of the milestone and re-prioritize if needed.
3. Review new open issues and PR, label and prioritize them.
4. Perform housekeeping on old issues and PR.

With the help of the team, the **release manager** is in charge of performing the tracking actions such as labelling issues or determining who is assigned to the issues and pull requests.

## Milestones & Release Cycle

Our release cycle is not time driven but feature driven. This means that a new version is not released on a regular basis but when some important set of features is ready to be published.

Milestones are groups of issues with a due date that corresponds with a version. Milestones have version issues which are those strictly needed in order to release the new version.

After publishing a version, when the team plans the new one...

1. A new release manager is elected.
2. The stakeholders must decide the version issues: create them and label properly.
3. The stakeholders, in agreement with the engineering team, will estimate the due date.

The release manager will create a new milestone, set the due date, and link all the corresponding issues and pull requests to it.

Once the version issues have been completed, we can consider publishing a new version. Ideally, we should advance into a feature freeze stage focusing on polishing and bug/regression fixing before releasing the new version (see Releases, below).

## Pull requests

As the [GitHub Flow](https://guides.github.com/introduction/flow/) indicates, when you have new code in a branch and it's ready to be reviewed, you must create a new pull request over the master branch.

The title of the pull request should be descriptive and for humans, because you also should add this description in the CHANGELOG.md file under Unreleased section. The description must include the issue you're resolving. If that does not exist, create it first to split the problem from the solution.

When the pull request is created, code owners will be assigned as reviewers automatically but the one taking the review must assign herself as assignee. If someone else should be a reviewer, the owners of the repository should add it manually.

It seems obvious but, please, **don't approve your own changes**. Request another team mate to do it, prefer a code owner.

Now the reviewers must do a code review, which will lead to discussions and possible modifications.

In order to ease the reviewing tasks, **don't rebase nor modify the history of the PR after the first review has started**. To keep your code up to date with master, use merge instead of rebase.

When at least one approval from a reviewer (more depending on the project) and the possible continuous integration checks have passed correctly, the pull request can be merged. However, instead of simply merging, squash and merge in order to keep all modifications and merges in one single commit. The responsible of merging the PR is the last reviewer approving the PR.

Before merging, **tweak the comment so it provides meaningful information about the changes contained in the PR**.

## Releases

When it is necessary to release a new version, we must follow the Semantic Versioning and this process:

1. Create a new pull request
   * Title: Prepare release vMAJOR.MINOR.PATCH
   * Changes:
     * Update the the project version number.

       For example, the version of the package.json in JavaScript projects.

   * Update the CHANGELOG.md file: Move the content from the Unreleased section to a new version section as Keep a Changelog suggest.

2. Merge the pull request

   * All the GitHub checks must pass satisfactorily.

3. Publish a new GitHub release (/releases/new)

   * Version: vMAJOR.MINOR.PATCH

   * Title: Same as version

   * Description: Copy the content of the new version section from the CHANGELOG.md file.

4. Publish the version to the package manager (npm, pip, etc)

   * This step maybe we can automate it with Travis CI.


## Version issues, roadmap & epics

Version issues are those that without them, we can not release a new version. This does not mean a version must include only these issues; if more features are done prior to the completion of version issues, these will be released with the new version too.

Version issues use to be epics, i.e. big tasks with several sub-tasks. When you define an epic, you mark it with the proper label and keep track of the sub-tasks with a markdown check-list.

The sequence of version issues provides a high-level vision of the project roadmap.