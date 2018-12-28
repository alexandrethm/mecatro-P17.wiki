Library used : http://emanual.robotis.com/

* default port with our [USB2AX](http://www.xevelabs.com/doku.php?id=product:usb2ax:usb2ax) controllers : `/dev/ttyACM0` (not `/dev/ttyUSB0`)
* Protocol used : 1.0 (2.0 is not for AX12 models : http://emanual.robotis.com/docs/en/dxl/protocol2/)
* Baudrate : 1 000 000 seems to work

read_write.cpp example works when compilation is made on the rpi : cross compilation problems ?