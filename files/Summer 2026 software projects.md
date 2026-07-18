# Summer 2026 software projects

Current project as of 6/12/2026: CalculateXYZ, starting with getting ObjectRecognitionXYZ_VSCode_RPi
to work remotely on the Raspberry Pi from the Mendel desktop.

Based on an NDHS email to the coaches and software captains of 4/10/2026.

I've been going over my notes for potential summer projects. I believe all of these will add to our repertoire and will offer significant learning opportunities. Here's what I've come up with so far:

CalculateXYZ - this project involves both hardware and software to replicate the autonomous sample picking that Team Up-a-Creek executed so well last year (I've sent most of you some video links and my comments). Maxx has a prototype hardware/software platform based on a Raspberry Pi 4 and Python running in VSCode. I have two prototype software components working, both in Python:
 1. Translation from image coordinates to real-world positions using Paco Garcia's toy picker as a model (Python in PyCharm).
 2. OpenCV image recognition of IntoTheDeep samples (project ObjectRecognitionXYZ in both PyCharm and VSCode); previous versions exist as SimpleContours in IntelliJ/Java (IJOpenCVTestbed4) and CLion/c++ (CLOpenCVTestbed4).

There's a lot to talk about here; after we get a prototype toy picker working on the Raspberry Pi and Python do we want to port to the Robot Controller and Java (or possibly c++ if the object recognition is compute intensive)?

**Make sure that c++ development with OpenCV is supported in the FTC SDK. See my FTC Forum exchange about c++ support in the the Vision Portal API.

Raspberry Pi systems
PY home system: Raspberry Pi 4 with a 7" monitor. As an experiment configure this system to run VSCode remotely with an X11 bridge to display graphical output
from the application. If this works, install the same configuration on one of our purchased Raspberry Pis systems with a 10.1" Wimaxit monitor. The oter purchased Raspberry Pi 4 system can be set up with Maxx's configuration.

The purchased Raspberry Pi 5 system will be for stand-alone development with VSCode installed locally.

JavaFXRevolver
I was inspired by the display that Team 26504, the Axle-otls, had in their booth at the LA Regional. They had 3D miniature prints of their robot in every stage of development. It was very effective. I'm not recommending that we copy them, but their idea did get me thinking about how we can differentiate ourselves during judging. Using the Decode game as an example, I thought it would be engaging if we had an animation of the Revolver with a UI that the judges could use to set the intake sequence and the artifact pattern and then see how the Revolver would rotate to the correct position and fire the artifacts in order. JavaFX animation is a great learning experience for anyone who wants to give it a try. As an alternative we could implement next year's simulation in Unity/C#.

Finite State Machine for TeleOp
From the point of view of software design I was not happy with the way I architected TeleOp for the Decode game. I've created a PowerPoint presentation of how an FSM is a much better way to go. Anyone who is interested will learn about FSM theory and we'll use Draw.io, which are tools that can produce a UML state machine diagram we can include in the Engineering Notebook.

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