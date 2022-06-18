
## Preparations

Configure the gpg key ID and Sonatype OSSRH (OSS Repository Hosting) credentials to `~/.gradle/gradle.properties`

```console
signing.gnupg.keyName=<KEY ID>
signing.gnupg.executable=gpg
ossrhUsername=<USENAME>
ossrhPassword=<ACCESS TOKEN>
```

The user token is created in https://s01.oss.sonatype.org/

1. Click `Profile` in upper right corner of the page
2. Select `User token` from drop-down menu


## Release process

### Publish snapshot

Snapshots can be published e.g. for testing the release process or for making unreleased package available to download for other reasons.

Use following process to publish a snapshot:

1. Check that `version` number in `gradle.properties` has `-SNAPSHOT` suffix.
2. Run `gradle publish` to deploy (gpg passphrase will be prompted for signing).

Snapshots are NOT synchronized in Maven Central Repository.
To use snapshots as dependency for a project, the snapshot repository URL must be added.
With gradle that is done by adding following in `build.gradle`:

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

### Publish release

⚠️ **Warning**: releases cannot be deleted after promoting them to release from staging!

To deploy a release to Maven Central https://repo1.maven.org/maven2/.

1. Update the to-be-released version number in `gradle.properties`.
2. Run `gradle publish` to deploy (gpg passphrase will be prompted for signing).
4. Login to https://s01.oss.sonatype.org/.
5. Click [Staging repositories](https://s01.oss.sonatype.org/#stagingRepositories) and check everything looks OK.
6. Click `Close` (or `Drop` to delete the staging repository).
7. Wait for the checks to run (click `Refresh` to update status).
8. Once succesfully closed, click `Release`.
8. Tag the release in git.
9. Update `gradle.properties` for the next development version number (include `-SNAPSHOT` suffix).
10. Push to github `git push && git push --tags`.
11. Create release https://github.com/tsaarni/certy/releases/new.

Info from the jira ticket when ordered the namespace:

> Your component will be available to the public on Central https://repo1.maven.org/maven2/, typically within 30 minutes, though updates to > https://search.maven.org can take up to four hours.

## Links

* Instructions for releasing at Sonatype OSSRH (OSS Repository Hosting) https://central.sonatype.org/publish/release/
* Publishing guide https://central.sonatype.org/publish/publish-guide/
* The jira issue for requesting `fi.protonode` namespace https://issues.sonatype.org/browse/OSSRH-81823
