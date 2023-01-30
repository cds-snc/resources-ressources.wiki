# Creating Pull Requests
To open a Pull Request, make sure you are merging your PR into the `staging` branch.

Before merging:

- Make sure your PR is **passing**
- It is **highly recommended** to ask for a PR Review before merging.
- AWS Amplify will create a PR Preview URL for your changes. Take note that it is _not currently possible_ to test the language switcher on this preview URL.
- Once approvals are in place, **squash your commits** and merge the branch into staging


# Creating Releases
[draft]
To create a release, open a pull request to merge `staging` into `main`, using the release template.

[Here is a link you can use to start the Relase PR](https://github.com/cds-snc/resources-ressources/compare/main...staging?template=release_template.md) for your own convenience, it's prepopulated with the branches and release template.