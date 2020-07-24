# Introduction

This page documents the automated focus routine found in the `MicroscopeControl.py` file.

## How it Works

The auto focus works by positioning the focus motor at a range of values and taking one or more images at each position. By default, it takes three images at each position and averages them to reduce noise. A Laplacian filter is applied to each of these images and the maximum value from each is taken as the focus score. The image that maximizes this value is taken to be the most in focus and the motor is set to that position. If the caller specifies `n_passes > 1`, the auto focus will select a narrow range around the focal point that it finds and will repeat the process `n_passes - 1` times. This is sometimes useful when you have no idea what range of focus values to scan. 

**Note:** The routine denoises the images before calculating their Laplacian. 

**Note:** The Lacplacian is calculated on 8-bit image data. I tested computing it on 32-bit image data, and it didn't make any difference.

Testing indicates that this is at least as accurate as manual human focusing. Unfortunately, the current optics appear to be unable to focus perfectly. The best focus achievable appears to be blurred by 5-8 pixels.