When submitting a PR, please follow the following.

1. Once you have started a task, create a new branch and draft PR explaining the task and referencing any issues that are relevant 

2. When committing changes, the formatter will run on all files that have been changed automatically, do not skip these

3. When pushing changes, the linter, test and docker build process will run, do not skip these, they should take less than two minutes

4. Before a draft PR is ready for review, please ensure you have merged the latest dev into the branch and fix any conflicts

5. When a draft is ready for review, keep it as a draft PR and request reviews. If changes are requested, please make these changes and request a review again.

6. When the draft PR is considered finished, please check the github actions to ensure all checks pass
  * Check that the linter passes with `npm run lint`
  * Check that all tests pass with `npm run test:packages`
  * Check that the docker build process passes with `npm run build-client`
  * You can run all of these checks together with `npm run check`

7. When all checks pass, convert the draft PR to an open PR and wait for it to be merged.

8. When merging a PR, please squash the commits

Thank you for your contributing :)

