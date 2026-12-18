# Release instructions

## Preparations

Namespace `fi.protonode` is registered in the [Central Publisher Portal](https://central.sonatype.com/) for publishing to Maven Central.
It was created in Jira issue [OSSRH-81823](https://issues.sonatype.org/browse/OSSRH-81823) and later migrated to the Central Publisher Portal.

[build.gradle](https://github.com/tsaarni/java-certy/blob/main/build.gradle) and [lib/build.gradle](https://github.com/tsaarni/java-certy/blob/main/lib/build.gradle) are set up for publishing and signing according to the [Maven Central requirements](https://central.sonatype.org/publish/requirements/).
Publishing uses [gradle-nexus/publish-plugin](https://github.com/gradle-nexus/publish-plugin/) with the [Portal OSSRH Staging API](https://central.sonatype.org/publish/publish-portal-ossrh-staging-api/).

The GPG key for signing must be published to GPG keyservers.

### Credentials

Configure the GPG key and the Central Portal token in `~/.gradle/gradle.properties`:

```properties
signing.gnupg.keyName=<KEY ID>   # find the ID with "gpg --list-keys"
signing.gnupg.executable=gpg
ossrhUsername=<TOKEN USERNAME>
ossrhPassword=<TOKEN PASSWORD>
```

The username and password are a token, not your login credentials.
To generate one, log in to https://central.sonatype.com/, open account settings and generate a **User Token**.

## Versioning

`version` in [gradle.properties](https://github.com/tsaarni/java-certy/blob/main/gradle.properties) is always the next version with a `-SNAPSHOT` suffix, for example `0.6.0-SNAPSHOT`.
Releases override it on the command line with `-Pversion=X.Y.Z`, so no commit is needed to release.

## Publish snapshot

Snapshots are for testing the release process or for sharing unreleased changes.

```console
./gradlew publishToSonatype
```

GPG asks for the passphrase.
Publishing the same snapshot version again overwrites it. Snapshots are deleted after 90 days.

Snapshots are not synchronized to Maven Central. To use one, add the snapshot repository to the project:

```groovy
repositories {
    maven {
        name = 'Central Portal Snapshots'
        url = 'https://central.sonatype.com/repository/maven-snapshots/'
        // Only search this repository for certy.
        content {
            includeModule('fi.protonode', 'certy')
        }
    }
    mavenCentral()
}
```

Snapshots must be enabled for the namespace. This is done once at https://central.sonatype.com/publishing/namespaces: open the dropdown of `fi.protonode` and select "Enable SNAPSHOTs".

## Publish release

> [!WARNING]
> A release cannot be deleted or replaced after it is published to Maven Central.

1. Check out `main` with no local changes, and set the version:

   ```console
   git checkout main && git pull
   VERSION=X.Y.Z
   ```

2. Tag the release, then test and publish it:

   ```console
   git tag v$VERSION
   ./gradlew -Pversion=$VERSION test publishToSonatype closeAndReleaseSonatypeStagingRepository
   ```

   GPG asks for the passphrase.
   To review the deployment before releasing, run `closeSonatypeStagingRepository` instead of `closeAndReleaseSonatypeStagingRepository`, then release or drop it at https://central.sonatype.com/publishing/deployments.

3. Push the tag and create the GitHub release:

   ```console
   git push origin v$VERSION
   gh release create v$VERSION --generate-notes
   ```

4. Update `version` in `gradle.properties` to the next snapshot, for example `0.7.0-SNAPSHOT`, and commit it as a normal change.

Files appear at https://repo1.maven.org/maven2/fi/protonode/certy/, typically within 30 minutes.
https://central.sonatype.com/artifact/fi.protonode/certy can take up to four hours to update.

If publishing fails, nothing has been pushed. Remove the local tag with `git tag -d v$VERSION`, fix the problem and start again.

## Links

- [Maven Central requirements](https://central.sonatype.org/publish/requirements/)
- [Portal OSSRH Staging API](https://central.sonatype.org/publish/publish-portal-ossrh-staging-api/)
- [Publishing with Gradle](https://central.sonatype.org/publish/publish-portal-gradle/)
- [gradle-nexus/publish-plugin](https://github.com/gradle-nexus/publish-plugin/)
- [Snapshot releases](https://central.sonatype.org/publish/publish-portal-snapshots/)