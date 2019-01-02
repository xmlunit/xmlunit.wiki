Obviously only people with access to XMLUnit's git repository can cut releases.  For the Java version you also need write access to the `org.xmlunit` groupId at [Sonatype's OSS Nexus](http://central.sonatype.org/pages/ossrh-guide.html), for the .NET version you need permission to publish the [XMLUnit](http://www.nuget.org/packages/XMLUnit.Core/) [Nuget](http://www.nuget.org/packages/XMLUnit.NUnit2.Constraints/) [packages](http://www.nuget.org/packages/XMLUnit.NUnit3.Constraints/).

## Releasing XMLUnit for Java

* make sure your `master` branch is at HEAD
* set the version number inside the POMs `mvn versions:set -DnewVersion=2.0.0-alpha-02 -DgenerateBackupPoms=false`
* set the version number and release date in `RELEASE-NOTES.md`
* make sure things build as expected `mvn clean test`
* commit the changes, tag the commit `git tag -s -m "Tagging 2.0.0-alpha-02" v2.0.0-alpha-02`
* build and publish the maven artifacts `mvn clean deploy -Psonatype-oss-release,release`
* login to [Sonatype's OSS Nexus](https://oss.sonatype.org/) check the artifacts looks fine, close the staging repo and release it.
* build the javadocs for the site `mvn javadoc:aggregate`
* publish the javadocs to the website
* create the more conventional tarballs `./create-bin-dist.sh 2.0.0-alpha-02`
* push the tag `git push --tags`
* go to https://github.com/xmlunit/xmlunit/releases and "draft a new release" for the tag, upload all the tars and zips created by the script together with their checksums and signatures
* verify the uploaded files and after that publish the release
* bump the version inside the poms and commit/push the change `mvn versions:set -DnewVersion=2.0.0-alpha-03-SNAPSHOT -DgenerateBackupPoms=false`
* close the [milestone](https://github.com/xmlunit/xmlunit/milestones) for the release and create a new one for the next release

## Releasing XMLUnit.NET

This is a bit more complex, in particular since my (Stefan's) preferred work environment is Linux but the release binaries need to get built on Windows (so I get proper `.pdb`s and nuget works as expected).  Most likely things could be more streamlined if the release manager had more experience publishing OSS .NET libraries ;-)

* make sure your `master` branch is at HEAD
* set the version number inside `src/doc/monodoc/core/index.xml` and `src/shared/CommonAssemblyInfo.cs` - for the assembly version pick the one AppVeyor is going to use after you've pushed the commit (i.e. one bigger than the [last build number](https://ci.appveyor.com/project/bodewig/xmlunit-net))
* set the version number and release date in `RELEASE_NOTES.md`
* make sure things build as expected `msbuild XMLUnit.NET.sln`
* commit the changes, tag the commit `git tag -s -m "Tagging 2.0.0-alpha-02" v2.0.0-alpha-02`
* build release artifacts `msbuild /p:Configuration=Release XMLUnit.NET.sln`
* build the nuget packages
  (I had to add `-MSBuildVersion 4.0` after upgrading NuGet as it didn't like to use MSBuild 3.5)
```
.\.nuget\NuGet.exe pack src\main\net-core\XMLUnit.Core.csproj -Properties "Configuration=Release;Platform=AnyCPU" -Symbols -OutputDirectory build\ -MSBuildVersion 4.0
.\.nuget\NuGet.exe pack src\main\net-constraints-nunit2\XMLUnit.NUnit2.Constraints.csproj  -Properties "Configuration=Release;Platform=AnyCPU" -Symbols -OutputDirectory build -MSBuildVersion 4.0
.\.nuget\NuGet.exe pack src\main\net-constraints-nunit3\XMLUnit.NUnit3.Constraints.csproj  -Properties "Configuration=Release;Platform=AnyCPU" -Symbols -OutputDirectory build -MSBuildVersion 4.0
.\.nuget\NuGet.exe pack src\main\net-placeholders\XMLUnit.Placeholders.csproj -Properties "Configuration=Release;Platform=AnyCPU" -Symbols -OutputDirectory build -MSBuildVersion 4.0
```
* publish the nuget packages
* build the apidocs for the site `./src/doc/monodoc/run-monodoc.sh`
* publish the apidocs to the website
* create the more conventional tarballs `./create-dist.sh 2.0.0-alpha-02`
* pgp sign the tarballs `gpg --detach-sign --armor`
* push the tag `git push --tags`
* go to https://github.com/xmlunit/xmlunit.net/releases and "draft a new release" for the tag, upload all the tars and zips created by the script together with their checksums and signatures
* verify the uploaded files and after that publish the release
* bump the version number inside `appveyor.yml`, `src/doc/monodoc/core/index.xml` and `src/shared/CommonAssemblyInfo.cs` and commit/push the change
* close the [milestone](https://github.com/xmlunit/xmlunit.net/milestones) for the release and create a new one for the next release
