# Repository name
I changed Repository name from 'PTKTest' to 'PTK', since this is not a mock-up anymore. You need to re-link your locals with the following git command using git-bash:
"git remote set-url origin https://github.com/bunjii/PTK.git" 
(before it was linked with "https://github.com/bunjii/PTKTest.git")

# Library folder
I relocated "Library" folder, and it is referenced in the relative way as follows:
If you create your working branch from the current "develop" branch, it should be already referenced.
(i.e. no manual change will be needed.)
  
(wherever in your local)  
├ Library/  
│   └ GH_IO.dll  
│     Grasshopper.dll  
│     karamba.gha  
│     RhinoCommon.dll  
├ PTK/ (or whatever folder name)  
│   └ PTK/  
│     PTK.sln  
│     README.md  
│     .git (only visible when you show "Hidden Files" in the explorer)  
│     ...  
  
# Changed "karamba.gha" & our "PTK.gha"'s location
It was revealed that the main cause of the error message related to karamba when launching grasshopper was that Grasshopper loads .gha by alphanumerical order (A.gha is always loaded before B.gha in the same folders). To ensure this, we need to place karamba.gha and "PTK.gha" in the same folder. Luckily our "P" comes already after "k", we won't change the output name.



