# Version Specification

## Third Party Dependencies
Third party dependencies may specify their versions directly.  Example:
```
<dependency>
   <groupId>org.eclipse</groupId>
   <artifactId>jface</artifactId>
   <version>3.3.0-I20070606-0010</version>
   <scope>provided</scope>
 </dependency>
```
Alternatively, they may use a property of the form ${artifactId}.version.  Example:
```
<properties>
   <jetty-server.version>8.1.15.v20140411</jetty-server.version>
</properties>
<dependency>
   <groupId>org.eclipse.jetty</groupId>
   <artifactId>jetty-server</artifactId>
   <version>${jetty-server.version}</version>
   <scope>test</scope>
 </dependency>
```
Third party dependencies with associated dependencies of the same version should use a property of the form ${shared-designator}.version.  Example:
```
<properties>
   <logback.version>1.1.2</logback.version>
</properties>
<dependency>
   <groupId>ch.qos.logback</groupId>
   <artifactId>logback-core</artifactId>
   <version>${logback.version}</version>
   <scope>test</scope>
 </dependency>
 <dependency>
   <groupId>ch.qos.logback</groupId>
   <artifactId>logback-classic</artifactId>
   <version>${logback.version}</version>
   <scope>test</scope>
 </dependency>
```
## Pentaho Dependencies
Pentaho produced artifacts that are declared as dependencies must use the property keys found in the global version.properties for their versions in any given branch.  For an example, see: https://github.com/pentaho/build-resources/blob/7.1-qat/version.properties

Example:
```
<properties>
   <dependency.kettle.revision>6.1-SNAPSHOT</dependency.kettle.revision>
</properties>
<dependency>
   <groupId>pentaho-kettle</groupId>
   <artifactId>kettle-engine</artifactId>
   <version>${dependency.kettle.revision}</version>
   <scope>compile</scope>
</dependency>
```
**WARNING!**  dependency.${name}.revision is still used as it was the chosen naming construct used in Ivy.  As we move to Maven, all new property keys should take the form ${artifactId}.version unless they produce "sister" artifacts, in which case they will take the form ${shared-designator}.version.  Following the 7.0 release, buildteam will be executing a script to perform a massive property name change across the master branch to turn all dependency.${name}.revision  into  ${name}.version

