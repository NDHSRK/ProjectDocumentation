# Summer 2026 software projects

Based on an NDHS email to the coaches and software captains of 4/10/2026.\
Latest update: 8/6/2026**

Even though the ToyPicker project and the Raspberry Pi development environment are intertwined, I have chosen to document them separately because whatever we learn in working with the Raspberry Pi will also come into play in the 2027-2028 season, when the Raspberry Pi becomes the new FTC platform. To test the Raspberry Pi development environment I chose the object recognition portion of the ToyPicker and built a VSCode project around it, ObjectRecognitionXYZ_VSCode_RPi, and put it into Github under the NDHSRK organization.

**1. Raspberry Pi systems (ready for next steps)**

My home system is a Raspberry Pi 4 with a 7" monitor. Look at the file **"Develop Python in VSCode on Windows.md"** in thie current project under files\Raspberry Pi and VSCode\ to see the goals of the environment and the steps it took to make it work.

    The next step would be to verify the installation documentation by installing the same configuration on one of our purchased Raspberry Pi 4 systems with a 10.1" Wimaxit monitor. The other purchased Raspberry Pi 4 system can be set up with Coach Maxx's configuration and his ToyPicker hardware.

    The purchased Raspberry Pi 5 system will be for stand-alone development with VSCode installed locally.

**2. CalculateXYZ (ready for integration)**

This project involves both hardware and software with the goal of recognizing and picking up an object located on the FTC field at random distances and angles from the robot. To get an idea of how effective ths technology can be, please look at this video of Team Up-a-Creek's robot from 2025: https://www.youtube.com/watch?v=Aifz1u7NT2Y. Coach Maxx has a prototype hardware/software platform based on a Raspberry Pi 4 and Python running in VSCode. I have three prototype software components working, both in Python, based on a toy picker from Paco Garcia. He has posted an overview and video here: https://medium.com/@pacogarcia3/computer-vision-pick-and-place-for-toys-using-raspberry-pi-and-arduino-68a04874c039, documentation here: https://medium.com/@pacogarcia3/calculate-x-y-z-real-world-coordinates-from-image-coordinates-using-opencv-from-fdxlabs-0adf0ec37cef, and Python source code here: https://github.com/pacogarcia3/hta0-horizontal-robot-arm.

    In anticipation of integration with Coach Maxx's hardware and software I have split Garcia's project into four components:
    1. CalibrateCameraXYZ, which only needs to be run once with the webcam that will be used with this project. The public Github repository is: https://github.com/NDHSRK/CalibrateCameraXYZ.
    2. InitialPerspectiveCalibrationXYZ, which also only needs to be run once, based on manual measurements from the toy packer's camera to fixed positions on the field. The public Github repository is: https://github.com/NDHSRK/InitialPerspectiveCalibrationXYZ.
    3. ObjectRecognitionXYZ, which performs object recognition of the actual target using OpenCV. The public Github repositories are: https://github.com/NDHSRK/ObjectRecognitionXYZ (the original implementation in Python under PyCharm on Windows), https://github.com/NDHSRK/ObjectRecognitionXYZ_VSCode_Windows (a port of the PyCharm project to VSCode on Windows), https://github.com/NDHSRK/ObjectRecognitionXYZ_VSCode_RPi (a port of ObjectRecognitionXYZ_VSCode_Windows to VSCode running remotely on a Raspberry Pi).
    4. CalculateXYZ, which isolates Garcia's crucial transformation of image coordinates to real-world locations.

There's a lot to talk about here; after we get a prototype toy picker working on the Raspberry Pi and Python do we want to port to the Robot Controller and Java (or possibly c++ if the object recognition is compute intensive)?

**I've submitted a twice unanswered question to the FTC Community Forum** asking for assurance that c++ development with OpenCV is supported in the FTC SDK.

**3. JavaFXRevolver (complete)**

I was inspired by the display that Team 26504, the Axle-otls, had in their booth at the LA Regional. They had 3D miniature prints of their robot in every stage of development. It was very effective. I'm not recommending that we copy them, but their idea did get me thinking about how we can differentiate ourselves during judging. Using the Decode game as an example, I thought it would be engaging if we had an animation of the Revolver with a UI that the judges could use to set the intake sequence and the artifact pattern and then see how the Revolver would rotate to the correct position and fire the artifacts in order. JavaFX animation is a great learning experience for anyone who wants to give it a try. As an alternative we could implement next year's simulation in Unity/C#.

**4. Finite State Machine for FTC TeleOp and IntelliJ (complete)**

From the point of view of software design I was not happy with the way I architected TeleOp for the Decode game. I've created a PowerPoint presentation of how an FSM is a much better way to go. Anyone who is interested will learn about FSM theory and UML state machine diagrams, for which we'll use a free tool called QM. We can include our diagrams in the Engineering Notebook.

There are two FSM implementations: an FSM for a subset of intake as a TeleOp OpMode and an implementation in IntelliJ that can be used for prototyping an testing. The Powerpoint presentation contains details and the names of the Github repositories.

**5. Test AprilTag reading from a webcam (ready to test)**

In past games we've included AprilTag recognition using a webcam and the FTC SDK VisionPortal. To retest AprilTag recognition and it accuracy, use the sample TeleOp OpMode ConceptAprilTagLocalization and pay attention to the many options that are commented out.

For the Decode game, the AprilTag library utilizes the 36h11 tag family. In the FTC Software Development Kit (SDK), teams can call getCurrentGameTagLibrary() to automatically load the specific seasonal AprilTags into their robot's vision processor.

Follow the usual method of copying the example OpMode into our teamcode/teleop/sample package.

**6. Automatic thresholding (almost done except for the handling of regions of interest)**

Reacting to different lighting conditions is always a challenge with image recognition in OpenCV. Working with a custom Python application for the Limelight, I started a project in summer 2025 to find the optimal OpenCV settings dynamically. But the Limelight is less than ideal for custom software development (in spite of our success in 2025 - I can go over the reasons).

It's better to put the adjustments to the OpenCV settings that are affected by lighting into an OpMode that a driver can run
during the initialization phase of Autonomous. There's precedent for this: for the CenterStage game we had an OpMode called the PixelCountViewer that gave the driver a way of setting grayscale thresholding parameters via the gamepad buttons, reviewing the effect on the OpenCV transformation of a webcam image on the Driver Station, and saving the parameters to an XML file that would be read by the Autonomous OpMode.

Since we don't know what kind of image recognition will be required in the 2026-2027 game, I have implemented
a basic pipeline that coverts a webcam image from color to grayscale and thresholds it using a value that can
be set in an XML file. The code is in the Github repository FtcDecode_11.1.0_Post_Season in the file
teamcode.teleop.opmodes.configure/SetGrayscaleThreshold.java and the related file GrayscaleThresholdProcessor,
which conforms to the VisionPortal API.

**7. General-purpose Turret (status unknown**

I'd like to see us make a hardware/software toolkit from one or both of our turret designs. In the interest of generality we can use a TeleOp OpMode to isolate the testing of the turret from the position of the robot on the field and its distance to a target. A gamepad will be sufficient for a driver to select an angle.

**Powerpoint Presentations**

Finite State Machines for FTC
FTC Java Beyond AP CSA v1.2
FTC Software Development Introduction v2.0
XML Technologies
Multithreading for FTC
Image Recognition in FTC using OpenCV
Java parameter passing and comparison with c++ and Python
Java pitfalls: object referencing, comparison with ==
