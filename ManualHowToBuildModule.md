# How to build module

Just open vt_module_template.pd in VisualTracker folder and create or copy your own pd program into. 

Use predefined [[sends and receives|ManualModuleProgram]].

Use `[mstorage]` abstraction to send and receive values to be stored within composition. Check [[storage window|ManualStorageWindow]] for more code explanation. 

Save pd patch with unique name (VisualTracker modules usually starts with vt) to VisualTracker folder.

Then run VisualTracker and in [[modules window|ManualModulesWindow]] create object with name of your module patch (of course without .pd)

That's it. Appropriate module canvas is created in [[timeline window|ManualTimelineWindow]] and your module is fully integrated into VisualTracker environment. 