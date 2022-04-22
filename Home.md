Welcome to the jjwt wiki!

## Release Instructions:

1. Ensure all `@since JJWT_RELEASE_VERSION` references are changed to the version you are about to release.  Commit/push these changes.

1. Ensure all version references (dependency declarations, etc) in `README.md` have been replaced with the version you are about to release. Commit/push this change.

1. Ensure the correct `~/.m2/settings.xml` are enabled (not using a company private repo) and the `sonatype-oss-release` and `stormpath-signature` profiles are enabled.

1. Ensure you have the Zulu JDK 7 installation here: https://www.azul.com/downloads/?version=java-7-lts&os=macos&architecture=x86-64-bit&package=jdk

1. Ensure `java -version` equals this Zulu JDK 7

1. Ensure MAVEN_OPTS is set properly:
    ```bash
    export MAVEN_OPTS="-Dhttps.protocols=TLSv1.2 -Xmx512m -XX:MaxPermSize=128m"
    ```

1. Run the release build:

    ```bash
    mvn clean
    mvn release:clean
    mvn release:prepare
    # Choose a version number.
    # Choose an SCM release tag.  This should be *just* the version number: 0.5, not jjwt-0.5
    # Choose the new development version.  If releasing 0.5, this would be 0.6-SNAPSHOT
    mvn release:perform -Possrh
    ```

1. In the `master` branch (and in the `Maj.min.x` branch if you are cutting a patch release), change the root pom.xml `jjwt.previousVersion` property value to equal the version just released.  Commit and push these changes.

1. Log in to the [Sonatype OSS admin console](https://oss.sonatype.org)

1. On the menu on the left, click the `Staging Repositories` link.  On the resulting list, find `iojsonwebtoken-`### (usually at the bottom of the list).  Check the checkbox for that item.

1. Click the `Close` button at the top of the list.  Add in a quick note (e.g. 'Closing for the 0.5 release') and click `Confirm`.

1. Wait a minute or so and click the `Refresh` button at the top of the list.  The `Release` button should now be enabled.  Click `Release` and enter in a quick note (e.g. 'Releasing 0.5').  Ensure the `Automatically Drop` option *IS* checked (you want this).  Click `Confirm`.

1. Logout.

That's it!  The release should show up in Maven Central in 15 to 30 minutes.