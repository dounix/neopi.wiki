# Install Raspian and get your LCD working in X windows

Some tips that might help

## Serial
make sure your serial device shows up
as /dev/ttyUSB0
```
#ls /dev/ttyUSB0
crw-rw---- 1 root dialout 188, 0 Dec 23 22:53 /dev/ttyUSB0
```

## X-windows

### overlay install

https://github.com/goodtft/LCD-show has working overlays for the kuman touch
```
git clone https://github.com/goodtft/LCD-show
cd LCD-show
chmod 755 LCD35-show ; ./LCD35-show
```
This will reboot

In /boot/config.txt change the overlay to rotate by 270
```
dtoverlay=tft35a,rotate=270
```

### Touch screen calibration
```
apt-get install -y xinput-calibrator  
```
Run xinput-calibrator, reboot and test

Follow output of the calibrate script to update 99-calibration.conf, reboot

## Inverted Y Axis, this is the only method that worked to fix inverted Y touchscreen input 
If touch input is still inverted, edit /usr/share/X11/xorg.conf.d/40-libinput.conf and reboot
```
Section "InputClass"
        Identifier "libinput touchscreen catchall"
        MatchIsTouchscreen "on"
        MatchDevicePath "/dev/input/event*"
        Driver "libinput"
        Option "TransformationMatrix" "0 1 0 -1 0 1 0 0 1"
EndSection
```



Clone this repo and run neopi
```
git clone https://github.com/dounix/neopi
cd neopi
python3 neopi.py
```
