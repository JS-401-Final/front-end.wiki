# [Trello](https://trello.com/b/neu8e0iU/case-hawk)

- Create a Card for each Task, using the title format: `Feature :: Task :: Time estimate`
  - e.g. `Case :: Detail view :: 1.5`
  - Write a short description specifying details of the task
  - Tag card with applicable labels
  - Attach team members working on the task
- Move card from `Backlog` to `In Progress` during feature implementation
- Move card from `In Progress` to `Completed` after associated Pull Request has been merged into Development

# Repository Branches

### Feature branches
- Development will occur on feature branches using the following naming convention:
  - `featureName-taskName` (e.g. `case-detailView`)

### `development` branch
- When a feature has been implemented, submit a Pull Request to the `development` branch
  - Request code reviews from at least 2 team members outside those implementing the current feature
  - Once reviewed and approved, a Lead will merge the PR
- This branch contains volatile code -- merges may cause unexpected bugs and broken features
  - When tests fail, the authors of both the broken tests and the breaking feature must communicate required fixes and distribute tasks accordingly

### `staging` branch
- Once per day, a snapshot of the `development` branch will be merged into `staging` via Pull Request
  - Code reviewers must include at least one Instructor
- This branch should contain feature-stable code -- unit tests should all pass, although end-to-end tests may still have bugs
- Each feature must be properly documented and tested

### `master` branch
- Fully stable and feature-complete
- All tests pass with no lint errors
- Fully documented
- Updated README
- Automatic deployment

