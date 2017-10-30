## Project Directory Layout
* The primary folder division of a project is done at the root folder by assemblies, api and impl
  * **assemblies**: if the project does any composition of artifacts, then this should be done in projects inside the assemblies folder / project.
  * **api(s)**: We should always have an api project separated from the implementation.
    * _Considerations_: Use the plural **apis** if there are multiple api modules. If there isn’t a clear separation of api from implementation, one will not be created during the mavenization process with everything going in the **impl** folder.
  * **impl(s)**: Where the actual code implementation projects are stored
    * _Considerations_: Use the plural **impls** if there are multiple implementation modules.

**Multi module project example:**
```
project
├── apis
│   ├── module-1
│   └── module-2
├── assemblies
│   ├── feature
│   ├── plugin
│   └── standalone
└── impls
    ├── module-1
    └── module-2
```

**Simple project example:**
```
project
├── api
├── assemblies
│   ├── feature
│   ├── plugin
│   └── standalone
└── impl
```

**Very simple project example:**
```
project
├── assemblies
│   └── feature
└── impl
```

## Module Directory Layout
* A module should follow [Maven's Standard Directory Layout](https://maven.apache.org/guides/introduction/introduction-to-the-standard-directory-layout.html)
* We defined the following locations for javascript (code, test, build configuration and test configuration)
  * **src/main/javascript/**
  * **src/main/config/javascript/**
  * **src/test/javascript/**
  * **src/test/config/javascript/**

* I18N should be located in:
  * **src/main/resources/i18n/**

* Resources
  * **src/main/resources-filtered/**
  * **src/main/resources/** (These resources are not filtered)

* OSGI related folders
  * **src/main/resources/META-INF/js/**
  * **src/main/resources/OSGI-INF/blueprint/**
  * **assemblies/MyAssembly/src/main/feature/feature.xml**