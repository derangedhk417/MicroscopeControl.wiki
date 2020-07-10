Welcome to the MicroscopeControl wiki!

This wiki is primarily concerned with documenting all of the quirks and unexpected behaviors encountered in the hardware during the development of this code. It is divided into one page per code file (for the most part).

## Available Functions

What follows is a list of available functions exposed by the MicroscopeController class. Many of these functions take a significant amount of time to execute because they do not return until the physical device has stopped moving. These functions provide an asynchronous callback functionality. See below for details.

### Camera Functions

`camera.startCapture(self)`

This needs to be called to put the camera driver in a state where it can take images.

`camera.endCapture(self)`

Call this when you're done taking images. I'm not certain whether or not this is important.

`camera.enableAutoExposure(self)`

This will cause the camera to automatically adjust its exposure time until the image is not excessively bright or dark.

`camera.disableAutoExposure(self)`

This will turn off the automatic exposure adjustment. I still need to implement manual exposure adjustment.

`camera.getFrame(self, convert=False)`

Retrieves a frame from the camera as a NumPy ndarray. This will have shape `(height, width, 3)`. By default, the channels will be ordered BGR. If you pass `convert=True` as an argument, this function will return an array with channels ordered RGB.

### Stage Functions


