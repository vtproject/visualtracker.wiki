# How to start

This example will guide you how to play wav sample in VisualTracker. It is assumed you have pd-extended installed and well configured on your system to play sounds and you have mono wav sound sample stored somewhere on the disc.  

1. download current version of VisualTracker
2. unpack content to some folder (for example to your desktop)
3. run pd-extended
4. open VisualTracker-help.pd from VisualTracker folder in your desktop  
5. click bangs to open **timeline**, **library**, **modules** and **controls** windows
6. in **timeline** window move window sliders to far left and far up to see upper left corner of timeline.
7. in **library** window click **vt_audio_track_mono** bang
8. in **modules** window click **load** bang
9. select wav file (note there has to be no spaces in path or filename)
10. go to **timeline** window and switch to pd edit mode (CTRL+e)
11. drag colored canvas by upper left corner by mouse and move it (for example) to second bar of track 1
12. open pd set_track_properties subpatch
13. set upper numbox (**Set properties for track**) to 1
14. set **output** numbox to 1
15. go to **controls** window and press **PLAY** toggle
16. when the timeline cursor hits the canvas you'll hear the wav sample from left speaker
17. try to play with some switches in **modules** window and see what's happening....
 