This document explains common tasks for contributors.

## Releasing RoboSpice to Sonatype / Maven Central 

```bash
#prepare the release
mvn release:prepare
#perform the release
mvn release:perform
```

If something goes bad with the site during release perform, skip the site phase with 

```bash
#perform the release
mvn release:perform -Dgoals=deploy
```

## Creating Maven site and Javadocs and exporting them to GitHub's pages

**Note**: JAVA_HOME must point to a jdk 7 home, not 6.

```bash
mvn clean site-deploy
```

In case you get Permgen OutOfMemoryError : 
```bash
export MAVEN_OPTS="-Xmx512m -XX:MaxPermSize=128m"; mvn clean site-deploy
```

As a result : 
* Maven site can be browsed at : http://octo-online.github.com/robospice/site/latest/index.html
* Javadoc can be browsed at :http://octo-online.github.com/robospice/site/latest/apidocs/index.html

## Deploying SNAPSHOTS artefacts to Sonatype's nexus

```bash
mvn clean deploy
```

As a result, you can browse [the SNAPSHOTS repository of RoboSpice on Sonatype's nexus](https://oss.sonatype.org/content/repositories/snapshots/com/octo/android/robospice/) for current snapshot version.

## Deploying SNAPSHOTS artefacts to repo branch on GitHub for ant users

Usually, you want to put release branch on a non-snapshot release tag before executing the following command line : 
```bash
mvn clean deploy -P repository
```

As a result, you can browse [the repository branch on GitHub](https://github.com/octo-online/robospice/tree/repository) for current snapshot version.

## Deploying RELEASE artefacts to repo branch on GitHub for ant users

During release, the repository maven profile is activated, artefacts are deployed automatically on 
[the repository branch on GitHub](https://github.com/octo-online/robospice/tree/repository).