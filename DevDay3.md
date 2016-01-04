# Dev Day 3

I started to play around with UMPLE. It is the main programming tool for my development activities. UMPLE combines coding and UML design into model-driven programming.

## UMPLE Eclipse Plugin
On [[DevDay2]] I installed the UMPLE Eclipse Plugin. When Eclipse opens an UMPLE file in its UMPLE editor, the editor pane supports editing it. A developer can generate Java code from the UMPLE source hitting the corresponding button. 

However, the Eclipse plugin misses the any graphical design feature as on [UMPLE's site](http://try.umple.org). The project's roadmap indicates it will utilize the Eclipse UML editor Papyrus for the graphical design. In the current state, the Papyrus integration is not ready to use.

## Graphical UMPLE design using Eclipse
This section describes an alternative workflow to graphical design UML models using UMPLE and Eclipse. I will utilize the project's online UMPLE tool on its <http://try.umple.org>. The online tool can load an .ump file from a web source.

The prerequisite is that you have an Eclipse project, which is under GitHub control.
This is the workflow. 
 1. add a new UMPLE file to the project
 1. commit the file and push it into the repository
 1. run your web browser, e.g. Firefox, as an external tool while having the .ump file selected
 1. the web browser loads .ump file from the repository into the UMPLE online tool for editing
 1. ...