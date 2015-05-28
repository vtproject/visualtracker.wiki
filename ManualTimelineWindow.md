# Timeline window

Timeline is an essential part of VisualTracker. It's the place where the module canvases are placed and where routing audio and data through outputs take place. Module canvases have the same name and ID number as appropriate modules and define the position of module events in time.

**Module canvases can be moved by mouse only in pd edit mode (CTRL+E) !** Be careful to not move any other parts of window when in edit mode! Other controls such as sliders can be moved normally in performance mode.

[[https://lh5.googleusercontent.com/_tDS-QHKpLKk/TX_OG90aYDI/AAAAAAAAAJQ/9LouMk4Ta4U/timeline.png]]

Timeline window consists of

 * **Time grid** divided horizontally to bars (beginning of each 4th resp. 16th bar is highlighted by red resp. orange color for easy matching the 4/4 rhythm) and vertically to tracks. Grid is 2000 bars wide by default (its 62 minutes by 130 bpm), but can be extended.
 * **Loop settings** represented by two Hsliders located above grid. Upper one defines start of the loop, lower end of the loop. Sliders are snapping to the bars. There is light blue area behind time grid which indicates loop. This area is visible only when looping is active (see [[ManualControlsWindow]]). Note loop settings can be only changed when sequencer is stopped = no realtime loop change.
 * **Time ruler** is placed above loop settings. It measures vertical length of grid in time. Upper ruler with numbers indicates minutes, lower just specify ruler to 10 seconds. Ruler is changed according to the BPM. It indicates how many bars fit into one minute.
 * **Tracks** are defined in very left column. VisualTracker has 36 tracks by default, but theoreticaly there is no limit in number of tracks. Tracks properties are set in pd_set_track_properties subpatch. Each track has a number (can not be changed), name, background color, output and MUTE button. Output can be changed even from main timeline window by dragging box by mouse (its actually Hslider). Color of box is changed according selected output.If track output is set to 0 (X displayed) module output is muted. You can also mute track output by MUTE button.
 * **Module canvases** which represent modules. Each canvas is wide according to the appropriate length of module event. Canvases can be moved by mouse by dragging its left upper corner. Canvases are snapping automatically to the beginning of bars (horizontally) and tracks (vertically). When module canvas is placed in the row of particular track module appropriate module audio or data output is sent to the global output defined in track properties. Above time ruler there is area where can be placed unused module canvases. Outputs of these modules are muted. 
 * **Timeline cursor** is defined by bold vertical line and shows current time of VisualTracker sequencer. When sequencer is stopped (position is 0) cursor is not present.

If the module is built correctly (module program output is sent to $0-AUDIO1 or $0-DATA module output is sent to the track output defined in track properties. Note **audio signal from stereo files sent to $0-AUDIO2 is sent to track output + 1**. It means when you place canvas of module performing two audio tracks for example to track with output 3, then line 1 will be sent to output 3 and line 2 will be send to output 4. VisualTracker outputs are outlets from left to right 1-12 (audio) and 1-12 (data) of main VisualTracker abstraction.         
  
   