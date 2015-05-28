# Connector

Connector is abstraction called **visualtracker_connector.pd** and has to be loaded into the module abstraction with variable parameter $0 (see code explanation below). 

Connector provides communication with VisualTracker program and perform operation and computing for each individual module program such as:

 * Module canvas creation and management
 * Output management
 * Receiving module canvas position
 * Generating execution points 
 * Calculate event duration according to the global Beats Per Minute (BPM)
 * etc.

Check connector s/r in [[ManualModuleProgram]]

Connector is released and distributed together with VisualTracker main program and as the Connector abstraction is within module abstraction connected only by wireless sends/receives it preserves compatibility of user module programs with future versions of VisualTracker.   

----

Code explanation:

Connector abstraction inserted in module abstraction is actually "abstraction in abstraction". To make connector cooperate only with particular module connector object has to be created with variable parameter $0 which is finally replaced by random number (in VT also used as Module_Id) by pd program. This number then indicates s/r routes. Note all s/r in module are prefixed by $0 but same s/r inside connector are prefixed by $1 in following logic: abstraction variable $1 is turned into abstraction creation parameter which is $0. Then all particular s/r matches even using only one connector abstraction.