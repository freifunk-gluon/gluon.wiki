If you wish to use a cheap USB Webcam on routers that have a USB Port, just follow these simple instructions:

* Login into your router via SSH
* enter `opkg update`
* install `opkg install kmod-usb2`
* follow the instructions on https://wiki.openwrt.org/doc/howto/webcam

Most of the modern webcams should be found, you can have a look at:

* http://www.ideasonboard.org/uvc/
* https://linuxtv.org/wiki/index.php/Gspca_devices


If you need codes for embedded website plugin, Java, javascript and/or some control features for Pan/Tilt cams (or color saturation, contrast or brightness) you can copy the content from https://github.com/jacksonliam/mjpg-streamer/tree/master/mjpg-streamer-experimental/www into `/www/webcam` (or whatever directory you have given). Then you could achieve an interface with more options than only the live-stream.
