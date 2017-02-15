``
This page is for use with the _DejaVu Sans Mono as crossplatform font_ PR: <https://github.com/pure-data/pure-data/pull/42>


Find “pd-gui.tcl” and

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

OSX & Windows users most likely need to install DejaVu Font, is here:

<https://dejavu-fonts.github.io/Download.html>

Use the zip pkg.

Extract the Pkg and double-click to install, we are using only 2 of them: “DejaVuSansMono.ttf” & “DejaVuSansMono-Bold.ttf”.

OSX users must start Pd from the terminal: cd to your pd/bin (wherever it is) & type:

./pd -font-face "DejaVu Sans Mono"

with the corresponding quotes.


All users should try  `-font-weight normal`  at Pd`s startup flags prefs.


![](http://lucarda.com.ar/x/t-metrics-screen-03.jpg)



