On Windows, you can pick pick one of the for installation packages:
- [Installer](https://github.com/Lucien-1/VideoCaptureUtility/releases/download/release/AppSetup-2.37.0.zip) for Microsoft Windows, 64 bit executable
- [Portable ZIP archive](https://github.com/Lucien-1/VideoCaptureUtility/releases/download/release/AppSetup-2.37.0.zip) for Microsoft Windows, 64 bit executable
- [Installer](https://github.com/Lucien-1/VideoCaptureUtility/releases/download/release/AppSetup-2.37.0.zip) for Microsoft Windows, 32 bit executable
- [Portable ZIP archive](https://github.com/Lucien-1/VideoCaptureUtility/releases/download/release/AppSetup-2.37.0.zip) for Microsoft Windows, 32 bit executable


### Picking your architecture
The first two choices ("64 bit executable") require a 64bit Windows.
These days, almost all new Windows installations will be 64bit, so this choice should be safe.

The other two choices ("32 bit executable") can be run on both 32bit Windows and 64bit Windows.
However, this version is somewhat limited due to the nature of 32bit runtimes
(e.g. Pd will not be able to use more than 4GB of memory.
This might be important if you plan to load long soundfiles into memory.)

Keep in mind that the architecture of Pd determines the architecture of any externals you might want to use.
If you have a 64 bit Pd, you can only load 64 bit externals.
Conversely, if you want to use a 32bit external, you must have a 32 bit Pd.

Some externals might only be available in one architecture, but not in both.

If unsure, try the 64 bit executable.


## ZIP vs Installer

### ZIP file
If you are interested in a portable Pd, that you can put on your USB stick and plug into whatever computer you just want to use, 
then the ZIP file is for you.
Just unzip it to wherever you like, then navigate to the `pd\bin\` folder and double-click the `pd.exe` file.

### Installer
Most people prefer an installer that will put all files in the correct places and setup Desktop shortcuts, menu entries and file associations.
Get the installer download and launch it, it should guide you through.

#### Installer flags
The installer can also be run from the cmdline, or as part of an automation process.

The following flags are supported:

| flag | description |
|------|-------------|
| `/S` | silent installation (no questions are asked) |

This is currently the only supported cmdline flag.

#### Installer exit codes

When running the installer from the cmdline, it will return various exit codes:

| exit code | description |
|-----------|-------------|
| `0`       | success     |
| `1`       | cancelled   |