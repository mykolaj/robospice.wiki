RoboSpice is a mavenized project. It means it uses maven and is easier to use with maven. We strongly encourage developers who don't use maven to move towards this technology as it leads to more industrial robustness than ant.

However, we acknowledge that maven's learning curve is stiff and maven is not a standard on the android platform. To make it easier for non-maven developers to use robospice, we provide an easy to follow 3 steps method to convert RoboSpice sample projects to ant projects. Here is an example : 

```bash
cd samples/robospice-sample-core
android update project -p .
mvn clean install -Pant
mv libs-for-ant libs
ant clean debug install
```

your project is then maven ready, the libs folder contains all needed dependencies to add robospice and extensions modules to your project.

This method works for every sample project.