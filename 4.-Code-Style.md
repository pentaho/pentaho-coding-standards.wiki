# Disabling CheckStyle Modules

There are going to be occasions when a CheckStyle violation should be ignored. The Pentaho CheckStyle profile enables three methods for suppressing modules.

1. On/Off comment

    // CHECKSTYLE:LineLength:OFF  
    [ Very Long Line ]  
    [ Very Long Line ]  
    // CHECKSTYLE:LineLength:ON

2. Single Comment affecting N-number of lines  
    // CHECKSTYLE IGNORE LineLength FOR NEXT 2 LINES  
    [ Very Long Line ]  
    [ Very Long Line ]  

3. Suppressions.xml
This XML file contains global entries. For instance all Java classes under test-src are evaluated with a limited set of modules. All new entries to this file need to be generic across project.

The official CheckStyle documentation for these suppression options provides more detail: http://checkstyle.sourceforge.net/config.html