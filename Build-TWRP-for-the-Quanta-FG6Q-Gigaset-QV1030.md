This Guide assumes, that one completed the steps shown [here](https://github.com/fg6q/fg6q.github.io/wiki/Build-CyanogenMod-for-the-Quanta-FG6Q-Gigaset-QV1030) until and including "Install the repo command" .

###Initialize the TWRP source repository
Enter the following to initialize the repository (Use --depth=1 to only get the current commit):  
`$ cd ~/android/system/`  
`$ repo init --depth=1 -u git://github.com/lj50036/platform_manifest_twrp_omni.git -b twrp-6.0`
###Download the local manifest
`git clone https://github.com/fg6q/local_manifests.git .repo/local_manifests`  
###Download the source code
To start the download of all the source code to your computer (Use -c to only fetch the current branch):  
`$ repo sync -c`
##Start the build
`source build/envsetup.sh`  
`lunch omni_fg6q-eng`  
`mka recoveryimage`  