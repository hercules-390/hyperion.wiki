If you are updating existing files in Hyperion, great, and thanks.  

At some point, though, you will need to add a file--C code, a header, and/or html.  Because Hyperion is built in a number of environments using different tools, You will need to add the file to the various configuration files that control the builds.  

Your new file will need to be added to the following files:

+ makefile.am - The *nix automake control file, in the directory to which the file was added.  
+ Hercules.vcproj - The Visual Studio 2008 project file 
+ Hercules.vcxproj - The Visual Studio 2010 project file
+ Hercules.vcxproj.filters - The Visual Studio 2010 project filter file
+ Hercules_vs2012.vcxproj - The Visual Studio 2012 project file

If your new file must be compiled, additional code will need to be added to the various files in the msvc.makefile.includes directory to ensure that the object is compiled.  Your new C program will certainly need to be added to OBJ_CODE.msvc, and you may need to add things to MOD_RULES1.msvc (resource files, special compilation rules) and MOD_RULES2.msvc (DLLs and utilities).  Precise guidance would depend on the circumstances of your file, so you'll just have to figure it out.  

#####makefile.am#

If there is no makefile.am in the directory to which you are adding a file, the parent directory should have one.  If not, then the parent of that directory.  The makefile.am file controls (at least) two things: what must be done to each file when the system is built, and which files must be included in any distribution built from the Hyperion repository.  Text files such as scripts, READMEs, and HTML must be included but need no build processing.  C files and headers require compilation.  

It is difficult to provide precise guidance on where you must add your new file; each makefile.am implements very specific build requirements for the files it builds.  One approach is to review statements for similar files (header, C code, HTML, images), and append your new file(s) as needed.

Ultimately, though, you will have to "figure it out;" you are a developer after all.  [This author's expertise in makefile.am is pretty limited, and my specific advice may well be wrong.]  And the developers forum is a resource you can use.  

#####Hercules.vcproj#

The vcproj file contains the commands needed to create specific builds (debug, release, win32, 64-bit) and filter definitions for the Visual C++ Integrated development environment.  File processing required to actually build Hercules Hyperion are in the various makefile command lists and not in Hercules.vcproj.  

You'll need to add your file in the appropriate <filter></filter> section.  

#####Hercules.vcxproj#
#####Hercules.vcxproj.filters#
#####Hercules_vs2012.vcxproj#
