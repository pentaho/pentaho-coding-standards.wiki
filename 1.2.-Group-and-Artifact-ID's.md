# Pentaho Maven Projects
Here you can find information on the current status of Pentaho's "mavenization" effort. Please make sure to follow the rules and suggestions listed on this wiki so that we can keep our codebase as consistent as possible.

## Guidelines
When creating new projects or converting an existing project to maven please make sure to follow these guidelines.
* Use the defined [module folder structure](https://github.com/pentaho/maven-parent-poms-ee/wiki/Module-Folder-Structure).
* One pom should serve a singular purpose but may produce multiple related artifacts.
  * e.g. one pom should be used to generate a jar and any related artifacts. Assembly into zip or other formats should be handled in a separate assembly pom.
* Use the following **prefixes** for artifact's Group IDs:
  * **org.pentaho** for CE projects
  * **com.pentaho** for EE projects
* Whenever possible, complement the above prefixes providing some context to where the project will be used in the form of **\<prefix>.\<sub-group>.\<sub-group>**. For example, a pdi plugin should have as groupId of **org.pentaho.di.plugins**.
* Avoid prefixing artifactId's with **pentaho**. This adds no extra information and therefore has no value.
* Prefer the use of [plugin-management](https://maven.apache.org/pom.html#Plugin_Management) over [plugins](https://maven.apache.org/pom.html#Plugins) for plugin configuration. When adding a plugin to your build, make sure you really need to add it by checking if it is already defined in the plugin-management of [pentaho parent POMs](https://github.com/pentaho/maven-parent-poms/).
* Dependencies:
  * Use [dependency-management](https://maven.apache.org/pom.html#Dependency_Management) as much as possible. When declaring [dependencies](https://maven.apache.org/pom.html#Dependencies), only declare groupId and artifactId and let the other elements be inferred from the dependency-management unless an override is explicitly required.  
  * In projects with multiple modules, declare the dependencies in the dependency-management element of the root POM (or as high as it make sense in the project hierarchy). 
  * Always use properties for dependency’s versions. Use defined naming convention.
  * Control the build transitive dependencies
  * Javascript
    * Always use [webjar dependencies](http://www.webjars.org/)
    * Prefer [webjar npm dependencies](http://www.webjars.org/npm) over classic and bower webjar dependencies
    * Declare webjar dependencies scope as provided
* OSGI Feature file
  * Only manually define the parts of the feature file that can not be determined automatically. Currently we need to manually define bundles that require a custom deployer (e.g. platform-plugin-deployer, pentaho-webjars) and depending features.
* If you change the artifact, make sure all its usages are checked

