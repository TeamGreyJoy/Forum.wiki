# General workflow

This document defines all **mandatory** clauses in the whole working process (hereinafter called "**workflow**") either they are permissions (hereinafter called "**MUST**") or prohibitions (hereinafter called "**MUST NOT**").

All clauses that are not described in the document **are up to the contributor's consciousness** or could be a **subject of a discussion** which later will result as a description here.

The point of the document is to** make the workflow standartized, easier, clear and to eliminate debates** amongst the team members (hereinafter called "**member(s)**").

## General Project Management workflow

- The project **MUST** implement an iterative PM methodology.
- Each iteration (hereinafter called "**Sprint**") **MUST** last 2 days
- The initial Sprint **MUST** be a **research and setup** phase
- Each other **Sprint MUST** begin with a [Planning](http://en.wikipedia.org/wiki/Planning) where the work to be done is selected and respective tasks are created.
- Tasks **could initially be unassigned** and staying in the **issues pool,** but **MUST** have an assignee and a resolution until the end of the Sprint (**one could self-assig**n a task instead of wait a work to be allocated)
- The second (and last) day of the **Sprint** a [pseudo-daily meeting](http://en.wikipedia.org/wiki/Stand-up_meeting) **MUST** be done where each member documents (in skype, wiki...) what he has done, what he will do and whether there are obstacles for him/her to finish the Sprint.
- At the end of the **Sprint**, a [Sprint Retrospective](http://www.mountaingoatsoftware.com/agile/scrum/sprint-retrospective) **MUST** be done in order to improve the **work quality**

## Technical Project Management workflow

- Each **Sprint MUST** be added as a **milestone** in github issues
- Each **Sprint MUST** be limited for **2 days**
- Each task from a **Sprint MUST** be added to the respective **milestone**
- A **Sprint** limit **MUST NOT** be extended if its work is not done. Instead a **next Sprint MUS**T be created and the work **MUST** be rescheduled for it.
- When commiting, the member **MUST** include the **task id** in the commit message. E.g. "#6 - creating answers box".
- There **MUST NOT** be any commits without a task id. If there is no task for certain commit, the member **MUST** create and self-assign task for the current sprint before commit.
- If, for some reason, a member forgot the task id in the commit message, one **MUST** later link it in the comments mentioning the commit hash e.g. "**b3a514388718ea546adbaf60153aa61a0b2baf61**". The commit hashes can be found in [Commits](https://github.com/TeamGreyJoy/Forum/commits/master) section.
- When a member finishes all work for certain task, one **MUST** mark it as **Closed**
- When a sprint ends all non-closed issues **MUST** be _rescheduled OR revoked_ (e.g. closed with a comment 'Won't fix'), then it **MUST** be marked as closed, afterwards a new Sprint with incremented number **MUST** be created.

## Version control workflow

- Each member **MUST** commit only in the "**master**" branch
- A member **MUST NOT** commit code for tasks assigned to anyone else. Instead one **MUST **either self-assign the task or self-create a new task.
- A member **MUST NOT** commit obvious non-working code
- A member **MUST** use Git as VCS and Git bash as Client
- A member **MUST NOT** commit irrelevant files, for instance IDE metadata (e.g. folders .idea; .nbproject...). Use [gitignore](https://help.github.com/articles/ignoring-files/) to avoid this.
- A member **MUST** commit code only for that task. So if one has done work for 3 tasks, first "**git add**" only the files for the first task, commit, then add files for second task, commit, etc... then push.
- A member **should** update its working copy regularly and **MUST** update it **before** any "**git commit**" attempt.

It typically looks like:

1. git pull origin master
2. Start working on an issue
3. Finish work
4. git pull origin master
5. git add myfile.js
6. git commit -m "#x - ...."
7. git push origin master

## Raising bugs

- When raising a bug to another member one **MUST** mark as assignee the person responsible for the respective feature
- If more than the half sprint is passed, the bug **MUST NOT** be scheduled for the current sprint. Reschedule for a next sprint.
- The bug report **MUST** consist of the follow **three** simple statements. Steps to reproduce; Expected result; Actual result;
- The bug **MUST** be verified by the author of the task, when the assignee marks the task as closed.


**In few words a simple task workflow is:**

**Sprint starts -> Tasks are planned -> Tasks are created -> A task is assigned -> A work for the task starts -> Working copy update (pull) -> The work has finished -> A commit is made referencing the task id -> Task is closed**

----

**A bug is raised -> The bug is scheduled -> Assigned -> Work starts -> Pull -> Finish -> Commit (task id) -> Close -> Verify -> Either comment with "Verified" or reopen if it is still bugged**



