This page is for use with the _DejaVu Sans Mono as crossplatform font_ PR: <https://github.com/pure-data/pure-data/pull/42>

Testing Pd-extended font metrics in Pd vanilla
----------------------------------------------

Find "pd-gui.tcl" and

@ line 127 you will find:

    set font_metrics {
        6 10
        7 13
        9 16
        10 21
        15 25
        25 45

change them to:

    set font_metrics {
        5 11
        6 13
        7 16
        10 19
        14 29
        22 44

No need to backup, if you want to go back use the above.

Testing with DejaVu Sans Mono
-----------------------------

OS X & Windows users most likely need to install DejaVu Font: <https://dejavu-fonts.github.io/Download.html>

Use the zip pkg.

Extract the Pkg and double-click to install, we are using only 2 of them: “DejaVuSansMono.ttf” & “DejaVuSansMono-Bold.ttf”.

OSX users must start Pd from the terminal (change the path if you have a different Pd version or have installed it to a different location):

    /Applications/Pd-0.47-1.app/Contents/Resources/bin/pd -font-face "DejaVu Sans Mono"

with the corresponding quotes.

All users should try  `-font-weight normal`  at Pd's startup flags prefs.

Comparison Pictures
-------------------

![](http://lucarda.com.ar/x/t-metrics-screen-03.jpg)



