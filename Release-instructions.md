## Preparations

Namespace `fi.protonode` was created in Maven Central for being able to publish packages.
The request for reserving namespace was done via Jira issue https://issues.sonatype.org/browse/OSSRH-81823.

[`build.gradle`](https://github.com/tsaarni/java-certy/blob/main/lib/build.gradle) was set up for publishing and signing, according to [Maven Central requirements](https://central.sonatype.org/publish/requirements/).

GPG key for signing packages must be available and published in GPG keyserver(s).

The GPG key ID and Sonatype OSSRH (OSS Repository Hosting) credentials must be configured in `~/.gradle/gradle.properties` as following:

```console
signing.gnupg.keyName=<KEY ID>
signing.gnupg.executable=gpg
ossrhUsername=<USER NAME>
ossrhPassword=<TOKEN>
```

Follow the steps to crete user token:

1. Login to https://s01.oss.sonatype.org/.
1. Click `Profile` in upper right corner of the page.
1. Select `User token` from drop-down menu.

## Release process

### Publish snapshot

Snapshots can be published for testing the release process or for making unreleased package available for users to download for other reasons.

Follow the steps to publish a snapshot:

1. Check that `version` number in [`gradle.properties`](https://github.com/tsaarni/java-certy/blob/main/gradle.properties) has `-SNAPSHOT` suffix.
1. Run `gradle publish` to deploy. GPG passphrase will be prompted for signing.

Snapshots are NOT synchronized to Maven Central Repository.
Therefore, to use snapshots as dependency for a project, the snapshot repository URL must be added to the project.
If using gradle it is done by adding following into `build.gradle`:

```
repositories {
    maven {
        url 'https://s01.oss.sonatype.org/content/repositories/snapshots/'
        mavenContent {
            snapshotsOnly()
        }
    }
}
```

Snapshot release will be available at https://s01.oss.sonatype.org/content/repositories/snapshots/ immediately.

### Publish release

> ⚠️ **Warning**: Package cannot be deleted after promoting it to release from staging!

Follow the steps to publish release to Maven Central https://repo1.maven.org/maven2/:

1. Update the to-be-released version number in [`gradle.properties`](https://github.com/tsaarni/java-certy/blob/main/gradle.properties) by removing `-SNAPSHOT` and commit that as to-be-released version: `git add gradle.properties && git commit -m "Updated for release vX.Y.Z"`.
1. Tag the release `git tag vX.Y.Z`.
1. Run `gradle publish` to deploy. GPG passphrase will be prompted for signing.
1. Login to https://s01.oss.sonatype.org/ to promote the upload to release.
1. Click [Staging repositories](https://s01.oss.sonatype.org/#stagingRepositories) and check that uploaded files look OK.
1. Click `Close` to proceed or `Drop` to delete the staging repository if something went wrong.
1. Wait for the checks to run. Click `Refresh` to update the status.
1. Click `Release` once successfully closed.
1. Update [`gradle.properties`](https://github.com/tsaarni/java-certy/blob/main/gradle.properties) for the next development version by stepping the version number and including `-SNAPSHOT` suffix. `git add gradle.properties && git commit -m "Updated for next snapshot version"`.
1. Push changes `git push && git push --tags`.
1. Create github release by submitting form at https://github.com/tsaarni/java-certy/releases/new.

How long will it take for the package to be synchronized to Maven Central Repository? From the [Jira ticket](https://issues.sonatype.org/browse/OSSRH-81823) at the time when ordering the namespace:

> Your component will be available to the public on Central https://repo1.maven.org/maven2/, typically within 30 minutes, though updates to https://search.maven.org can take up to four hours.

## Links

* Requiremements for packages to be published at Maven Central https://central.sonatype.org/publish/requirements/.
* Instructions for releasing at Sonatype OSSRH https://central.sonatype.org/publish/release/.
* Getting started guide for Sonatype OSSRH https://central.sonatype.org/publish/publish-guide/.
