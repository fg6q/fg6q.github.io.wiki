##Prepare the Build Environment
###Install the Build Packages
(From <https://wiki.cyanogenmod.org/>)  
For both 32-bit & 64-bit systems, you'll need:  
`bison build-essential curl flex git gnupg gperf libesd0-dev liblz4-tool libncurses5-dev libsdl1.2-dev libwxgtk2.8-dev libxml2 libxml2-utils lzop maven openjdk-7-jdk pngcrush schedtool squashfs-tools xsltproc zip zlib1g-dev`  
In addition to the above, for 64-bit systems, get these:  
`g++-multilib gcc-multilib lib32ncurses5-dev lib32readline-gplv2-dev lib32z1-dev`  
For Ubuntu 15.10 (wily) and newer, substitute:  
`lib32readline-gplv2-dev → lib32readline6-dev`  
For Ubuntu 16.04 (xenial) and newer, substitute (additionally see java notes below):  
`libwxgtk2.8-dev → libwxgtk3.0-dev`  
`openjdk-7-jdk → openjdk-8-jdk`  

Also see <http://source.android.com/source/initializing.html> which lists needed packages.
###Create the directories  
You will need to set up some directories in your build environment.  
To create them:  
`$ mkdir -p ~/bin`  
`$ mkdir -p ~/android/system`
###Install the repo command
Enter the following to download the "repo" binary and make it executable (runnable):  
`$ curl https://storage.googleapis.com/git-repo-downloads/repo > ~/bin/repo`  
`$ chmod a+x ~/bin/repo`  
Put the ~/bin directory in your path of execution  
In recent versions of Ubuntu, ~/bin should already be in your PATH. You can check this by opening ~/.profile with a text editor and verifying the following code exists (add it if it is missing):  
`if [ -d "$HOME/bin" ] ; then`  
`    PATH="$HOME/bin:$PATH"`  
`fi`  
###Initialize the CyanogenMod source repository
Enter the following to initialize the repository (Use --depth=0 to only get the current commit):  
`$ cd ~/android/system/`  
`$ repo init -u https://github.com/CyanogenMod/android.git -b cm-13.0 --depth=0`
###Download the source code
To start the download of all the source code to your computer (Use -c to only fetch the current branch):  
`$ repo sync -c`
###Download the device specific repos
`mkdir device/quanta`  
`git clone https://github.com/fg6q/android_device_quanta_fg6q.git device/quanta/fg6q`  
`mkdir -p kernel/quanta`  
`git clone https://github.com/fg6q/android_kernel_quanta_fg6q.git kernel/quanta/fg6q`  
`mkdir vendor/quanta`  
`git clone https://github.com/fg6q/android_vendor_quanta_fg6q.git vendor/quanta/fg6q` 
##Start the build
`source build/envsetup.sh`  
`brunch fg6q`