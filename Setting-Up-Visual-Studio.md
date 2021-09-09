
First things first you are going to need the MyLib folder. This includes all of the libraries you will be linking to the project. Ask Ben for it if you do not have it. For these next steps you should be in the properties option of the MultiMouse solution. Make sure to click Apply on all these changes as well

## Configuration Properties
Under General in Configuration properties, find the Additional Library Directories field. Add:
* [PathToMyLib]\SFML-2.5.1\lib
* [PathToMyLib]\lib\x32 <br>
Under Debugging in Configuration Properties, find the Environment field. Add:
* PATH=%PATH%;[PathToMyLib]\dll\x32
## C/C++
Under General in C/C++, find the Additional Include Directories field. Add:
* [PathToMyLib]\include
* [PathToMyLib]\SFML-2.5.1\include
* The path to the directory itself (ie: C:Users/Ben/Documents/MultiMouse/MultiMouse)
* The path to the ManyMouse library in the project (ie: C:Users/Ben/Documents/MultiMouse/MultiMouse/ManyMouse)
## Linker 
Under Input, find the Additional Dependencies field, Add:
* box2d.lib
## VC++ Directories, find the Library Directories field, Add:
* [PathToMyLib]\class

**Make sure you're build target is x86, not x64**




