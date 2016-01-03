# Dev Day 3

I started to play around with UMPLE. It is the main programming tool for my development activities. UMPLE combines coding and UML design into model-driven programming.

## UMPLE Eclipse Plugin
On [[DevDay2]] I installed the UMPLE Eclipse Plugin. When Eclipse opens an UMPLE file in its UMPLE editor, the editor pane supports editing it. A developer can generate Java code from the UMPLE source hitting the corresponding button. 

However, the Eclipse plugin misses the any graphical design feature as on [UMPLE's site](http://try.umple.org). The project's roadmap indicates it will utilize the Eclipse UML editor Papyrus for the graphical design. In the current state, the Papyrus integration is not ready to use.

## Graphical UMPLE design using Eclipse
This section describes an alternative workflow to graphical design UML models using UMPLE and Eclipse. I will utilize the project's online UMPLE tool on its <http://try.umple.org>. The online tool can load an .ump file from a web source.

The prerequisite is that you have an Eclipse project, which is under GitHub control.
This is the workflow: 
 1. add a new UMPLE file to the project
 1. commit the file and push it into the repository
 1. run your web browser, e.g. Firefox, as an external tool while having the .ump file selected
 1. the web browser loads .ump file from the repository into the UMPLE online tool for editing
 1. after editing the file in the UMPLE online tool, display the complete code in a separate window by going to _Save&Reset -> Save Model -> Source_
 1. copy and paste the code back into the Eclipse editor of the file  
 
Once the new code is commited and pushed into the repository the workflow can be repeated. The complete code from the online tool also contains the coordinates of the UML elements. Therefore, the graphical design is retained. 
 
The workflow utilizes the External Tools Configuration of Eclipse. Create a new configuration and give it a name, e.g. UmpleOnline. Configure the following:   
 * **Location:** <the path to your browser>
 * **Arguments:** https://cruise.eecs.uottawa.ca/umpleonline/?filename=raw.githubusercontent.com/cdeck3r/${project_name}/${git_branch}/${git_repo_relative_path}

The UMPLE manual contains [instructions](http://cruise.eecs.uottawa.ca/umple/UsingUmpleOnline.html) for loading remote files into UmpleOnline. Unfortunately, the EGit plugin provides a limited set of git related variables. So, the GitHub link to the repository in the argument above is still hard-coded. 

[[blob/master/img/ext_tool_config.png]]    

Running the UmpleOnline external program on an .ump file will open the web browser and load the file. 

[[blob/master/img/UmpleOnline_run.png]]

After editing the file, open the source and copy and paste the code back into Eclipse.  

[[blob/master/img/UmpleOnline_save.png]]
