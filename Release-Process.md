> [!WARNING]  
> Before starting the release process make sure that you have discussed with the owning team several weeks before needing a release as to align with already planned cycle release scheduling or if needing an off cycle release. This also makes sure that there is planned guidance to walk through the process if issues arise.

# 1. Determine release version
We're following the standard [semantic versioning](https://semver.org/) scheme for grpc-device releases, where the release version is what's shown in main branch. Once the release has been published, main will be bumped up to a newer version. The tags/releases will be in the form `vX.Y.Z`, where `v` is the standard prefix for version and `X`,`Y`, and `Z` are non-negative numbers representing the Major, Minor, and Patch version of the release, respectively.

With that in mind, for a new release, consider the following options to determine which type of release you should make:

1. Bug fixes for a previous release
    1. Patch release and the new version should be `vX.Y.Z+1`
1. New Features/drivers and/or binary compatible changes. A binary compatible changes is any update to proto files such that pre-existing clients will continue to work when the server is updated. 
    1. Minor Release so the new version will be `vX.Y+1.0`
1. Binary-breaking changes. These are any changes to proto files where a pre-existing client will stop working with an updated server. Note that these type of changes should be extremely rare. These PRs will be labeled with 'breaking-change'.
    1. Major Release and the new version will be `vX+1.0.0`

## Release Branch Creation
1. Bug Fixes?
    1. Cherry pick the commits for the bug fixes to the `releases/X.Y` branch matching the release you're applying the bug fixes to.
1. New Feature(s) and/or Binary compatible Breaking changes?
    1. Create a new `releases/X.Y` branch based off main. The X and Y here represent the Major and Minor version of the new release.
1. Binary breaking changes?
    1. Create a new `releases/X.0` branch based off main.

# 2. If there are in-flight PR's, ask respective developers if they'd like to merge their changes before the release branch is created.

# 3. Create release branch
Before ni-central branches for release, follow [this link](https://github.com/ni/grpc-device/branches), click on "New branch", then title it `releases/X.Y`.

## Automated Draft Release
Whenever a `releases/X.Y` branch is updated (either created or merged into/cherry picked to), the CI will run, which when finished will trigger our [create_release workflow](https://github.com/ni/grpc-device/actions/workflows/create_release.yml), and create a draft release. If you look at the [grpc-device releases tab](https://github.com/ni/grpc-device/releases), you'll see the new draft release that will roughly look like this:
![Draft Release](https://user-images.githubusercontent.com/77176215/181117233-036062f2-efff-45c1-bd0b-2404adc7be43.PNG)

It will have all the assets attached from the CI run and also have some of the standard info we include on our releases.

# 4. Publish draft release that was generated
Follow [previous releases](https://github.com/ni/grpc-device/releases) for reference.
The following are the manual updates you'll need to make to the draft release:
- Our automated draft release assumes it's a patch release, But if this is a Major or Minor release, update the title, tag, and version comparisons accordingly.
- Fill out the _"Updates since..."_ and _"Breaking Changes"_ sections. When filling out the _"Updates since..."_ section, check the list of PRs(seen in the generated draft release) that went into the release and ping their authors for any high-level contributions this release worth being included.
- _"Minor Breaking Changes:"_ are PRs labeled source-breaking, [found here](https://github.com/ni/grpc-device/pulls?q=is%3Aclosed+label%3Asource-breaking+is%3Apr). Please check that these changes were completed for this release.
- _"Major Breaking Changes:"_ are PRs labeled binary-breaking, [found here](https://github.com/ni/grpc-device/pulls?q=is%3Aclosed+label%3Asource-breaking+is%3Apr). As before, please check that these changes were completed for this release.
- Along with the generated content, we also attach the _"Driver Version Support"_ table at the bottom. Edit grpc-device's README.md, which will allow you to copy&paste the table to your draft release.
- Do any manual testing you want to do with the Assets to validate bug fixes and new features.
- Get the draft release peer-reviewed by someone to make sure everything looks good.
- Publish the release. (congrats!🎆)

# 5a. Bump version on AzDO
> [!Warning]
> Before bumping the version in azdo make sure the github actions started by the release branch has finished and the [azdo pipelines](https://ni.visualstudio.com/DevCentral/_build?definitionId=13779) have created final builds.

Follow [this PR](https://ni.visualstudio.com/DevCentral/_git/ni-central/pullrequest/462422) for reference.

# 5b. Check dashboard events
Check that new [dashboard GPRC-device test events](https://dashboard.ni.systems/dashboard/#/products/ni%20grpc%20device/2.14.0/events) are created and disable the ones from the previous version.  Reference [Azdo bug 3331264](https://dev.azure.com/ni/DevCentral/_workitems/edit/3331264) for how events fail when they continue to run with the previous version in addition to the new one.

# 5c. Bump version on GitHub
After step 5a is completed, Follow [this PR](https://github.com/ni/grpc-device/pull/893) for reference.

# 6. Update gprc-device installer to reference latest version
After ni-central branches for release, update [grpc_device_installer](https://dev.azure.com/ni/DevCentral/_git/ni-central?path=/src/grpc_device_installer/dependencies.yml&version=GBmain&_a=contents) to reference latest grpc-device exports.

# 7. Update grpc version being pulled in
[Context](https://dev.azure.com/ni/DevCentral/_workitems/edit/3717547). Use [this](https://github.com/ni/grpc-device/pull/1161) for example.

## Creating A Release Candidate or Pre-Release
If you're planning to make a pre-release (v1.5.2-rc0 or v1.5.2-prerelease), you can either make a new release from scratch or use the automated draft release as a starting point and update the tag/title accordingly and mark the release pre-release before publishing.

# Post Release Action(s)
## Updating Linux RT Feed
Depending on the type of release and files that have been updated, it may make sense to update the version of grpc-device that Linux RT is pulling in. We have added a [Validate Linux RT Feed Package workflow](https://github.com/ni/grpc-device/actions/workflows/validate_linux_rt.yml) that will be triggered when a new release is made (i.e., when a new `vX.Y.Z` tag is added). If it determines any files have changed that warrant bumping the version of grpc-device Linux RT is pulling in an issue will be created in the grpc-device repo. The issue will look like:

![UpdateLinuxRTIssue](https://user-images.githubusercontent.com/77176215/181117668-fb75a781-cd45-45d5-9874-5a361763c38e.PNG)

To resolve the issue, make the suggested changes in the [ni/meta-nilrt repo](https://github.com/ni/meta-nilrt). You can look at their [README](https://github.com/ni/meta-nilrt#readme) for instructions on how to build locally before posting a PR.
