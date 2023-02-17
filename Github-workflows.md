# How to: Create a pull request

> **STEP 1: Conduct pre-merge checks**
* Ensure your branch is merging into the `staging` branch.
* Ensure your PR passes all Github checks.
* Review the generated AWS Amplify preview site.\
_Note: Language toggle not supported in this preview_
<br>

> **STEP 2: Request review**
* Request a PR review from a team member\
_Note: not mandatory, but it's best practice_
<br>

> **FINAL STEP: Merge branch into staging**
* Click **Squash and merge**, to merge your branch into the `staging` branch.\
_Hint: If you don't see **Squash and merge**, click the dropdown arrow._
<br>
<br>


# How to: Create a release

> **STEP 1: Create a release pull request**\
[**Create a Release Pull Request**](https://github.com/cds-snc/resources-ressources/compare/main...staging?template=release_template.md) - use this for your own convenience, it's prepopulated with the branches and release template.
* Create a pull request\
_Note: Ensure "base:`main` <- compare:`staging`" aka "into `main` from `staging`"_
* Set release subject\
_Format: `[Release] <Descriptive title>`_

The release template has some handy information, including links to test out the changes scheduled for release.

I find it useful to update the tag instructions with the new version number as well:
```
git tag -a vx.x.x -m "<Descriptive title listing the changes to be released>"
git push --tags
```
> **STEP 2: Prepare release notes**\
via the [Releases](https://github.com/cds-snc/resources-ressources/releases) page
* Click **Draft a new release**
* Write what's "New and improved" and "fixes"
<br>

> **STEP 3: Obtain approvals**\
via the pull request page
* Request reviews from team members.
* Wait for approvals.
<br>


> **STEP 4: Merge staging into main**\
via the pull request page
* Click **Create a merge commit** to merge\
_Important: Do not merge using **Squash and merge**_
<br>

> **STEP 5: Tag the pull request**\
via Mac Terminal
* Run:
```
git tag -a <version number> -m <description>
```
_Version number format: `vX.X.X`_
* Then, run
```
git push --tags
```
<br>

> **STEP 6: Publish the release notes**
*Update the drafted release notes by linking it to the correct tag and publish the release
<br>

> **FINAL STEP: Tidy up**

* Check everything
* Status monitors
* Send an update on slack