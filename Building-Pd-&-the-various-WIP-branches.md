**Note: This is historical information and will be removed as most of these updates have now been merged with the master branch for Pd 0.48**

Here is a mix of information on building Pd using the autotools project as well as info on building using work in some of the currently active branches on Github.

I plan to update the install.txt with up to date info on how to build Pd at some point.

master branch
-------------

In the meantime, the steps to build from a git clone of master are:

    git clone https://github.com/pure-data/pure-data.git
    cd pure-data
    ./autogen.sh
    ./configure
    make

By default, it will build for the current platform architecture, usually 64 bit. If you want 32 bit, add this configure flag before making:

    ./configure --enable-universal=i386

To build a mac app, you would normally be able to run “make app” but, as I mentioned in my previous email, there is currently a bug, so you should call the app builder script directly:

    cd mac
    osx-app.sh -i 0.47.1

### Known Issues

Building on Windows currently doesn't work due to `pd.dll` not being build correctly.

### Details

Extended details can be found in (now closed) PR: https://github.com/pure-data/pure-data/pull/16

osx-app-fix branch
------------------

The app builder problem is fixed in the osx-app-fix branch if someone wants to merge that.

osx-retina-support branch
-------------------------

For those that want to experiment with building Pd for a newer Tk 8.6 Wish.app on macOS, you can install test builds from <http://docs.danomatika.com/pdbuilds/>
Otherwise, you can build from the branch directly (in this case for 32 bit):

    git clone https://github.com/pure-data/pure-data.git -b osx-retina-support
    cd pure-data
    ./configure  --enable-universal=i386
    make

Now that Pd is built, you can either build the mac app using the included Tk 8.4 Wish via:

    make app

Of you can build a Wish.app for a newer version of Tcl/Tk and use that instead. To do this, you have to call the scripts manually instead of through make (the following downloads and builds a 32bit Tk 8.6.5 Wish.app and uses that to create the Pd app):

    mac/tcltk-wish.sh --arch i386 8.6.5
    mac/osx-app.sh --wish Wish-8.6.5.app 0.47.1

Both scripts have extensive help which you can check via:

    mac/tcltk-wish.sh --help
    mac/osx-app.sh --help

See the PR for details: https://github.com/pure-data/pure-data/pull/6

dejavu branch
-------------

I put the prelim font work in a branch called “dejavu” from the master branch. It currently only has changes on Mac and bundles the font inside the .app when you build the Pd .app.

There are a couple test builds with DejaVu Sans Mono bundled at <http://docs.danomatika.com/pdbuilds/>

See the PR for details: https://github.com/pure-data/pure-data/pull/42