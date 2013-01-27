RoboSpice is a mavenized project. It means it uses maven and is easier to use with maven. We strongly encourage developers who don't use maven to move towards this technology as it leads to more industrial robustness than ant.

However, we acknowledge that maven's learning curve is stiff and maven is not a standard on the Android platform. To make it easier for non-maven developers to use RoboSpice, we provide an easy to follow 3 steps method to convert RoboSpice sample projects to ant projects. Here is an example : 

```bash
#go to the sample of your choice.
cd samples/robospice-sample-core
#1. create ant files for current project
android update project -p .
#2. use maven to copy dependencies to the libs-for-ant folder
mvn clean install -Pant
#3. move all maven dependencies to the libs folder for ant
mv libs-for-ant libs
#build the project with ant
ant clean debug install
```

your project is now ant-ready, the libs folder contains all needed dependencies to add robospice and extensions modules to your project.

This method works for every sample project. Once you got all the needed jar files, you can move them to your own projects.

**_Note _**: you will need to define the ANDROID_HOME environment variable to point to you android SDK home folder for maven to work.