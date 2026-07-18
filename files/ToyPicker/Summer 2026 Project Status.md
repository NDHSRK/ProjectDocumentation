6/1/2026 picking up this project again.

ObjectRecognition does not make use of traceback information in IntoTheDeepErrorHandling.py\
[DONE] Made changes to PyCharm ObjectRecognitionXYZ and propagated them to ObjectRecognitionXYZ_VSCode_Windows.\
[DONE] Propagate these same changes to ObjectRecognitionXYZ_VSCode_RPi

[DONE 7/15/26] Create GitHub repo for ObjectRecognitionXYZ_VSCode_RPi *from the Pi* - use SSH key with GitHub; see saved guidance and screenshots.

**TODO as of 7/15/26**\
Use an actual webcam on the RPi to capture an image of a 2025 sample.

Set up Lamarck (or/and Windows 10 laptop) to connect to the Raspberry Pi (SSH, login tokens, etc.)

Look at Maxx's toy picker code with a view towards integration.

**Danger**: if you have three projects with essentially the same source code:
ObjectRecognitionXYZ (PyCharm)
ObjectRecognitionXYZ_VSCode_Windows
ObjectRecognitionXYZ_VSCode_RPi
You need a way to propagate changes.

7/10/2026
Change of direction: separate initial calibration, now in the PyCharm project InitialPerspectiveCalibrationXYZ,
  which can be run separately on Windows one time for a configuration of the toy picker, and the real-time
  calculations in CalculateXYZ, which will run on the Raspberry Pi to which the toy picker hardware is
  connected.

**TODO** The not-yet-created main driver of the toy picker project on the Raspberry Pi will call components of the
ObjectRecognitionXYZ project to get an image from a webcam and recognize an object of interest,
pass the image coordinates of the center of the object to the function detect_xyz from the project
CalculateXYZ, and then pass the return value of that function, the real-world coordinates, to the software component that drives the
toy picker hardware.

7/7/2026 There are currently several separate but related components of this project:

Camera calibration

>This does not need to be done on the Raspberry Pi. See the PyCharm project CalibrateCameraXYZ. But it produces 4 files that are needed for the real-time calculations on the Pi: cam_mtx.npy, dist.npy, newcam_mtx.npy, and roi.npy. Just copy these over. Using this project I calibrated one of our C920s from the images stored in the files directory.

Initial perspective calibration

>This step does not need to run on the Raspberry Pi but it produces 7 files that are input to the real-time calculations on the Pi: inverse_newcam_mtx.npy,P_mtx.npy, R_mtx.npy, Rt.npy, rvec1.npy, s_arr.npy, and tvec1.npy. See the PyCharm project InitialPerspectiveCalibrationXYZ.

>Run #1 has been completed and validated using Garcia's hardcoded values. 

>Run #2 using our data and Garcia's algorithms. This run cannot be completed until we have fixed thetoypicker hardware and camera configuration. After taking a single snapshot of the 9-dot image from a calibrated webcam mounted at a fixed position on the toy picker, transfer the image to a Windows PC. We can get the coordinates of each dot by using the c++ project CLOpenCVTestbed4/nine_dot_contours on Windows. But note it is also possible to get the coordinates by opening the image in Gimp and just writing down the coordinates of the center point of each dot. We would take the real-world measurements from the same position on the toy picker by following Garcia's method. The real-world and image coordinates then need to be hard-coded into the PyCharm program InitialPerspectiveCalibrationXYZ. 

>InitialPerspectiveCalibrationXYZ and the real-time component CalculateXYZ both call the function PerspectiveUtils.calculate_xyz, which would be duplicated on Windows and the Pi. 

Object recognition

>This component must run on the Raspberry Pi. It determines the image coordinates of the center of a located object as well as its FTC angle.

Calculate XYZ in real-time

>This will be done on the Raspberry Pi and involves the integration of object recognition, calculation of real-world coordinates from image coordinates, and toy picker movement.

Dependencies

-  CalibrateCameraXYZ must run first. The 4 files it creates are input to both InitialPerspectiveCalibrationXYZ and CameraRealWorldXYZ.
-  InitialPerspectiveCalibrationXYZ must run next; it uses the 4 files output by CalibrateCameraXYZ and produces an additional 7 files.
-  CalculateXYZ is the real-time component. It gets the center point of a detected object from ObjectRecognitionXYZ and makes use of the 11 upstream files to get the real-world coordinates of the object. It shares a function, PerspectiveUtils.calculate_xyz with InitialPerspectiveCalibration.py. 

6/30/26 For the latest status of the port of ObjectRecognitionXYZ to the Raspberry Pi see --
C:\Users\lonep\OneDrive\Documents\FTC\FTC 2026 Post Season\CalculateXYZ\Port to VSCode and Raspberry Pi\Raspberry Pi and VS Code\Develop Python in VSCode on Windows.md

6/28/26 review; revised 7/7/2026

To duplicate Garcia's initial perspective calibration, which I reworked/refactored into InitialPerspectiveCalibrationXYZ,
I used his camera calibration and hardcoded real world and image points.

[DONE] separate the camera calibration into its own project, CalibrateCameraXYZ, and create a GitHub repo for it.\
[DONE] calibrate our own C920 webcam #1 with this project.\
[DONE] remove camera calibration from CalculateXYZ.

[DONE] Need object recognition of the dots in NineDotTemplate.jpg and the center coordinates of each dot. In CLOpenCVTestbed4 there two test case directories: nine_dot_circles, which uses HoughCircles, and nine_dot_contours, which uses contour detection and minEnclosingCircle. Tuning HoughCircles is fussy; MinEnclosingCircles gives solid results. 

[DONE] Move CalculateXYZ folder from FTC 2025 Post Season to FTC 2026 Post Season --
C:\Users\lonep\OneDrive\Documents\FTC\FTC 2026 Post Season\CalculateXYZ\CalculateXYZ from FTC 2025 Post Season

Garcia's webpages are saved in OneNote


Historical ...
VS Code project location on Mendel: C:\Users\lonep\VSCodeProjects\Python\ObjectRecognitionXYZ_VSCode_Windows
Opened the project from "recent" or use "Open Folder" not "Open Workspace from File"; see text file explanation ...

Got an IntelliCode error - see text file "Python Intellicode deprecated.txt"
vs code python sorry something went wrong activating Intellicode [Intellicode was deprecated in favor of GitHub Copilot]
[removed Intellicode on Mendel. This did not happen on Lamarck where GitHub Copilot had already been installed.
But I removed GitHub Copilot from Lamarck on 6/9 because I don't think I need it and to make the two systems the same]

Ran the project successfully on Lamarck with its launch.json + Ctrl+fn+F5
Created a GitHub repo for NDHSRK/ObjectRecognitionXYZ_VSCode_Windows
Cloned into Mendel and ran it successfully.

More tools for the Pi
WinSCP - for transferring files. But this can be done in the VSCode UI on Windows.
TigerVNC is installed on Mendel
The purpose of TigerVNC is to allow users to remotely access and control a graphical desktop environment over a network,
operating exactly as if they were sitting directly in front of the machine. Not needed in our environment so far.
