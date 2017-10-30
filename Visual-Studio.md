### multiple Tabs (similar to IntelliJ IDEA)
* Answer: http://stackoverflow.com/questions/37121040/multiple-rows-of-document-or-file-tabs-in-visual-studio-ide
* Option 1: http://dailydotnettips.com/2016/01/21/persevering-and-separating-the-pinned-tabs-in-visual-studio/
* Option 2: https://marketplace.visualstudio.com/items?itemName=SergeyVlasov.TabsStudio-documenttabsmanagerforVisualStudioIDE

### (?) Export List Of Objects to Excel (do not it manually)
* http://www.filehelpers.net/
* http://o.oz-code.com/LINQ_EAP
* VS extension: https://marketplace.visualstudio.com/items?itemName=OmarElabd.ObjectExporter
* Combine VS extension with: http://excelsemipro.com/2011/02/sorting-columns-left-to-right-in-excel/
* Compare the data.

### Comments remover (to avoid unexpected wring uncomment issue):
https://marketplace.visualstudio.com/items?itemName=MadsKristensen.CommentRemover

### How to auto select file in Solution Explorer from its open tab?
"Track Active Item in Solution Explorer" (Tools->Options->Projects and Solutions->General) which will always select the active tab item in the solution explorer.

### Edit and Continue
https://joshvarty.wordpress.com/2016/04/18/edit-and-continue-part-1-introduction/

### [Extension] Close tabs to the right Visual Studio extension
https://marketplace.visualstudio.com/items?itemName=billpratt.CloseTabsToRight

### [Extension]: Multiline-tabs (just like in IntelliJ IDEA):
https://marketplace.visualstudio.com/items?itemName=SergeyVlasov.TabsStudio-documenttabsmanagerforVisualStudioIDE

***
### Paste XML or Json as classes, tool:

http://stackoverflow.com/questions/4203540/generate-c-sharp-class-from-xml

***
### $ReturnValue 

(Tools > Debugging > Use the legacy C# and VB expression evaluators [should be checked])

http://stackoverflow.com/questions/34858415/returnvalue-in-watch-window-doesnt-work-in-vs2015

### $Exception

Tracks exception result for catch(Exception) { ... } syntax.

***
### Debugging
* F5 - start debugging;
* F10 - step over;
* Shift + F11 - Step out;

### Pin vs. Watch

### Debug > Windows
* Watch;
* Callstack;
* Breakpoints, conditional breakpoints;
* Exception settings;

### [Extension] Smart Debugger
Attaches to the predefined process for debugging.

***
### Verify if assembly is taken from GAC
![](https://i.stack.imgur.com/e1Ubw.png)

***
### Hot-Keys
https://automatetheplanet.com/19-must-know-visual-studio-keyboard-shortcuts-part-1/
https://automatetheplanet.com/19-must-know-visual-studio-keyboard-shortcuts-part-2/
http://www.dofactory.com/reference/visual-studio-shortcuts
https://msdn.microsoft.com/en-us/library/aa239052(v=vs.60).aspx

### Debugging Cursor
* F1 - MSDN documentation;
* F5 / Shift + F5 - Start debugging / complete debugging;
* F10 / F11 / Shift + F11 - Debug step over / step in / step out;
* F12 / Ctrl + F12 - Go to definition / Go to implementation;
* Ctrl + Shift + B - Build your project.

### Debugging Breakpoints
* CTRL + ALT + B - Display Breakpoints window
* F9 / CTRL + F9 / CTRL + Shift + F9 - Set or remove a breakpoint / Disable breakpoint / Clear All Break Points;

### Watch
* Ctrl + Alt + Q - Add quick watch;
* CTRL + ALT + V, A / L - Display Auto / Local variables window;
* CTRL + ALT + W, 1 to 4  - Display Watch window;

### VS Windows
* CTRL + ALT + I - Display Interpretation window;
* CTRL + ALT + E - Display Exceptions window;
    * CTRL + ALT + H - Display Threads window;
    * CTRL + ALT + U - Display Module window;

> Call Hierarchy is available at design time, unlike the call stack that is displayed by the debugger.
* CTRL + K, CTRL + T - Display Call Hierarchy window;
* CTRL + ALT + C - Display Call Stack window;

### Search
* Ctrl + F / Ctrl + Shift + F - Find;
* Ctrl + H / Ctrl + Shift + H - Replace;
* Ctrl + G - Go to the line;
* Shift + F12 - Find all references.

### Editor
* Ctrl + K, Ctrl + C / Ctrl + K, Ctrl + U - Uncomments / Comments the selected lines;
* Ctrl + Shift + S - Saves all files and projects;

