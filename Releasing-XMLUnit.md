Obviously only people with access to XMLUnit's git repository can cut releases.  For the Java version you also need write access to the `org.xmlunit` groupId at [Sonatype's Centra Portall](https://central.sonatype.org/publish/publish-portal-guide/), for the .NET version you need permission to publish the [XMLUnit](http://www.nuget.org/packages/XMLUnit.Core/) [Nuget](http://www.nuget.org/packages/XMLUnit.NUnit2.Constraints/) [packages](http://www.nuget.org/packages/XMLUnit.NUnit3.Constraints/).

## Releasing XMLUnit for Java

* make sure your `main` branch is at HEAD
* set the version number inside the POMs
```
mvn versions:set -DnewVersion=2.0.0-alpha-02 -DgenerateBackupPoms=false
mvn versions:set -DnewVersion=2.0.0-alpha-02 -DgenerateBackupPoms=false -f xmlunit-bom/pom.xml
```
  this may set `project.build.outputTimestamp` in `pom.xml` and `xmlunit-bom/pom.xml` to different values, fix the one in `xmlunit-bom/pom.xml` manually if necessary (this is an artifact of running versions:set twice).
* set the version number in `.circleci/config.yml`
* set the version number and release date in `RELEASE-NOTES.md`
* make sure things build as expected `mvn clean test`
* commit the changes, tag the commit `git tag -s -m "Tagging 2.0.0-alpha-02" v2.0.0-alpha-02`
* build and publish the maven artifacts `mvn clean deploy -Psonatype-central-release,release [-Dgpg.keyname=localKeyId]`
* login to [Sonatype's Central Portal](https://central.sonatype.com/publishing/deployments) check the artifacts looks fine and publish it.
* build the javadocs for the site `mvn javadoc:aggregate`
* publish the javadocs to the website
* create the more conventional tarballs `./create-bin-dist.sh 2.0.0-alpha-02`
* push the tag `git push --tags`
* go to https://github.com/xmlunit/xmlunit/releases and "draft a new release" for the tag, upload all the tars and zips created by the script together with their checksums and signatures
* verify the uploaded files and after that publish the release
* bump the version inside the poms and `.circleci/config.yml` and commit/push the change `mvn versions:set -DnewVersion=2.0.0-alpha-03-SNAPSHOT -DgenerateBackupPoms=false`
* close the [milestone](https://github.com/xmlunit/xmlunit/milestones) for the release and create a new one for the next release

## Releasing XMLUnit.NET

This is a bit more complex, in particular since my (Stefan's) preferred work environment is Linux but the release binaries need to get built on Windows (so I get proper `.pdb`s and nuget works as expected).  Most likely things could be more streamlined if the release manager had more experience publishing OSS .NET libraries ;-)

* make sure your `main` branch is at HEAD
* set the version number inside `src/doc/monodoc/core/index.xml` and `src/shared/CommonAssemblyInfo.cs` - for the assembly version pick the one AppVeyor is going to use after you've pushed the commit (i.e. one bigger than the [last build number](https://ci.appveyor.com/project/bodewig/xmlunit-net))
* set the version number and release date in `RELEASE_NOTES.md`
* make sure things build as expected:
```sh
msbuild XMLUnit.NET.NetFramework.sln
msbuild src/main/net-constraints-nunit4/NetFramework/XMLUnit.NUnit4.Constraints.NetFramework.csproj
export DOTNET_ROLL_FORWARD=Major # on ps $env:DOTNET_ROLL_FORWARD = "Major"
dotnet restore XMLUnit.NET.sln
dotnet build XMLUnit.NET.sln
dotnet build src/main/net-constraints-nunit4/XMLUnit.NUnit4.Constraints.csproj
dotnet test src/tests/net-core/XMLUnit.Core.Tests.csproj
dotnet test src/tests/net-constraints-nunit3/XMLUnit.NUnit3.Constraints.Test.csproj
dotnet test src/tests/net-placeholders/XMLUnit.Placeholders.Tests.csproj
dotnet test src/tests/net-constraints-nunit4/XMLUnit.NUnit4.Constraints.Test.csproj
```
* commit the changes, tag the commit `git tag -s -m "Tagging 2.0.0-alpha-02" v2.0.0-alpha-02`
* build release artifacts and nuget packages:
```sh
./scripts/build-and-package.ps1 -Version 2.11.1
```
* publish the nuget packages
* build the apidocs for the site `./src/doc/monodoc/run-monodoc.sh`
* publish the apidocs to the website
* create SBOMs `./scripts/generate-sboms.ps1 -Version 2.11.1`
* create the more conventional tarballs `./create-dist.sh 2.0.0-alpha-02`
* push the tag `git push --tags`
* go to https://github.com/xmlunit/xmlunit.net/releases and "draft a new release" for the tag, upload all the tars and zips created by the script together with their checksums and signatures
* verify the uploaded files and after that publish the release
* bump the version number inside `appveyor.yml`, `src/doc/monodoc/core/index.xml` and `src/shared/CommonAssemblyInfo.cs` and commit/push the change
* close the [milestone](https://github.com/xmlunit/xmlunit.net/milestones) for the release and create a new one for the next release
