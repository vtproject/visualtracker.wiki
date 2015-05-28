# Library window

Library is list of core modules with create function.

[[https://lh4.googleusercontent.com/_tDS-QHKpLKk/TX_OGJJEYOI/AAAAAAAAAJA/nlS_xQJ6_uw/library.png]]

When you click bang module of appropriate name is created in module window.

**delete all modules+canvases** bang deletes all modules from modules window and their appropriate canvases from timeline window. 

----

Code explanation:

Modules are created by [obj( messages. See subpatch pd program/pd module_creator. Number of created modules is counted and each next module abstraction is placed with vertical distance defined by GOP_HEIGHT. When "delete all" bang is pressed, module counter is reseted to 0.

To avoid multiple loadbangs (objects created by message needs to receive bang to their parent window to perform loadbang so all of the created objects receives loadbang every time any new module is created) there is switch in Connector/pd creationbang which accepts bang only first time. This creation bang should be also used in module programs (see module program receives)

Delete is performed by [selectall, cut( message in modules window and moving all module canvases to one point and performing [mouse, mouseup, cut( message in timeline window. 