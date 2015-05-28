# Module concept

To force VisualTracker to do some action module has to be created and loaded into VT environment. Module is any pd patch (abstraction) which includes VisualTracker connector abstraction and matches specified technical parameters (predefined sends and receives). After module abstraction is loaded into module window (using module creator or just creating the pd object with abstraction name) the module canvas is automatically created in timeline window and connection between main VT program and module is established. Then module event is executed by VT sequencer according the module canvas position on timeline and also VT output management can be used according the outputs (sends) of module program.

[[http://lh6.ggpht.com/_tDS-QHKpLKk/TBtFx0vDSPI/AAAAAAAAAEg/r3MRnsaP2LE/s576/OpenVisuaTrackerconcept.png]]

Module consists of four parts:
 * [[Connector|ManualConnector]]
 * [[Creation values|ManualCreationValues]]
 * [[Graphical User Interface|ManualGraphicalUserInterface]]
 * [[Module program|ManualModuleProgram]]