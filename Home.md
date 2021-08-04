# Welcome to the pxit-tools wiki!

PXIT-tools is a suite of tools that supports a telecommunications technology that broadcasts interactive web sites using coded television images. 

## Overview
The basic concept is that the information stored in a file can be converted into a set of computer-generated images.  No information is lost in the conversion process.  Only the format of the information is changed.  

#### Creating Video
The program 'pxit-encoder' takes an user-specified input file and converts it into a set of graphic image files. Then open source software (ffmpeg) converts the image files into a video file.  Each image becomes a frame of video.  The resulting video file is burned onto a DVD using open source software. Thus, information in the user-selected file is now stored on the DVD as a sequence of video frames. The advantage of this technique is that the information can be easily broadcast using television.  

#### Delivering Video
The DVD could be used by a television station to air a program or commercial.  Although the video would look unusual to television viewers it would meet the same technical standards as other broadcast content.  By broadcasting the video, the television station would also be broadcasting the information in the user-specified input file.

A television receiver that picks up the broadcast and outputs the video signal to a USB video capture device.  The capture device converts the signal to a sequence of digital images that it writes to software using a USB port and delivers to 'pxit-decoder'.

#### Decoding Video
The program [pxit-decoder](https://github.com/pxitgit/pxit-tools/wiki/pxit-encoder) reads digital images from the USB port. Theoretically, each image would be an exact copy of an image produced by pxit-encoder.  In reality the decoder operates on approximations of the source images.  The decoder examines the precise colors of the received images.  The original images are created in four colors using pure red, white, blue, and green.  The decoder corrects the received colors into one of these four choices.

## Installing and Building the Software
The software is delivered as C++ source code, a BASH shell script, and a makefile which builds three executable programs:
* pxit-encoder  - converts a file into a numbered sequence of image files
* pxit-decoder  - converts a sequence of images into a file
* pxitscope     - diagnostic tool to examine the data encoded in a single image

It was developed and tested on Arch Linux but should work with any Linux distribution.  Type the following at a command prompt:


pxit-encoder and pxitscope 

The software has to be compiled from source code.
99999999999999999999999999999999999999999999



Pixel stream information transfer, PXIT, converts files into a stream of television images.  The images are part of a television program. A television receiver delivers the stream to software that converts the stream back into the original file. 





From our perspective a television network is a way of transferring images from the encoder to the decoder. We built a table-top television network to demonstrate the end-to-end process.  We use a DVD to deliver video made from the images created by the encoder.

### Create the DVD
The following programs and scripts convert a user-selected file into a video file on a DVD.

* pxit-encoder - converts a file into a numbered sequence of image files and saves them to a directory that should start out empty
* targa2video.sh - a script that uses ffmpeg to convert the image sequence into a video file
* dvdstyler - a program that burns video files onto a DVD  (replace with command line only)

The details are elsewhere in this wiki.  Briefly, we create a video file using images that pxit-encoder generated based the information in a user-selected file. The video file is then stored on a DVD.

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

















