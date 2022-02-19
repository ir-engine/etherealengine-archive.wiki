## PR QA
- mark PR as done
- reviewer does manual QA locally & code review
- code gets merged to dev branch
- multiple reviewers do manual QA in dev deployment
- mark issue as done


## Release Process
- Merge dev into qat & ensure it passes
- Create new release https://github.com/XRFoundation/XREngine/releases
- Click `Draft a new release`
- Click `Choose a tag`, then in the text box that says 'Find or create a tag', enter the version number in the format `v1.0.0` The leading v is required. Make sure to click the option `Create new tag: v<version>` on publish that appears underneath the text box.
* Put `v<version>` into the Release title text box
* Click `Publish release`, and it should succeed
* Wait a couple of minutes, and there should be a PR that bumps the version number in all the packages. Merge this into dev.
* To push to master, just make a PR to merge dev into master. Make sure to change from squash and merge to Create a merge commit if squash is selected when merging 



