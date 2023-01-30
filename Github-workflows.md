# Creating Pull Requests
To open a Pull Request, make sure you are merging your PR into the `staging` branch.

Before merging:

- Make sure your PR is **passing**
- It is **highly recommended** to ask for a PR Review before merging.
- AWS Amplify will create a PR Preview URL for your changes. Take note that it is _not currently possible_ to test the language switcher on this preview URL.
- Once approvals are in place, **squash your commits** and merge the branch into staging


# Creating Releases
_[draft]_


[**Create a Release Pull Request**](https://github.com/cds-snc/resources-ressources/compare/main...staging?template=release_template.md) - use this for your own convenience, it's prepopulated with the branches and release template.


To create a release, you will first have to create a pull request to merge `staging` into `main`, using the release template. The link above makes it easy for you to do so.

The release template has some handy information, including links to test out the changes scheduled for release.

Use the following format for the subject of your PR:
`[RELEASE] <Descriptive title listing the changes to be released>`

I find it useful to update the tag instructions with the new version number as well:
```
git tag -a vx.x.x -m "<Descriptive title listing the changes to be released>"
git push --tags
```
