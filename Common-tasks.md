This document explains common tasks for contributors.

# Creating Javadocs and exporting it to GitHub's page

```bash
# generate local site (warning for maven multi-module projects, local site links are broken)
mvn clean site
# deploy the site on github's pages, all links should work there.
mvn site-deploy
```

As a result : 
* Maven site can be browsed at : http://octo-online.github.com/robospice/site/latest/index.html
* Javadoc can be browsed at :http://octo-online.github.com/robospice/site/latest/apidocs/index.html