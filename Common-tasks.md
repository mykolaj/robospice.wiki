This document explains common tasks for contributors.

# Creating Javadocs and exporting it to GitHub's page

```bash
mvn clean site-deploy
mvn ghSite:site
```
Javadoc can be browsed at :http://octo-online.github.com/robospice/site/${project.version}/apidocs/index.html