# Open mSupply Release Process

This is the process followed when creating a release. It's written out here as a knowledge sharing process really, those of you who do the releases will know most of this, though perhaps a checklist or reference is helpful.

## Checklist
Here's an outline of the steps to take when making a release. Think of this as your cheatsheet - for more information see the sections below

* [ ] Git fetch 
* [ ] Pull develop & main
* [ ] Merge develop into main
* [ ] (maybe) Bump the version in the root `package.json`
* [ ] Push the changes
* [ ] Add tag `git tag vX.Y.Z`
* [ ] Push tag `git push origin vX.Y.Z`
* [ ] Create android build
* [ ] Draft a new release on GitHub
* [ ] Edit details
* [ ] Upload assets
* [ ] Merge main into develop

## Branches overview
This is the branching strategy that we're using ([ref](https://github.com/mobify/branching-strategy/tree/master))

![image](https://github.com/msupply-foundation/open-msupply/assets/9192912/ddee302d-e3ff-430e-9e0a-c2c8d3cc7d32)

| Branch        | Protected? | Base Branch | Description    |
| :-------------|:-----------|:------------|:---------------|
| `main`      | YES        | N/A         | What is live in production (**stable**).<br/>A pull request is required to merge code into `main`. |
| `develop`     | YES        | `main`    | The latest state of development (**unstable**). |
| feature       | NO         | `develop`   | Cutting-edge features (**unstable**). These branches are used for any maintenance features / active development. |
| `release-vX.Y.Z` | NO      | `develop`    | A temporary release branch that follows the [semver](http://semver.org/) versioning. This is what is sent to UAT.<br/>A pull request is required to merge code into any `release-vX.Y.Z` branch. |
| `hotfix-*`    | NO         | `master`    | These are bug fixes against production.<br/>This is used because develop might have moved on from the last published state.<br/>Remember to merge this back into develop and any release branches. |

### Create and deploy a release
When it comes to release time, the process is as follows:

![image](https://github.com/msupply-foundation/open-msupply/assets/9192912/0ea2699b-fe7b-4e0b-86c5-b0c71ed2cbf4)

1. Merge `main` into `develop` to ensure the new release will contain the
   latest production code. This reduces the chance of a merge conflict during
   the release.

   ```
   $ git checkout develop
   $ git merge main
   ```

1. Create a new `release-vX.Y.Z` release branch off of `develop`.

   ```
   $ git checkout -b release-vX.Y.Z
   $ git push --set-upstream release-vX.Y.Z
   ```

1. From here, any bug fixes as a result of QA will go into the release branch

1. When the code is ready to release, navigate to the project on
   [Github](www.github.com) and open a pull request with the following branch
   settings:
   * Base: `main`
   * Compare: `release-vX.Y.Z`
   Update with details of the release

1. At some point in the checklist you will merge the release branch into `main`.
   You can do this by using the "Merge pull request" button on the release PR.

1. Now you are ready to create the actual release. Navigate to the project page
   on Github and draft a new release with the following settings:
   * Tag version: `vX.Y.Z`
   * Target: `master`
   * Release title: `Release vX.Y.Z`
   * Description: Include a high-level list of things changed in this release.
   Click `Publish release`.

1. Merge the `release-vX.Y.Z` into `develop`.

    ```
    $ git checkout develop
    $ git merge release-vX.Y.Z
    $ git push
    ```

1. Close the release PR.

1. Delete the release branch on Github.