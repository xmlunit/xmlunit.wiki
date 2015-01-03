# Building XMLUnit

## Java

XMLUnit for Java builds using Apache Ant, run `ant -projecthelp` for the available
targets, but mainly you want to run

```sh
$ ant
```

in order to compile `core`, `matchers` and `legacy` and run the
tests.

```sh
$ ant jar
```

creates the corresponding jar files.

The tests of XMLUnit depend on JUnit 4.x (`legacy` uses JUnit 3.x and also depends on JUnit 3.x at runtime), the `matchers` depend on Hamcrest.  All three dependency jars are checked into the repository and referenced by the build file.

### Discussion

[Harald Brabenetz](https://github.com/brabenetz) suggests to use Apache Maven rather than Ant and started to work on migrating the build in [a branch](https://github.com/brabenetz/xmlunit/tree/2.0-maven-changes).  The main benefits he wants to achieve:

- Modern IDEs can read the pom.xml and configure the Projects
  automatically (no manual selection where the source folders or the
  libraries are).
- You don't need to check-in libraries like hamcrest or junit
- It's much easier to deploy to the maven central repo (with the
  maven-release-plugin and some configurations for the Sonatype's OSSRH)

A middle ground may be to keep using Ant and have Maven call out to Ant, it is unclear whether this would help with the IDE situation (which basically boils down to a one time configuration of the sources and jars).

## .NET

XMLUnit for .NET builds using NAnt, run `nant -projecthelp` for the available
targets, but mainly you want to run

```sh
$ nant
```

in order to compile `core` and `constraints` and build the assemblies.

```sh
$ nant test
```

executes the NUnit tests.

Tests are run using NUnit 2.x and the `constraints` assembly even has a runtime dependency on it.  NUnit is checked into the repository and referenced by the build file.

### Discussion

[Stefan Bodewig](https://github.com/bodewig)'s main development platform is Linux, so the build process must not require Visual Studio.  MSBuild/xbuild may be options, in particular it may be easier to create and publish NuGet packages using them.
