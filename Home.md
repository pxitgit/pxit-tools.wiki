# Welcome to the pxit-tools wiki!

PXIT-tools is a suite of tools that supports a telecommunications technology that broadcasts interactive web sites using coded television images. 

The basic concept is that the information stored in a file can be converted into a set of computer-generated images.  No information is lost in the conversion process.  Only the format of the information is changed.  Specifically, the software 'pxit-encoder' takes an user-specified input file and converts it into a set of graphic image files. Then open source software (ffmpeg) converts the image files into an mp4 video file.  Each image becomes a frame of video.  The resulting video file is burned onto a DVD using open source software.



Pixel stream information transfer, PXIT, converts files into a stream of television images.  The images are part of a television program. A television receiver delivers the stream to software that converts the stream back into the original file. 



The software is delivered as C++ source code, a BASH shell script, and a makefile which builds three executable programs:
* pxit-encoder  - converts a file into a numbered sequence of image files
* pxit-decoder  - converts a sequence of images into a file
* pxitscope     - diagnostic tool to examine the data encoded in a single image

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

















