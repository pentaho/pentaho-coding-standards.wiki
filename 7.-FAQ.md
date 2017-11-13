This page describes the most frequent scenarios we face while converting projects based on [subfloor](https://github.com/pentaho/subfloor) to maven, using the [maven parent poms](https://github.com/pentaho/maven-parent-poms) as reference. It may also provide information if your creating a new project and face one of the situations listed here.

# Scenarios
## Assembly
### My project results in a jar artefact. What do I need to do?

By default, every maven module defines structure or builds an artefact, and if we want it to build a jar artefact, maven already provides a default packaging system to enable this use case. If the [packaging](https://maven.apache.org/pom.html#Maven_Coordinates) property is marked as jar, the result of what was compiled and added to the **${basedir}/target/classes** will be packaged into a jar file with the name and version of the module.

### My project builds a complex artefact. How can I configure it properly?

We classify a complex artefact as something that groups resources and build results from various locations within a project. To help this, our maven build system already offers a plugin execution based on the [maven-assembly-plugin](https://maven.apache.org/components/plugins/maven-assembly-plugin/). This plugin is defined as the standard for building assemblies using maven executions. By our design, a maven project should either be a multi module project, for holding other projects, or a module that publishes one and one alone artefact. To make sure this happens, it is important that the module that builds the complex artefact is classified with **pom** for the [packaging](https://maven.apache.org/pom.html#Maven_Coordinates) property. The [maven-assembly-plugin](https://maven.apache.org/components/plugins/maven-assembly-plugin/) relies on [assembly.xml](http://maven.apache.org/plugins/maven-assembly-plugin/advanced-descriptor-topics.html) files, located in **${basedir}/src/assembly** and it will generate artefacts with the desired assembly configurations. Along with the execution of this plugin, the property, [assembly_appendId](https://github.com/pentaho/maven-parent-poms-ee/search?utf8=%E2%9C%93&q=assembly_appendid), used in the assembly plugin execution, is available to be overridden. Its reference documentation can be checked in https://maven.apache.org/plugins/maven-assembly-plugin/single-mojo.html#appendAssemblyId.

## Tests

### My project has java code with some tests classified as integration tests. What is necessary to make sure they are executed?

If you want to run ITs and filter out UTs but not fail the build when no UTs have been executed, you can use

```mvn clean install -DrunITs -Dtest=none -DfailIfNoTests=false```

### My project has javascript. What do I do with its tests?

Maven parent poms are prepared to handle [javascript tests](https://github.com/pentaho/maven-parent-poms/blob/master/pom.xml#L466). To enable them, there are a set of things that need to be configured.

First, all our javascript tests should be executed via karma, and to do it we need to have the node/npm environment ready. For this, all you need is to place the [package.json](https://github.com/pentaho/pentaho-det/blob/master/package.json) file (the file containing all the test environment dependencies) in the root of your project (we might review this in the future, since right now every project should have the same file, and we need to have a way to fetch this as an artefact). With this, the node and npm will be installed on your project and ready to be used. Later on, the npm install command is executed, fetching and installing the package.json dependencies, when the javascript test profile is activated. 

The test environments sometimes requires javascript [runtime dependencies](https://github.com/pentaho/pentaho-det/blob/master/impl/core/src/test/config/javascript/context.js#L14). To configure them to be used in the javascript test environment use the **_${js.project.list}_** property in conjunction with the maven dependency names. For each dependency that we need during javascript test time, we need to add its artifactId to this property (comma separated). Then, the maven dependency plugin will unzip each of this dependencies to **_${basedir}/target/dependency_**. 

Following this point, and with the fact that many of our runtime environments rely on a require-cfg file, our ant build environment has in place a target that groups all require-cfg files obtained from the declared dependencies. For maven, we also have this ready to be used, its profile is named [javascript-requirecfg](https://github.com/pentaho/maven-parent-poms/blob/master/pom.xml#L342) and can be used by having a [context.js](https://github.com/webdetails/cdf/blob/master/assemblies/cdf-js/src/main/javascript/config/context.js) file in **_${basedir}/src/main/config/javascript_**. 

The next step is enable the [javascript test profile](https://github.com/pentaho/maven-parent-poms/blob/master/pom.xml#L466). To enable it, all we need is to have a javascript test directory. It is defined as **_${basedir}/src/test/javascript_**. Another important variable used in the karma execution is the karma config file. By default, it uses **_karma.ci.conf.js_** as configuration file, which can be overriden using **_${karma.file.config}_**. This file should be located in the **_${basedir}/src/test/config/javascript_**. 

Another handy property is **_maven.test.skip_**, used to skip tests during a build. It is also applied to this profile, meaning that, javascript tests will not be executed if this property is defined.

### My project always fails some tests after mavenization. What must I do?

Most of the projects in ant were set to use _forkMode=perTest_. In Maven this behaviour is achieved by setting _<reuseForks>false<reuseForks>_. _pentaho-ce-jar-parent-pom_ sets _<reuseForks>_ to _true _(default value) both for _maven-failsafe-plugin_ and _maven-surefire-plugin_. To overwrite the values configured in parent pom, you need to set _reuseForks _to false in your pom. Depending on the plugin you're using, add one of these to your pom.

```
<maven-surefire-plugin.reuseForks>false</maven-surefire-plugin.reuseForks>
OR
<maven-failsafe-plugin.reuseForks>false</maven-failsafe-plugin.reuseForks>
```

### My project generates test artifacts.
Test artifacts which are generated as part of a build should adhere to a specific naming convention. Artifact names should be appended with a '-tests' suffix. 

```
pentaho-platform-core-7.1-SNAPSHOT-tests.jar
```

## Compilation
### My project has GWT. What do I do in terms of build?
One of the ways to build your GWT project in maven is by using [gwt-maven-plugin](https://gwt-maven-plugin.github.io/gwt-maven-plugin/). You need to provide gwt **\<version\>**, gwt **\<module\>** and **\<webappDirectory\>** where it would keep the generated files. Here is an example. 

```
<!--  Maven GWT plugin-->
<plugin>
  <groupId>org.codehaus.mojo</groupId>
  <artifactId>gwt-maven-plugin</artifactId>
  <version>${gwt.version}</version>
  <executions>
    <execution>
      <goals>
        <goal>compile</goal>
      </goals>
      <configuration>
        <module>org.pentaho.mantle.MantleApplication</module>
        <webappDirectory>${project.build.directory}/${project.artifactId}-${project.version}</webappDirectory>
      </configuration>            
    </execution>
  </executions>
</plugin>
```

Occasionally some projects need to create a zip archive of the files generated by GWT build process. For this you could use [maven-assembly-plugin](http://maven.apache.org/plugins/maven-assembly-plugin/).

## Documentation
### My project has jsdoc generation. How can I configure it?
The standard way to generate javascript documentation in the pentaho suite is using [jsdoc](http://usejsdoc.org/)and the maven parent poms provide a profile to execute its generation using [jsdoc-maven-plugin](https://github.com/phasebash/jsdoc3-maven-plugin). All we need is provide a jsdoc configuration file in _**${basedir}/src/doc/javascript/config/${docjs.config.file}**_ . Here is an [example](https://github.com/webdetails/cdf/blob/master/core-js/src/doc/javascript/config/jsdoc-cdf.json). 

This documentation execution, if configured, can be skipped using _**maven.jsdoc.skip**_, if defined in the command line arguments. 

## Runtime
### My project is to be deployed as an OSGI bundle... How can I configure it?
TBD
