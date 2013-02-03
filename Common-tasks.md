This document explains common tasks for contributors.

# Creating Javadocs and exporting it to GitHub's page

**Note**: JAVA_HOME must point to a jdk 7 home, not 6.

```bash
# generate local site (warning for maven multi-module projects, local site links are broken)
mvn clean site
# deploy the site on github's pages, all links should work there.
mvn site-deploy
```

As a result : 
* Maven site can be browsed at : http://octo-online.github.com/robospice/site/latest/index.html
* Javadoc can be browsed at :http://octo-online.github.com/robospice/site/latest/apidocs/index.html

# Deploying SNAPSHOTS artefacts to Sonatype's nexus

```bash
mvn clean deploy
```

As a result, you can browse [the SNAPSHOTS repository of RoboSpice on Sonatype's nexus](https://oss.sonatype.org/content/repositories/snapshots/com/octo/android/robospice/) for current snapshot version.

# Deploying SNAPSHOTS artefacts to repo branch on GitHub for ant users

```bash
mvn clean deploy -P repository
```

As a result, you can browse [the repository branch on GitHub](https://github.com/octo-online/robospice/tree/repository) for current snapshot version.

# Deploying RELEASE artefacts to repo branch on GitHub for ant users

During release, the repository maven profile is activated, artefacts are deployed automatically on 
[the repository branch on GitHub](https://github.com/octo-online/robospice/tree/repository).