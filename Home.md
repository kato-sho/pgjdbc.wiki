Welcome to the pgjdbc wiki!
### All Submissions:

* [ ] Have you followed the guidelines in our [Contributing](https://github.com/pgjdbc/pgjdbc/blob/master/CONTRIBUTING.md) document?
* [ ] Have you checked to ensure there aren't other open [Pull Requests](../../pulls) for the same update/change?

<!-- You can erase any parts of this template not applicable to your Pull Request. -->

### New Feature Submissions:

1. [ ] Does your submission pass tests?
2. [ ] Does `./gradlew autostyleCheck checkstyleAll` pass ?
3. [ ] Have you added your new test classes to an existing test suite in alphabetical order?

### Changes to Existing Features:

* [ ] Does this break existing behaviour? If so please explain.
* [ ] Have you added an explanation of what your changes do and why you'd like us to include them?
* [ ] Have you written new tests for your core changes, as applicable?
* [ ] Have you successfully run tests with your changes locally?

[postgres@VM036755 pgjdbc]$ ./gradlew jar
Starting a Gradle Daemon (subsequent builds will be faster)

> Task :buildSrc:jar
:jar: No valid plugin descriptors were found in META-INF/gradle-plugins

> Configure project :
Building pgjdbc 42.2.18-SNAPSHOT

> Task :postgresql-jre6:preprocessMain
Can't find files in folder: /home/postgres/pgjdbc/pgjdbc/build/without-annotations/src/main/java
Can't find files in folder: /home/postgres/pgjdbc/pgjdbc/build/without-annotations/src/main/version

Deprecated Gradle features were used in this build, making it incompatible with Gradle 7.0.
Use '--warning-mode all' to show the individual deprecation warnings.
See https://docs.gradle.org/6.3/userguide/command_line_interface.html#sec:command_line_warnings

BUILD SUCCESSFUL in 33s
13 actionable tasks: 11 executed, 2 from cache
S3 cache 8s wasted on hits, reads: 4, hits: 2, elapsed: 9s, processed: 1250 KiB
[postgres@VM036755 pgjdbc]$ jar tf pgjdbc-jre6/build/libs/postgresql-42.2.18.jre6-SNAPSHOT.jar 
META-INF/
META-INF/MANIFEST.MF
META-INF/LICENSE
META-INF/services/
META-INF/services/java.sql.Driver
[postgres@VM036755 pgjdbc]$