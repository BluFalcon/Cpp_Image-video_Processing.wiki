Welcome to the Cpp_Image-video_Processing wiki!

## Introduction
In this project I will saw you how to mathematically choose the focused area from two (or more) pictures of the same scene captured with different depth of field. This is an old project but it is very common in these days. I will guide you to the whole thinking process so everything will make sense to you at the end.

## Basic research
First of all I had to find the differences between a focuses and a non focuses image. This research _Autofocusing algorithm selection in computer microscopy Yu Sun, S. Duthaler, B.J. Nelson_ made me realize that the image with the bigger variance in values are the best focused.
You can think about it. A blur image has small variance because all pixels have very close values.

## The idea
So after coming out with the basics, I had to think a way of cutting the image or the "how to select" of the area I am interested in. There are many ways, simple algorithms that used for other purposes like edge detection or Fourier transforms can lead to very accurate results but it had to be combined with other methods because sometimes the result is odd, for example a blur image could have edges as well.
The most efficient way is the square cut. We have a square like image, we can divide it to smaller squares and then compare these two small selected area, find the one with more variance in its values and hold it for the final image. 
Firstly, I thought that this idea was mine, because I had figured it out from myself but if you read how the video compression formats like H.264 and H.265 work you will see that they have the same principle. They divide the image into square boxes, so I think it is good proof that this idea is finally valid.

  
_to be continue_