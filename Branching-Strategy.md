## Code push convention

Any pull request should be approved by at least an engineer and a code review should take place.

**Feature Development (Normal case)**

Create a new branch from the `develop` branch, this branch should be called, for example, if you are working for the story number `MD-005` your branch should be called: `feature/MD-005`.

**Hotfix**

Whenever we are dealing with production hotfixes, we are able to create a `hotfix/*` branch, where the `*` is the story number. This hotfix branch should be created from the `master` branch only whenever we are hotfixing from production. If we are hotfixing from `staging` or `testing` the branch should be create from the branch `develop` with the same naming convention.

**Release Updates**

If we want to do release updates, we should create a branch called `release/*`, where the `*` is the story number. This release branch is similar to a feature development.

A release branch is created from develop to master for the code to be pushed from staging/development into production.

tl;dr

Feature
- `feature/*`

Bugfix
- `bugfix/*`

Release
- `release/*`