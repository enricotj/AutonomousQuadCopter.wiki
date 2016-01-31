basic commands:
* sudo shutdown -h now
* sudo raspi-config
* sudo apt-get install

git commands:
* git pull
* git commit -m "message"
* git push
* git add
* git checkout
* git branch
* git status

picam commands:
* sudo modprobe bcm2835-v4l2
* sudo v4l2-ctl --overlay=1

omxplayer:
* sudo omxplayer -o hdmi <filename>

wifi configuration:
* sudo ifdown wlan0 (stops wifi)
* sudo ifup wlan0 (starts wifi)
* sudo ./interfaces /etc/network/interfaces (configures for ethernet)
* sudo ./quadcopter/interfaces /etc/network/interfaces (configures for gopro)

vi:
* a (append at cursor)
* i (insert at cursor)
* x (delete character at cursor)
* : x (saves and exits)
* : q! (quits)