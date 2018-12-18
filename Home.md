<h1> Welcome to the DashboardFx wiki! </h1>

This wiki is the main source of documentation for developers working with (or contributing to) the DashboardFX project.

First, take a look in the main structure, that contain three directories.

![Directories](directories.jpg)

This is my local structure, unlike the git repository, you can see more directories or extra files not versioned,
as annotation.txt, out or .idea, are local files created by IDE or do not have 
relation to the project.

In the folders source(src) and in lib(library), contain what is necessary to carry for an idea.
Inside the lib folder, I put the dependencies for this project as several jars, that I am always update, 
I like keep the folder in local, in src we have:

* [Module](#module)
* [Control](#control)
* [Theme](#theme) 

### Module
The module contains the structures, views, and media of the application.
### Control
Control is a folder of the global dashboard control, where the classes included can be called any part of the project.
### Theme
The theme contains the parts of the stylization the css and fonts, organized in a * [tree](#tree) for the scene.