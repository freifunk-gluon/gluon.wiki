If you wish to use a cheap USB Webcam on Router that have an USB Port, just follow these simple instructions:

* Login into your Router via SSH
* do "opkg update"
* install "opkg install kmod-usb2"
* follow the instructions on https://wiki.openwrt.org/doc/howto/webcam

Most of the modern Webcams should be found, you can have a look at:

* http://www.ideasonboard.org/uvc/
* http://linuxtv.org/wiki/index.php/Gspca_devices


If you need Codes for embedded Website plugin, Java, Javascript and/or some control features for Pan/Tilt Cams (or Color Saturation, Contrast or Brightness) you can copy the content from https://github.com/codewithpassion/mjpg-streamer/tree/master/mjpg-streamer/www into /www/webcam (or what directory you have given). Then you have more options than only the Live Stream.
