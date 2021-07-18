## Welcome to the pxit-tools wiki!

PXIT-tools is a suite of tools that supports a telecommunications technology that broadcasts interactive web sites using coded television images. Pixel stream information transfer, PXIT, converts files into a stream of television images.  The images are part of a television program. A television receiver delivers the stream to software that converts the stream back into the original file. 

The software is delivered as C++ source code, a BASH shell script, and a makefile which builds three executable programs:
* pxit-encoder - converts a file into a numbered sequence of image files
* pxit-decoder - converts a sequence of images into a file
* pxitscope    - diagnostic tool to examine the data encoded in a single image

From our perspective a television network is a way of transferring images from pxit-encoder to pxit-decoder.  

The process for doing this is:
### Prepare the media
* pxit-encoder - converts a file into a numbered sequence of image files and saves them to a directory that should start out empty
* targa2video.sh - a script that uses ffmpeg to convert the image sequence into a video file
* dvdstyler - a program that burns video files onto a DVD  (replace with command line only)

### Table-top Television Broadcast












