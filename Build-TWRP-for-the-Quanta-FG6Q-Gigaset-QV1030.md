This Guide assumes, that one completed the steps shown [here](https://github.com/fg6q/fg6q.github.io/wiki/Build-CyanogenMod-for-the-Quanta-FG6Q-Gigaset-QV1030) until and including "Install the repo command" .

###Initialize the TWRP source repository
Enter the following to initialize the repository (Use --depth=0 to only get the current commit):  
`$ cd ~/android/system/`  
`$ repo init --depth=0 -u git://github.com/lj50036/platform_manifest_twrp_omni.git -b twrp-6.0`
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
`lunch omni_fg6q-eng`  
`mka recoveryimage`  