**NOTE! Buildteam has the ability, via the 'version-merger' process, to override any version (third party or Pentaho) during build using either the property key or the groupId + artifactId combination. For an example, see [here](http://devci.pentaho.com/job/master-snapshot/view/control/job/build-resources/ws/6.1-SNAPSHOT/version.properties/*view*/).**

**There is also the ability to perform mass replacement of specific artifact versions for commit. This will set a hard version and replace any properties that may have been used previously. Ask buildteam@pentaho.com for details.**

# Managing Transitive Dependencies
By default, Maven will include all of the dependencies of any dependency you declare.  It will continue on grabbing all the dependencies of dependencies until you have a nice big stack of jars.

### Why transitives can be good:
* The contributors and developers of third party libraries know their code best.  They also typically know what versions of dependencies work best with their code and help to prevent regressions.  Regressions that we might end up owning ourselves if we specify a version for a dependency that those developers already know doesn't work.
* They can be a convenient and quick way to get an app compiling, testing, and running.

### Why transitives can be bad:
* Third party developers don't always keep abreast of important updates in their dependencies, including security concerns.
* Dependencies in applications, third-party or in-house, can change.  Relying upon the dependencies of your dependency to compile, test, and run can create potential volatility.
* Probably the most damning of all ... there may be dozens of dependencies of your dependency that you don't even require at runtime, let alone compile time.  This can greatly increase the size of your deliverable and potentially introduce unnecessary classloading conflicts.

# HELP!  AVOID THE BLOAT!

## How To Fight Transitive Bloat:
When in doubt as to whether or not to explicitly declare a dependency in your project POM, follow these two simple RULES:

* RULE #1)  IF  IT  HAS  AN  IMPORT  STATEMENT,  DECLARE  IT
  * If a dependency is required to compile, specify it explicitly.  Do not rely upon transitive inclusion.

* RULE #2)  IF  IT  IS  NOT  REQUIRED  AT  RUNTIME,  EXCLUDE  IT
  * This is where the challenging work is, and where the greatest reward is.  Our artifacts are HUGE.  Needless to say, every successful exclusion of an unused dependency is a BIG WIN!  Let's be winners!

## Maven Dependency Exclusion Strategy
Assuming that you have met RULE #1 above, then start by gathering a text representation of your dependency graph using the Dependency Plugin's "tree" or "analyze" goals.  It might be a good idea to send it to a file for efficient review.
```
$ mvn dependency:analyze  >  dependencies.txt
```
The portion that you will want to focus on is the "Unused declared dependencies found" section of the analyze-report output:

** IMG **

```
$ mvn dependency:tree  >  dependencies.txt
```
As a manageable example, let's limit our examination/analysis to a situation where we simply declare kettle-core as a compile scoped dependency, like so:
```
        <properties>
            <dependency.kettle.revision>6.0-SNAPSHOT</dependency.kettle.revision>
        </properties>
        <dependency>
            <groupId>pentaho-kettle</groupId>
            <artifactId>kettle-core</artifactId>
            <version>${dependency.kettle.revision}</version>
            <scope>compile</scope>
        </dependency>
```
That portion of our dependency tree graph, which will include ALL of the transitives for kettle-core, will look like this:

** IMG **

That's a whopping 56 transitive dependencies 3 levels deep.  Do you imagine that each of these contains classes, interfaces, or enums that are directly imported into this project?  Do you suppose they are all required at runtime?  Could it be that some of these are actually provided at runtime instead?

## Strategies for removing unused dependencies
### Dependency Analyze Report Strategy
The "usused declared" dependencies shown in the dependency:analyze report output can be quite helpful in identifying possible target exclusions in your dependency tree.  Its a good idea to put your dependency:analysis and dependency:tree, for your project module, side-by-side and look for opportunities to pair down.  Keep in mind though, that it is impossible for this type of analysis to infer runtime implementation binding or runtime dependency injection.  So, be careful about excluding things like webjars and artifacts that are known to be API implementations, like XML parsers.

### Iterative Analysis Strategy
This strategy is a quite a bit more intensive than the relatively straightforward Dependency Analysis Report Strategy above, and should probably be considered a supplement to it.

* STEP #1)  Ignore all test scoped dependencies
  * The test scope is ignored by projects that may declare this project as a dependency.  It does not become a transitive for them.  Therefore, you are having no affect on the size of any assembly that may attempt to gather all runtime scoped dependencies, which will include compile scoped as well.
* STEP #2)  Decide if you can ignore provided scoped dependencies
  * Like test, provided scope will also not become a transitive.  It is used in circumstances where you need it to compile and test, but it will be provided by downstream projects or deployment classloaders.  There are times, however, when the usage of the provided scope, in conjunction with the Maven Assembly Plugin, can be useful for assembly.  In those cases, you should properly manage the exclusion of transitives as you would for compile and runtime scope.
* STEP #3)  Iteratively isolate compile scoped dependencies for declaration
  * Ultimately, our goal here is to abide by RULE #1.  Start by providing our artifact with the universal wildcard exclusion:
```
                     <dependency>
                         <groupId>pentaho-kettle</groupId>
                         <artifactId>kettle-core</artifactId>
                         <version>${dependency.kettle.revision}</version>
                         <scope>compile</scope>
                         <exclusions>
                             <exclusion>
                                 <groupId>*</groupId>
                                 <artifactId>*</artifactId>
                             </exclusion>
                         </exclusions>
                     </dependency>
```
Then, attempt a simple compile
```
$ mvn compile
```
As you encounter build failures, define the exclusion as a new declared compile scope dependency.  If the newly declared dependency also had next level transitives, then also define a universal wildcard exclusion for it as well.  You will then regenerate your dependency tree for analysis.  Attempt another compile, and iterate this process until you get a successful compile. 

If you have doubt as to the jar that any particular third party class may have come from, you may find this resource helpful:  http://www.findjar.com

* STEP #4)  Iteratively un-exclude runtime scoped transitives a level at a time
We are not after a universal wildcard exclusion when it comes to runtime dependencies.  Some classnotfound exceptions might get caught running unit tests.  Others might get caught during integration testing.  Others still might not be discovered until QA.  Keep in mind, it is possible that during STEP #3 that you've excluded a runtime dependency that was previously being brought in as a transitive compile scoped dependency.  If you add a new declared dependency, you should regenerate your dependency tree for analysis.

The approach to this step is a bit different.  Let's stick with our example artifact and pretend it is now runtime scoped.  You'll begin by specifically excluding all 1st level transitives.

                     <dependency>
                         <groupId>pentaho-kettle</groupId>
                         <artifactId>kettle-core</artifactId>
                         <version>${dependency.kettle.revision}</version>
                         <scope>runtime</scope>
                         <exclusions>
                             <exclusion>
                                 <groupId>commons-beanutils</groupId>
                                 <artifactId>commons-beanutils</artifactId>
                             </exclusion>
                             <exclusion>
                                 <groupId>commons-codec</groupId>
                                 <artifactId>commons-codec</artifactId>
                             </exclusion>
                             <exclusion>
                                 <groupId>commons-logging</groupId>
                                 <artifactId>commons-logging</artifactId>
                             </exclusion>
                             <exclusion>
                                 <groupId>commons-lang</groupId>
                                 <artifactId>commons-lang</artifactId>
                             </exclusion>
                             <exclusion>
                                 <groupId>commons-httpclient</groupId>
                                 <artifactId>commons-httpclient</artifactId>
                             </exclusion>
                             <exclusion>
                                 <groupId>org.apache.commons</groupId>
                                 <artifactId>commons-vfs2</artifactId>
                             </exclusion>
                             ...
                         </exclusions>
                     </dependency>
As you trip on classnotfound exception here, remove the exclusion for that artifact and replace it with any next level transitive exclusions as necessary.  What you should end up with is a nice set of runtime exclusions for things that are never used and runtime transitives that are regression tested by the experts.

NOTE!  Please make every attempt to avoid the blanket usage of universal wildcard exclusions with runtime scoped dependencies.  Directly using a dependency in code is one thing, needlessly taking ownership of a third party transitive at runtime, bypassing expert advice, is something completely different.  Only do it, if there is a REALLY good reason, like security concerns.

 