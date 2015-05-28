# Controls window

includes controls of VisualTracker sequencer, displays current position of sequencer and allows to change global BPM.

[[https://lh5.googleusercontent.com/_tDS-QHKpLKk/TX_OEsBPYaI/AAAAAAAAAIo/B3JD09flKlE/controls.png]]

 * **PLAY toggle** starts and stops sequencer. When toggled ON sequencer starts on position 1 (when SELECTION OFF) or on the position defined by upper loop slider (when SELECTION ON). When toggled OFF sequencer jumps immediately to value 0.

 * **SELECTION toggle** switches between playing whole timeline from 1st to 2000th bar and region defined by loop sliders. When SELECTION is ON light blue canvas is displayed below time grid showing the loop region

 * **LOOPED toggle** switched ON forces sequencer jump after last bar to first one infinitely. Dependent on SELECTION toggle.

Note SELECTION and LOOPED switches are performed only when PLAY toggle is OFF (sequencer is stopped) in real time. When PLAY is ON you can move loop sliders, but region changes right after PLAY is switched to OFF. 

 * **BAR/BEAT** box shows current bar position of sequencer and number of beat per bar (1-4)
 * **TIME** numbox shows current position of cursor in format MINUTES:SECONDS:HUNDREDTHS
 * **BEAT** box shows position of sequencer in total number of beats
 * **BAR_DURATION** shows duration of one bar in milliseconds

 * **BPM** numbox shows and allow change speed of sequencer in BPM (beats per minute) 
 * **shortcuts enable** toggle enables keyboard shortcuts for sequencer. Shortcuts work only when (any) pd window is active.

Shortcuts are:
 * "space" for PLAY
 * "l" for LOOP 
 * "s" for SELECTION

Shortcuts can be redefined in `[pd key_shortcuts]` subpatch of program