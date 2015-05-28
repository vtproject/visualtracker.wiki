# Module Program

Running of module program is actually purpose of dealing with VisualTracker. It can be any time based program constructed within pd. It can play samples, video sequences, trigger midi signals, control external devices or whatsoever...

To communicate with VisualTracker, receive global values such as BPM and PLAY/STOP state, to use Timeline etc. there are some rules and specifications module program must match. 

First of all in VisualTracker (respective in its Connector) there are some predefined receives which allows VisualTracker to recognize module program character and parameters and also receives program outputs (audio and data) for further output management.

Values which module program can transmit out (sends) are:

 * **$0-SET_TRACK** (integer > 0 ) : Moves corresponding module canvas to particular track on timeline (vertical move). Analogical to manual canvas moving. Module audio and data outputs may be affected by track change.  
 * **$0-SET_POSITION** (integer > 0 ) : Moves corresponding module canvas to particular bar on timeline (horizontal move). Analogical to manual canvas moving. 
 * **$0-COLOR** (integer 0-19): Color of module background and appropriate module canvas. Color is defined by preset - see vt subpatch [pd colortable]. Module is created in light gray color by default.
 * **$0-FIT** (0/1/2 switch) : Time stretch switch. 0 : duration of module event is original, 1 : duration is calculated according to set original BPM of even; it means when global VT BPM is 100 and module original BPM is set to 150, module duration will be performed at 2/3 speed, 2 : duration is calculated according to set number of bars and multiplication in conjunction with current bar duration.  Graphical size of module canvas is recalculated according to the module event duration.
 * **$0-BARS** (integer > 0) : Defines how many bars last the module event. Active only when fit switch is on. Duration of module event is stretched to [bar time] x [numebr of bars].
 * **$0-MULTI** (integer > 0) : Defines multiplication of module event. Active only when fit switch is set to 2. Each next event starts from beginning right after another.
 * **$0-NAME** (symbol) : Name of each module instance. It appears also in module canvas. Usually typed manually or generated for example from file name. IMPORTANT: do not use spaces !
 * **$0-ORIG_DURATION** (real number/ ms) : Original duration of module event in milliseconds. Set manually or calculate for example from sample table.
 * **$0-ORIG_BPM** (real number/ ms) : Original BPM of module. For example BPM of audio loop.
 * **$0-MODULE_FILENAME** (symbol / filename) : filename of module without .pd extension. Used for module creeation during loading somposition
 * **$0-AUDIO1** (audio stream) : Address module audio output nr. 1 to the audio channel defined in vt track properties (track properties are set in timeline window) according to the module canvas vertical position.
 * **$0-AUDIO2** (audio stream) : Address module audio output nr. 2.
 * **$0-DATA** (real number) : Address module data output (stream of numbers) to the data channel defined in vt track properties (track properties are set in timeline window) according to the module canvas vertical position.
 * **$0-RESET_CNV_POSITION** (bang) : Moves current module canvas to default (create) position in timeline window (x:0, y.-90). Usualy used when unloading/reseting module
 * **$0-RESET_CNV_SIZE** (bang) : Resizes current module canvas to defaul (create) size (= 0).Usualy used when unloading/reseting module
 * **$0-GOP SIZE** (pixels) : Height of Graph On Parent of module - used during loading for graphical module sorting.


There are also sends which could be fed into individual program and affects its behaviour. These values which program can receive are:

 * **$0-CREATIONBANG** (bang) : Sends bang only once when module instance is created. IMPORTANT: do not use object [loadbang] in module program, due to vt architecture it will bang every time ANY module is created.
 * **$0-EXECUTE** (bang) : Sends bang at the beginning of every module event according to the horizontal position of module canvas on time line. When module is for example 2 bars long, multiplicated 3 times and begining is placed at the beginning of 5th bar then vt sends bang on 5th, 7th and 9th sequence. It means when BPM is 6O bangs are send 16, 24 and 32 seconds from the start.
 * **$0-DURATION** (ms) : Duration of module in milliseconds according to the switch "fit" (original or fited to current BPM). Rely on global BPM and "bars" value. Multiplication does not affect this value.
 * **$0-GET_POSITION** (integer / bars) : Horizontal position of module canvas on timeline
 * **$0-GET_TRACK** (integer / track) :Vertical position of module canvas on timeline. Could be used for sending data to different outputs according to the particular track settings. 
 * **$0-ID** (integer) : Number generated uniquely for each instance of any module. Could be used for referring to particular module. Module ID can not be changed.
 * **$0-OUTPUT_TRACK** (integer) : Number of output module outputs (audio1 or data) are sent to. Audio2 (if presented) is sent to output+1.
 * **vt_seq_stop** (bang) : Sends bang when sequencer stop button is pressed. Next "play bang" should trigger the module to perform from beginning (STOP is not PAUSE). All modules should implement this immediate stop function... (FYI: Sequence number is set to 0 after STOP )
 * **vt_bpm** (integer) : Receives global VisualTracker BPM 
 