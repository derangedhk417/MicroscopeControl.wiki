This program provides a command line interface for most of the useful microscope related functionality contained in this repo. 

**Note:** This program won't work correctly if PixelLink Capture is running at the same time.

### Usage

When you run MicroscopeShell.py, it will attempt to connect to the Camera, Stage and Zoom/Focus controller. When it finishes connecting to them, it will present you with a prompt. You can type commands (outlined below) into this prompt in order to control the microscope. You can also move the stage using the Joystick at any point in this process. 

This program will spawn a separate thread that will try to read an image from the camera 25 times per second and display it on screen.

#### Commands

`autofocus`
  
Attempts to automatically focus on whatever is under the microscope lens. It will try to focus in the 0.4 to 0.6 range.
  
`test`