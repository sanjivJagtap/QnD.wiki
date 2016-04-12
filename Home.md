Welcome to the QnD wiki!

**Explanation**
QnD stands for Questions and Decisions (or Quick'n'Dirty), and was a framework for spatial, object oriented simulations, developed and implemented by Dr. Greg Kiker.  Users would make models by filling out certain XML files, and then a java program woould compile and run a simulation from the XML files.  

I want to recreate QnD using lua and love2d.

But perhaps rather than having spatial units contain objects, have some objects relate to spatial units.

**XML Files**
The XML files were all named QnD_Something, i.e.
QnDEleSim_World,
QnDElESim_SpatialUnits,
QnDEleSim_Management,
QnDEleSim_Input,
QnDEleSim_Output,
QnDEleSim_Components.


I didn't understand these at first, because I only looked at the QComponents xml files, and mistook that for more than just the library or class list.  Maybe QnDLibrary would have been a better name than QnDComponentDetails or whatever.

**Objects**
In QnD we have three types:
**C**Components, like CApples, 
**D**Details, like DNumberOfApples,
**P**Processes, like PEatApple.
