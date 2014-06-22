### Maven

Add this configuration to your pom : 

```xml
     <repositories>
       <repository>
         <id>snapshots-repo</id>
         <url>https://oss.sonatype.org/content/repositories/snapshots</url>
         <releases><enabled>false</enabled></releases>
         <snapshots><enabled>true</enabled></snapshots>
       </repository>
     </repositories>
```

### Gradle

Add this configuration to your `build.gradle` file, in the `dependencies` block:

```groovy

maven { url "https://oss.sonatype.org/content/repositories/snapshots/" }

```