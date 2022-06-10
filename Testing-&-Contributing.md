## Submitting a PR

### Testing
- install the [XREngine-development-test-suite](https://github.com/XRFoundation/XREngine-development-test-suite) project
- ensure all tests pass with `npm run check`. this will run the following:
  - `npm run lint` - checks for formatting errors
  - `npm run check-errors` - checks for typescript errors
  - `npm run test` - runs unit and integration tests
  - `npm run test-e2e` - runs end to end tests (with puppeteer and the test bot)
  - `npm run build-client` - runs the vite build process


### Pull Request Process
- push changes to a branch or fork, and make a **DRAFT PR**
- once an XRFoundation core contributor has signed off on the PR, reviewers will be assigned
- once reviewers have been assigned, mark PR as done
- reviewer does manual QA locally & code review
- code gets merged to dev branch
- multiple reviewers do manual QA in dev deployment
- mark issue as done

