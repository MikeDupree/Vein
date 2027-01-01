# Overview

- Projects: Stores information about the working dir of the ai workspace
- Task: Some request to be handled

## Project
Information about the project tasks are assigned to.
They store information such as working directory. This is the dir the ai agent is spawned from.

## Task
fields:
- Title
- Description
- createdAt
- Status: [New, Assigned, Pending, Complete, Error]

A task starts in `New`. A scheduler or event assigns an AI worker, moving it to `Assigned`.
If the worker needs an answer, it moves to `Pending`; Vein alerts the user and presents the question. Once the user responds, the task returns to `Assigned` and work continues.
The task may move between `Assigned` and `Pending` throughout execution. Successful work moves it to `Complete`. Execution failures or timeouts move it to `Error` for inspection.
