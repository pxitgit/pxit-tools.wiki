# Welcome to the PXIT wiki!

"Pixel stream information transfer" (PXIT) is a telecommunications technology that broadcasts interactive web sites using television. It can broadcast broadband content to people who don't have broadband access. 

This wiki describes an end-to-end demonstration that uses analog television channel 3 to deliver a web site.  It describes how the software developed by the PXIT project can be installed, run, and tested.  It also describes equipment and software used for the demonstration.

## Overview
Information can be stored in many forms. Software (pxit-encoder) converts the information in a user-selected file into a set of color images. The images are converted to video and burned onto a DVD. The DVD can be played on a device that produces an analog video output which is input to a video modulator producing a television signal on channel 3.


A table-top television network, consisting of only a single length of coaxial cable, carries the RF signal from the modulator to a television receiver. The receiver converts the RF signal into analog video output that is connected to a capture device. The capture device connects to a USB port on a computer and delivers a stream of digital images. Software (pxit-capture) that converts the image stream back into a copy of pxit-encoder's user-selected file.

### Steps Required to Broadcast Data
#### Produce Video
The purpose of pxit technology to transfer information by broadcasting and receiving computer files that are encoded as video images.  This involves several steps.  First the media (web sites and other digital media) have to be written to a compressed archive, aka a zip file. Then the zip file has to be converted to images and then to video and burned onto a DVD.  

#### Broadcast the Video
A television station plays the DVD and inputs the video to a modulator.  The modulator takes baseband video as input and converts it into a television signal on an assigned channel. Everyone in the TV reception area or cable network gets the TV program and thus receives the data broadcast.

#### Capture Data from Television
To capture data one needs a television receiver that produces baseband video.  The baseband is input to a USB capture device that converts the video into a stream of digital images that pxit-capture decodes.

1. pxit-encoder converts a user-selected file into a set of image files.
2. The image files are converted into a video file.
3. The video file is transferred to a television broadcast station (uploaded or by physical media)
4. The broadcast station "airs" the video
5. A TV receiver picks up the broadcast with its video output connected to a USB capture device
6. pxit-capture receives a stream of digital images from the capture device and creates a copy of the user-selected file





#### Decoding Video
The program [pxit-capture](https://github.com/pxitgit/pxit-tools/wiki/pxit-capture) receives a stream digital images from a USB port. Theoretically, each image would be an exact copy of an image produced by pxit-encoder.  In reality the decoder operates on approximations of the source images.  The decoder examines the precise colors of the received images.  The original images are created in four colors using pure red, white, blue, and green.  The decoder corrects the received colors into one of these four choices.  It derives a file transfer packet from the colors and performs a checksum calculation.  Payload information from valid packets is used to recreate the user-selected file.

#### One Way File Transfer Protocol
pxit-encoder and pxit-capture are the sender and receiver in a one-way file transfer protocol. Each frame of video represents one data packet.  THe packet contains a header, a checksum, and a payload carrying information from the file being transferred.  There is no session establishment. pxit-capture analyzes 30 frames of video per second whenever it is running and rejects frames bad checksums. The header contains the length of the file being transferred. The software detects a new file whenever the length in the packet header changes.

## Installing and Building the Software

The software can be built from source files on a Linux-based system with the GNU g++ compiler and the make utility.

1. Use a web browser and go to the pxit-tools repository on  [GitHub](https://github.com/pxitgit/pxit-tools)
2. Click on the green CODE button and select Download Zip. 
3. Extract the contents of the downloaded zip file into a directory
4. Change to that directory and type 'make'

The makefile included in the zip file will create the following executable programs in a subdirectory named 'bin':

-  [pxit-encoder](https://github.com/pxitgit/pxit-tools/wiki/pxit-encoder)
-  [pxit-capture](https://github.com/pxitgit/pxit-tools/wiki/pxit-capture)
-  [pxit-scope](https://github.com/pxitgit/pxit-tools/wiki/pxit-scope)
 


## End-to-end Demonstration of PXIT Technology

The pxit file transfer protocol preserves the length and the contents of the user-selected file but it does not preserve filenames. To overcome this we transfer only compressed archives. The name of the archive is lost but the filenames and directories within the archive are preserved. 

#### Creating Video
The program [pxit-encoder](https://github.com/pxitgit/pxit-tools/wiki/pxit-encoder) takes an user-selected file and converts it into a set of graphic image files. Then open source software (ffmpeg) converts the image files into a video file.  Each image becomes a frame of video.  The resulting video file is burned onto a DVD using open source software. Thus, information in the user-selected file is now stored on the DVD as a sequence of video frames. The advantage of this technique is that the information can be easily broadcast using television.




### Table-top Television Network
The equipment used to create a table-top TV "network" is now described:
* Insert the DVD into a DVD player with an analog video output
* Connect the video output of the DVD player to the video input of a video modulator
* Connect the RF output of the video modulator with the RF input of a VCR
* Connect the video output of the VCR to the video input of a USB capture device
* Set the modulator to output channel 3 and set the VCR to tune to channel 3
* Connect the video output of the VCR to the video input of USB capture device

The USB capture device converts analog video into a sequence of digital images that can be read by software.

### Decoding the images
The algorithms used by the encoder and decoder are reversible and described elsewhere in this wiki. Briefly, the encoder converts information into images and the decoder converts images into information.  File transfer occurs as the decoder extracts and stores information from the sequence of received images.

















