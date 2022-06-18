
Instructions 
https://central.sonatype.org/publish/release/

Login https://s01.oss.sonatype.org/


```console
$ cat ~/.gradle/gradle.properties 
signing.gnupg.keyName=<KEY ID>
signing.gnupg.executable=gpg
ossrhUsername=<USENAME>
ossrhAccessToken=<ACCESS TOKEN>
```