# Release instructions

## Preparations

Namespace `fi.protonode` is registered in the [Central Publisher Portal](https://central.sonatype.com/) for publishing packages to Maven Central. The namespace was originally created via Jira issue https://issues.sonatype.org/browse/OSSRH-81823 and later migrated to the Central Publisher Portal.

[build.gradle](https://github.com/tsaarni/java-certy/blob/main/build.gradle) and [lib/build.gradle](https://github.com/tsaarni/java-certy/blob/main/lib/build.gradle) are set up for publishing and signing, according to [Maven Central requirements](https://central.sonatype.org/publish/requirements/). Publishing uses [gradle-nexus/publish-plugin](https://github.com/gradle-nexus/publish-plugin/) with the [Portal OSSRH Staging API](https://central.sonatype.org/publish/publish-portal-ossrh-staging-api/).

GPG key for signing packages must be available and published in GPG keyserver(s).


### Credentials

The GPG key ID and Central Portal token must be configured in `~/.gradle/gradle.properties` as following:

```
signing.gnupg.keyName=<KEY ID>   # Find id with "gpg --list-keys"
signing.gnupg.executable=gpg
ossrhUsername=<TOKEN USERNAME>
ossrhPassword=<TOKEN PASSWORD>
```

Note that the username and password are **not** your login credentials. They are a token generated from the Central Publisher Portal:

1. Login to https://central.sonatype.com/.
2. Navigate to account settings.
3. Generate a **User Token**.

## Release process

### Publish snapshot

Snapshots can be published for testing the release process or for making unreleased packages available for users to download.

Follow the steps to publish a snapshot:

1. Check that `version` number in [gradle.properties](https://github.com/tsaarni/java-certy/blob/main/gradle.properties) has `-SNAPSHOT` suffix.
2. Run `./gradlew publishToSonatype` to deploy. GPG passphrase will be prompted for signing.

Snapshots are NOT synchronized to Maven Central Repository. Therefore, to use snapshots as dependency for a project, the snapshot repository URL must be added to the project. If using Gradle it is done by adding following into `build.gradle`:

```
repositories {
    maven {
        name = 'Central Portal Snapshots'
        url = 'https://central.sonatype.com/repository/maven-snapshots/'

        // Only search this repository for the specific dependency
        content {
            includeModule("fi.protonode", "certy")
        }
    }
    mavenCentral()
}
```

Note: Snapshots must be enabled for the namespace. This is a one-time setup done at https://central.sonatype.com/publishing/namespaces — click dropdown on `fi.protonode` → "Enable SNAPSHOTs".

Same version can be published multiple times. Latter publish overwrites the previous version. Snapshots are cleaned up after 90 days.

### Publish release

> ⚠️ Warning: Package cannot be deleted or replaced after it is released to Maven Central!

Follow the steps to publish a release to Maven Central https://repo1.maven.org/maven2/:

1. Update the to-be-released version number in [gradle.properties](https://github.com/tsaarni/java-certy/blob/main/gradle.properties) by removing `-SNAPSHOT` and commit that as to-be-released version: `git add gradle.properties && git commit -m "Updated for release vX.Y.Z"`.
2. Tag the release `git tag vX.Y.Z`.
3. Run unit tests `./gradlew test`.
4. Publish and release: `./gradlew publishToSonatype closeAndReleaseSonatypeStagingRepository`. GPG passphrase will be prompted for signing. This uploads artifacts, closes the staging repository, and automatically releases to Maven Central.
   - Alternatively, to review before releasing: `./gradlew publishToSonatype closeSonatypeStagingRepository`. Then log in to https://central.sonatype.com/publishing/deployments to review and manually release or drop.
5. Files will appear at https://repo1.maven.org/maven2/fi/protonode/certy/ after a delay (typically within 30 minutes). Updates to https://central.sonatype.com/artifact/fi.protonode/certy can take up to four hours.
6. Update [gradle.properties](https://github.com/tsaarni/java-certy/blob/main/gradle.properties) for the next development version by stepping the version number and including `-SNAPSHOT` suffix. `git add gradle.properties && git commit -m "Updated for next snapshot version"`.
7. Push changes `git push && git push --tags`.
8. Create GitHub release by submitting form at https://github.com/tsaarni/java-certy/releases/new.

## Links

- Requirements for packages to be published at Maven Central https://central.sonatype.org/publish/requirements/.
- Portal OSSRH Staging API https://central.sonatype.org/publish/publish-portal-ossrh-staging-api/.
- Publishing via Gradle https://central.sonatype.org/publish/publish-portal-gradle/.
- gradle-nexus/publish-plugin https://github.com/gradle-nexus/publish-plugin/.
- Snapshot releases https://central.sonatype.org/publish/publish-portal-snapshots/.


