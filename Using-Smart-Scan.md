## Introduction

`SmartScan.py` is the single most useful part of this repository for most people. The program is designed to scan a user defined region of the microscope stage. It does this by first taking images of a sample at a low zoom and determining which regions of the sample contain interesting material. It then zooms in on those regions and takes closeup images of them. `SmartScan.py` determines whether or not a region contains interesting materials by subtracting any non-uniform background from an image, calculating the optical contrast of everything in the image and then determining the percentage of each image that has optical contrast within a desired range. 

## Process Outline

What follows is a step by step outline of the operation of `SmartScan.py` during a typical scan.

1. Process command line arguments, ensure that the destination folder is empty and estimate the number of images that will be taken.
2. Move the stage to each of the "focus points" specified at the command line and determine the ideal position of the focus motor at each point. See [Auto Focus Wiki Entry](https://github.com/derangedhk417/MicroscopeControl/wiki/Auto-Focus#introduction)
3. Move the zoom motor to the specified lower zoom value and determine the background at this zoom level so it can be subtracted. 
   * This process involves taking several images at different places on the sample and processing them to determine the background. See [Background Subtraction Wiki Entry](https://github.com/derangedhk417/MicroscopeControl/wiki/Background-Subtraction#placeholder)
4. Move the stage to every location on the sample, take several images at each location and average them together to reduce noise. 
5. Calculate the optical contrast of each image. Subdivide the image into several smaller images and determine what percentage of each of these images has optical contrast within the range specified by the user. 
   * The size of these sub-images is determined by the size of each image that will be taken when zoomed in later.
6. Each region with a sufficient quantity of "interesting" material is added to a list for later imaging at a higher zoom level.
7. The zoom motor is set to the higher zoom specified by the user.
8. The automatic focusing mentioned above is repeated at the higher zoom level. 
9. An image is taken of each region that was deemed "interesting" by the process mentioned above. 
   * These images are saved in the specified output directory.
10. *To Be Implemented* These images are fed into an image processing program that creates a sqlite database of flakes that can be easily searched through later. The image processing program has already been implemented, but at the moment it needs to be run separately.