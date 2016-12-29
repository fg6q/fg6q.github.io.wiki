If you want to use fastboot, but the device is listed with "no permission", execute the following lines in a terminal:  
`sudo sh -c "echo '# Quanta FG6Q' >> /etc/udev/rules.d/51-android.rules"`  
`sudo sh -c "echo 'SUBSYSTEM==\"usb\", ATTR{idVendor}==\"0955\", MODE=\"0666\", GROUP=\"plugdev\"' >> /etc/udev/rules.d/51-android.rules"`