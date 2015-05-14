# Building XMLUnit

## Java

XMLUnit for Java builds using Apache Maven, mainly you want to run

```sh
$ mvn install
```

The tests of XMLUnit depend on JUnit 4.x (`legacy` uses JUnit 3.x and also depends on JUnit 3.x at runtime), the `matchers` depend on Hamcrest.

## .NET

XMLUnit for .NET uses NuGet and `msbuild`/`xbuild` - or Visual Studio.

When using Visual Studio the build should automatically refresh the NuGet packages, build the `core` and `constraints` assemblies as well as the unit test projects and run all NUnit tests.

When not using Visual Studio you need to [install nuget](http://docs.nuget.org/consume/installing-nuget) as well as `msbuild` or `xbuild` and run

```sh
$ nuget restore XMLUnit.NET.sln
```

once to download the packages used by XMLUnit during the build (really only NUnit right now).  After that you can run `msbuild` or `xbuild` like

```sh
$ xbuild /p:Configuration=Debug XMLUnit.NET.sln
```
which compiles `core` and `constraints`, builds the assemblies and executes the NUnit tests.

Tests are run using NUnit 2.x and the `constraints` assembly even has a runtime dependency on it.
