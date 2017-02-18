This page is for use with the [DejaVu Sans Mono as crossplatform font PR](https://github.com/pure-data/pure-data/pull/42)

Testing Pd-extended font metrics w/ DejaVu Sans Mono
----------------------------------------------------

### Updating Metrics

Find "pd-gui.tcl":

* macOS: inside the app bundle `Contents/Resources/tcl` directory, right-click and choose "Show package contents" to open
* Windows: in the `tcl` directory
* Linux: usually in the `/usr/local/lib/pd/tcl` directory or in the `tcl` directory if run locally

@ pd-gui.tcl line 127 you will find the Pd vanilla font metrics:

    set font_metrics {
        6 10
        7 13
        9 16
        10 21
        15 25
        25 45

change them to the Pd-extended metrics:

    set font_metrics {
        5 11
        6 13
        7 16
        10 19
        14 29
        22 44

No need to backup, if you want to go back use the above.

### Using DejaVu Sans Mono

macOS & Windows users most likely need to install DejaVu Font, download the zip package: <https://dejavu-fonts.github.io/Download.html>

Extract and double-click to install, we are using only 2 of them: “DejaVuSansMono.ttf” & “DejaVuSansMono-Bold.ttf”.

macOS users must start Pd from the terminal (change the path if you have a different Pd version or have installed it to a different location):

    /Applications/Pd-0.47-1.app/Contents/Resources/bin/pd -font-face "DejaVu Sans Mono" -font-weight normal

with the corresponding quotes.

Windows users should try  `-font-weight normal`  at Pd's startup flags prefs.

You can use the t-metrics patch if you want:

[t-metrics-zip](http://puredata.info/Members/lucarda/software/pd-test-metrics.zip/at_download/file)

### Comparison Pictures

![1](http://lucarda.com.ar/x/t1.jpg)

![1](http://lucarda.com.ar/x/t2.jpg)

![1](http://lucarda.com.ar/x/t3.jpg)

t-metrics.pd with Pd 0.47-1 on Ubuntu 16.04.02 LTS (modified pd-gui.tcl)
-----------------------------------------------

with "-font-weight normal":

![Font-weight normal](https://romanhaefeli.net/ramsch/t-metrics_Ubuntu_16.04.02_pd-0.47-1.png)

usual (bold) font:

![Font-weight bold](https://romanhaefeli.net/ramsch/t-metrics_Ubuntu_16.04.02_pd-0.47-1_bold.png)

t-metrics.pd with Pd 0.47-1 on Windows 10 (modified pd-gui.tcl, DejaVu installed)
-----------------------------------------------
with "-font-weight normal":

![Windows10 normal](https://romanhaefeli.net/ramsch/t-metrics_Windows10_pd-0.47-1.png)

usual (bold) font:

![Windows 10 normal](https://romanhaefeli.net/ramsch/t-metrics_Windows10_pd-0.47-1_bold.png)

macOS Comparisons
-----------------

How to tell the fonts apart:

* DejaVu Sans Mono `0` has a dot in the center
* Monaco `0` has a slash

**DejaVu Sans Mono bold (Win/Lin default) vs. Monaco normal (macOS default)**

[![DVSM bold vs Monaco normal gif](https://c1.staticflickr.com/3/2382/32854359825_80b7872aa7_o.gif)](https://www.flickr.com/photos/danomatika/32854359825/in/photostream/)

**DejaVu Sans Mono normal vs. Monaco normal (macOS default)**

[![DVSM normal vs Monaco normal](https://c1.staticflickr.com/3/2475/32106415193_f5d548621f_o.gif)](https://www.flickr.com/photos/danomatika/32854359825/in/photostream/)

**DejaVu Sans Mono bold vs. Monaco normal in different Tk versions**

[![DVSM vs Monaco](https://c1.staticflickr.com/3/2499/32010933514_4cc14cd9bd_o.png)](https://www.flickr.com/photos/danomatika/32010933514/in/photostream/)

**Font metrics using DejaVu Sans Mono: Pd vanilla (smaller) vs. Pd-extended (smaller)**

[![Font metrics vanilla vs extended](https://c2.staticflickr.com/4/3691/32821946322_7c1950d6c6_o.gif)](https://www.flickr.com/photos/danomatika/32821946322/in/datetaken-public/) 

