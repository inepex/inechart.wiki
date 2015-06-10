# Before starting
You will need to install maven, an svn client, and an Eclipse wiht m2eclipse and google plugins.

# Steps of getting the source =
Checkout the sources of IneChart, IneGraphics and test project.
```
svn checkout https://inechart.googlecode.com/svn/trunk/ . --username <your_user>
```
Be careful! This will create project folders in the actual directory.

= Build using maven =
At this time you have to use your local maven repository and install projects there.

```
cd inegraphics
mvn install

cd inechart
mvn install
```

Then you can build and run the test project
```
cd inecharttest
mvn package
mvn gwt:run
```

# Import project with Eclipse
Create eclipse projects using maven.
```
cd inechart
mvn eclipse:eclipse

cd inegraphics
mvn eclipse:eclipse

cd inecharttest
mvn eclipse:eclipse
```

It is important that you have to install m2eclipse plugin for eclipse!

In eclipse choose _"Import/Maven/Existing maven projects"_ and select the directory of your local working copy.
Then choose all the tree projects.

To use inecharttest you need an extra step:
Select a GWT SDK at _"project properties/Google/Web Toolkit"_

There may still be an error, but you can skip this one: The project 'inecharttest' does not have any GWT SDKs on its build path inecharttest

# Launch test project
You can launc inecharttest project as a gwt web application. When eclipse asks for "War directory" select "inecharttest/target/inecharttest".