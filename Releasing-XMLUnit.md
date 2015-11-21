Obviously only people with access to XMLUnit's git repository can cut releases.  For the Java version you also need write access to the `org.xmlunit` groupId at [Sonatype's OSS Nexus](http://central.sonatype.org/pages/ossrh-guide.html), for the .NET version you need permission to publish the XMLUnit [Nuget](http://www.nuget.org/packages/xmlunit-core/) [packages](http://www.nuget.org/packages/xmlunit-constraints/).

## Releasing XMLUnit for Java

At the time of this writing (XMLUnit 2.0.0-alpha-02) you cannot build the javadocs (and thus the release) wit Java8.

* make sure your `master` branch is at HEAD
* set the version number inside the POMs `mvn versions:set -DnewVersion=2.0.0-alpha-02 -DgenerateBackupPoms=false`
* make sure things build as expected `mvn clean test`
* commit the changes, tag the commit `git tag -s -m "Tagging 2.0.0-alpha-02" v2.0.0-alpha-02`
* build and publish the maven artifacts `mvn clean deploy -Psonatype-oss-release`
* login to Sonatype's OSS Nexus check the artifacts looks fine, close the staging repo and release it.
* build the javadocs for the site `mvn javadoc:aggregate`
* publish the javadocs to the website
* create the more conventional tarballs `./create-bin-dist.sh 2.0.0-alpha-02`
* push the tag `git push --tags`
* go to https://github.com/xmlunit/xmlunit/releases and "draft a new release" for the tag, upload all the tars and zips created by the script together with their checksums and signatures
* verify the uploaded files and after that publish the release
* bump the version inside the poms and commit/push the change `mvn versions:set -DnewVersion=2.0.0-alpha-03-SNAPSHOT -DgenerateBackupPoms=false`