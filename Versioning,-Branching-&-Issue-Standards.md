# Versioning
Software releases of the website follow the following versioning scheme: YYYY.R.B

**YYYY** is the current year of the release. E.g. 2024

**R** represents the number of the release within a year. For example: the first release would be 1, second 2 etc.

**B** represents bugfixes that do not contain major breaking changes. For the first patch it would be 1, second patch 2 etc.

A full release could look something like: 2024.2.4

# Branching
The conference development team makes use of different branches to help with development. To make sure that every team member is on the same page, the following standard has been developed to help with naming your branches.

## Main
This is the main branch of the website. This contains the most recent working version of website code base. Merging to Main can only be done by administrators and an approved pull request.

## Development 
This is the branch where all new features are merged into. It is also the base branch from where a new branch is created. Merging back into development can only be done with an approved pull request. 

## Feature
When new features are to be added to the website a new feature branch must be created. The branch is named using the following naming scheme: **feature/#id-feature-description**

## Rework
Sometimes we need to rework old features or pages. For this so called 'rework' branches are created. They use the following naming scheme: **rework/#id-page-name**, **rework/#id-feature-name** or **rework/#id-feature-description**

## Bugfix
Bugfixes are also branched out from development. The branch is named using the following naming scheme: **bugfix/#id-bug-description**

---
# Issues
Issues can be categorised in a few ways. These categories are subject to change during the development process. In GitHub these are also called `Issue Types`.
The current types of issues are:

- Bug
- Feature
- Task

## Bug
When reporting a bug, please make use of the template that is offered when you click on `New issue`. Give the issue a concise title that conveys the issue you are trying to report. Fill in the bug report as precise as possible to make sure we can reproduce it on the acceptance environment.

## Feature
When creating a new request for a frontend feature, please make use of the provided `Frontend Feature request` template.

## Task
[WIP]






 


