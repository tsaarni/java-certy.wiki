
## Preparations

Configure the gpg key ID and credentials to `~/.gradle/gradle.properties`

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

1. Check that `version` number in `gradle.properties` has `-SNAPSHOT` suffix.
2. Run `gradle publish` to deploy (gpg passphrase will be prompted for signing).

The snapshot can now be used as dependency, but since snapshots are NOT synced to Maven Central Repository, the snapshot repository needs to be added.
With gradle that is done by adding following in `build.gradle`:

```
repositories {
    maven {
        url 'https://s01.oss.sonatype.org/content/repositories/snapshots/'
    }
}
```

### Publish release

To deploy a release to Maven Central.

1. Update the to-be-released version number in `gradle.properties`.
2. Run `gradle publish` to deploy (gpg passphrase will be prompted for signing).
4. Login to https://s01.oss.sonatype.org/.
5. Click [Staging repositories](https://s01.oss.sonatype.org/#stagingRepositories) and check everything looks OK.
6. Click `Close` (or `Drop` to delete the staging repository).
7. Wait for the checks to run (click `Refresh` to update status).
8. Tag the release and push tag to github.
9. Update the version number to the next development `-SNAPSHOT` version in `gradle.properties` and push to github.

Synchronizing release to Maven Central runs roughly every 2 hours.

## Links

* Instructions for releasing at Sonatype OSSRH (OSS Repository Hosting) https://central.sonatype.org/publish/release/
* Publishing guide https://central.sonatype.org/publish/publish-guide/
* The jira issue for requesting `fi.protonode` namespace https://issues.sonatype.org/browse/OSSRH-81823
