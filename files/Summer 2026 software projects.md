# Summer 2026 software projects

Based on an NDHS email to the coaches and software captains of 4/10/2026.

Status as of 7/20/2026:
Even though the ToyPicker project and the Raspberry Pi development environment are intertwined, I have chosen to document them separately because whatever we learn in working with the Raspberry Pi will also come into play in the 2027-2028 season, when the Raspberry Pi becomes the new FTC platform. To test the Raspberry Pi development environment I chose the object recognition portion of the ToyPicker and built a VSCode project around it, ObjectRecognitionXYZ_VSCode_RPi, and put it into Github under the NDHSRK organization.

1. Raspberry Pi systems
My home system is a Raspberry Pi 4 with a 7" monitor. Look at the file **"Develop Python in VSCode on Windows.md"** in thie current project under files\Raspberry Pi and VSCode\ to see the goals of the environment and the steps it took to make it work.

    The next step would be to verify the installation documentation by installing the same configuration on one of our purchased Raspberry Pi 4 systems with a 10.1" Wimaxit monitor. The other purchased Raspberry Pi 4 system can be set up with Coach Maxx's configuration and his ToyPicker hardware.

    The purchased Raspberry Pi 5 system will be for stand-alone development with VSCode installed locally.

2. CalculateXYZ - this project involves both hardware and software with the goal of recognizing and picking up an object located on the FTC field at random distances and angles from the robot. To get an idea of how effective ths technology can be, please look at this video of Team Up-a-Creek's robot from 2025: https://www.youtube.com/watch?v=Aifz1u7NT2Y. Coach Maxx has a prototype hardware/software platform based on a Raspberry Pi 4 and Python running in VSCode. I have three prototype software components working, both in Python, based on a toy picker from Paco Garcia. He has posted an overview and video here: https://medium.com/@pacogarcia3/computer-vision-pick-and-place-for-toys-using-raspberry-pi-and-arduino-68a04874c039, documentation here: https://medium.com/@pacogarcia3/calculate-x-y-z-real-world-coordinates-from-image-coordinates-using-opencv-from-fdxlabs-0adf0ec37cef, and Python source code here: https://github.com/pacogarcia3/hta0-horizontal-robot-arm.

    In anticipation of integration with Coach Maxx's hardware and software I have split Garcia's project into three components
    1. camera calibration, which only needs to be run once with the webcam that will be used with this project.
    2. initial perspective calibration, which also only needs to be run once, based on manual measurements from the toy packer's camera to fixed positions on the field.
    3. object recognition of the actual target using OpenCV.

**STOPPED HERE 7/24/2026 06:00**

There's a lot to talk about here; after we get a prototype toy picker working on the Raspberry Pi and Python do we want to port to the Robot Controller and Java (or possibly c++ if the object recognition is compute intensive)?

**Make sure that c++ development with OpenCV is supported in the FTC SDK. See my FTC Forum exchange about c++ support in the the Vision Portal API.

**Complete**
JavaFXRevolver
I was inspired by the display that Team 26504, the Axle-otls, had in their booth at the LA Regional. They had 3D miniature prints of their robot in every stage of development. It was very effective. I'm not recommending that we copy them, but their idea did get me thinking about how we can differentiate ourselves during judging. Using the Decode game as an example, I thought it would be engaging if we had an animation of the Revolver with a UI that the judges could use to set the intake sequence and the artifact pattern and then see how the Revolver would rotate to the correct position and fire the artifacts in order. JavaFX animation is a great learning experience for anyone who wants to give it a try. As an alternative we could implement next year's simulation in Unity/C#.

**Almost complete**
Finite State Machine for TeleOp
From the point of view of software design I was not happy with the way I architected TeleOp for the Decode game. I've created a PowerPoint presentation of how an FSM is a much better way to go. Anyone who is interested will learn about FSM theory and we'll use Draw.io, which are tools that can produce a UML state machine diagram we can include in the Engineering Notebook.

**Status unknown**
Turret
I'd like to see us make a hardware/software toolkit from one or both of our turret designs. In the interest of generality we can use a TeleOp OpMode to isolate the testing of the turret from the position of the robot on the field and its distance to a target. A gamepad will be sufficient for a driver to select an angle.

Test AprilTag reading from a webcam
In past games we've included AprilTag recognition using a webcam and the FTC SDK VisionPortal. Resurrect this code and test it for angle/distance accuracy.

Automatic thresholding
Reacting to different lighting conditions is always a challenge with image recognition in OpenCV. Working with a custom Python application for the Limelight, I started a project last summer to find the optimal OpenCV settings dynamically. But the Limelight is less than ideal for custom software development (in spite of our success last year - I can go over the reasons). I'd like someone who is interested in OpenCV help to port this project to Java so that we can run it with a webcam. As an alternative, and probably
of higher priority, we can adapt the IntelliJ threshold tester to run on Android Studio as a TeleOp OpMode where the driver adjusts the threshold values (grayscale or HSV) with the gamepad and the program displays the results on the Driver station. There is code from CenterStage that will serve as a base:
 1. public class PixelCountRendering implements CameraStreamRendering (grayscale)
 2. public class BackdropPixelRendering implements CameraStreamRendering BackdropPixelRendering (red channel grayscale)

------------------------------------------------------------------

Presentations
FTC Java Beyond AP CSA
FTC Software Design
XML
Threading
OpenCV
Java parameter passing and comparison with c++ and Python
Java pitfalls: object referencing, comparison with ==
