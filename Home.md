Welcome to SecureWall Secure WIFI Router - Low cost endpoint protection! 

# DIY Installation Options
* Hardware to Purchase
  * [Raspberry Pi 4 Model B 2019 Quad Core 64 Bit WiFi Bluetooth (4GB)](https://www.amazon.com/gp/product/B07TC2BK1X/ref=as_li_tl?ie=UTF8&camp=1789&creative=9325&creativeASIN=B07TC2BK1X&linkCode=as2&tag=securitasmach-20&linkId=cc9c567a91f621143948b0d8aefbd7fd)
  * [CanaKit Raspberry Pi 4 Power Supply (USB-C)](https://www.amazon.com/gp/product/B07TYQRXTK/ref=as_li_tl?ie=UTF8&camp=1789&creative=9325&creativeASIN=B07TYQRXTK&linkCode=as2&tag=securitasmach-20&linkId=cd62f583f131a77bdd9930554541a3f4)
  * [Geekworm Raspberry Pi 4 Armor Case](https://www.amazon.com/gp/product/B07VD6LHS1/ref=as_li_tl?ie=UTF8&camp=1789&creative=9325&creativeASIN=B07VD6LHS1&linkCode=as2&tag=securitasmach-20&linkId=bdbe9f7d344dd5f93ebc8b3409cc3153)
  * [SanDisk 32GB Ultra microSDHC UHS-I Memory Card](https://www.amazon.com/gp/product/B073JWXGNT/ref=as_li_tl?ie=UTF8&camp=1789&creative=9325&creativeASIN=B073JWXGNT&linkCode=as2&tag=securitasmach-20&linkId=d3bcf22302d4d22ca830bb569a75a78b)
  * [Mediabridge Ethernet Cable (10 Feet) - Supports Cat6](https://www.amazon.com/gp/product/B003O973OA/ref=as_li_tl?ie=UTF8&camp=1789&creative=9325&creativeASIN=B003O973OA&linkCode=as2&tag=securitasmach-20&linkId=d3bcf22302d4d22ca830bb569a75a78b) 
  * Assemble 
![](https://github.com/SecuritasMachina/SecureWall_Secure_Router/raw/master/images/installed.png)
* Setup Hardware
  * Connect USB Mouse & Keyboard 
  * Connect a HDMI Monitor
  * Connect network cable to your existing internet router
* Prepare microSDHC Memory Card
  * Download RaspBerry Raspbian with desktop https://www.raspberrypi.org/downloads/raspbian/  
  * balenaEtcher is a graphical SD card writing tool that works on Mac OS, Linux and Windows, and is the easiest option for most users. balenaEtcher also supports writing images directly from the zip file, without any unzipping required. To write your image with balenaEtcher
  * Download the latest version of balenaEtcher https://www.balena.io/etcher/ and install it.
  * Connect an SD card reader with the SD card inside.
  * Open balenaEtcher and select from your hard drive the Raspberry Pi .img or .zip file you wish to write to the SD card.
  * Select the SD card you wish to write your image to.
  * Review your selections and click 'Flash!' to begin writing data to the SD card.
* Power up
  * Insert MicroSD card into RaspberryPi ![](https://github.com/SecuritasMachina/SecureWall_Secure_Router/raw/master/images/microsdslot.png)
  * Plug in CanaKit Raspberry Pi 4 Power Supply (USB-C) into RaspBerryPI and wall outlet
  * Should look similar to: ![](https://github.com/SecuritasMachina/SecureWall_Secure_Router/blob/master/images/Assembledcables.png)
  * Wait for desktop to appear ![](https://github.com/SecuritasMachina/SecureWall_Secure_Router/raw/master/images/secureWall-Console.png)
* Open console and run the following

```bash
wget https://raw.githubusercontent.com/SecuritasMachina/SecuritasMachina-Distrib/master/distrib/installSecureWall-raspbian.sh
sudo chmod ug+x installSecureWall-raspbian.sh
sudo ./installSecureWall-raspbian.sh
```
  
* Configure your devices use your new WiFi router
  * Install root certificate for your PC/Mac/iPhone/Android by downloading http://www.securitasmachina.com/SecuritasWallCert.crt and double clicking the file
  * Connect device to back of your router with ethernet cable and connect your devices to the SecuritasWall access point.  Default password is "somepassword" no quotes.

# Preassembled & Preloaded
* [$219 USD](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=TD5MALSSDY966)

# Docker Container
* https://hub.docker.com/repository/docker/ackdev/secure_proxy_securitas-wall

# Annual Support Options
* [Silver $6.99 Monthly](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=4G77H6Y9HRTSJ)
* [Gold $10.99 Monthly](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=G76DMQ5FURK6C)
* [Platinum $15.99 Monthly](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=9YBPKM38STE68)

[Ways to support this project](https://github.com/SecuritasMachina/SecureWall_Secure_Router/wiki/Ways-to-support-this-project)

Note, since the pictures were taken, I upgraded the heatsink to control heat better and prevent throttling down.

