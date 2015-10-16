### Pick-and-Place Vision
The 5MP resolution of the Raspberry Pi Camera provides a wealth of information
for pick-and-place (PnP) operation. Although humans love video, we will focus
on still pictures for pick-and-place. Still pictures provide greater control
over the entire imaging process. There is also no need for the motion-tracking
capability of video. For this reason we will use:

`raspistill`

### Prerequisites
Before proceeding, you will need:

* Raspberry Pi 2 Model B. The original Pi is workable but not recommended.
* [Raspbian Jessie](https://www.raspberrypi.org/downloads/raspbian/)
* A Raspberry Pi camera. The [Pi Noir](http://www.adafruit.com/products/1567) is ideal.
* A [long flat cable](https://www.adafruit.com/products/1731)
* A [good case](https://github.com/firepick1/FPD-LooseCanon/wiki/3DLC1044)
* [Neopixel 16-LED ring](https://www.adafruit.com/products/1463) for illumination and FireStep status display (optional)

### RAM Disk
We will be processing a lot of images and we want to keep them off the SD card.
Lets create a RAM disk with at least 64MB of storage for our images:

```Text
sudo mkdir /img
sudo mount -t tmpfs -o 64mb tmpfs /img
```

### Parameters
The `raspistill` program is versatile and we will launch it using the following
[parameters](https://www.raspberrypi.org/documentation/raspbian/applications/camera.md):

`raspistill -w 400 -h 400 -ex snow -awb fluorescent -ev 12 -t 0 -s -o /img/camauto.jpg &`

 Parameter	| Description
 :--:		| :--
 -w 400		| Image width ensures small file size for fast OpenCV processing
 -h 400		| Image height ensures small file size for fast OpenCV processing
 -ex snow	| Exposure for a predominantly white background (e.g., snow or white paper)
 -awb fluorescent	| Average white balance for NeoPixel LEDs.
 -ev 12		| Increase exposure for brighter image over auto exposure
 -t 0		| Continuous picture capture
 -s			| Take a picture with `kill -SIGUSR1 $PID` where $PID is raspistill PID.
 -o /img/camauto.jpg	| RAM disk image output available after ~300ms from SIGUSR1.

 Once `raspistill` is running in the background, we can take a picture 
 using the following simple script that sends a signal, waits
 for the image and renames it as `/imgimg01.jpg`:

```bash
PID=`ps -C raspistill -o pid=`
kill -SIGUSR1 $PID
sleep 0.3
mv /img/camauto.jpg /img/img01.jpg
```

