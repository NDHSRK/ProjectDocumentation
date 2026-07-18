**Setting up a more substantial Python project**

The one-line Hello program is a good way to verify that you can use VSCode on Windows to develop and run code that resides on your Raspberry Pi. But you will need to take a few more steps before you can run a more ambitious project, for example one that needs to load the Python packages numpy and opencv-python.

Under the assumption that you have already set up a remote VSCode development environment for your Pi, now take the following steps:
- Boot up your Raspberry Pi, open VSCode on your Windows system, and open an SSH connection to your Pi by
pressing Ctrl+Shift+P to open the Command Palette. Then type Remote-SSH: Connect to Host.
- You should see the name of your Raspberry Pi; select it for a passwordless connection.
- You will get a new VSCode window; look in the lower left-hand corner of your screen for a notification that the remote connection has been established.

Create Your Project Directory\
Go to Terminal > New Terminal in the top menu (this opens a terminal shell inside your Pi).
Create a new directory for your Python files by running:

mkdir -p VSCodeProjects/python/ObjectRecognitionXYZ_VSCode_RPi

In VSCode, click File > Open Folder. Select the directory you just made and click OK.

Now look at the "Official Microsoft" video - Getting started with VS Code for Python: 
https://www.youtube.com/watch?v=D2cwvpJSBX4

Pay particular attention from 2:32 to 4:00, and follow the instructions for entering the command "Python create environment".

Open up a new terminal window if you don't have one already (click on the three dots next to "Run" in the top menu then select Terminal > New Terminal). The type two commands:

pip install numpy\
pip install opencv-python

Transfer files from an existing project on Windows:
- Click Open Folder in the Explorer to open a directory on your Pi.
- Simply drag and drop your project folder from your local computer's file explorer right into the VS Code file explorer view.

Set up your command line arguments, if needed, by configuring a launch.json file. This allows you to pass parameters seamlessly when using the built-in run or debug functionality.

Step 1: Create the launch file

- Click on the Run and Debug icon in the Activity Bar on the left side of VS Code (make sure View->Appearance->Activity Bar Position is set to Default).
- Click on create a launch.json file.
- Select Python File from the configuration dropdown menu.

Step 2: Add your arguments
- Open the newly created .vscode/launch.json file.
- Inside the configuration block, add an "args" array; separate every flag and value into individual strings within the array.

For example, for the ObjectRecognition project the launch.json file looks like this:

`"args": ["--alliance", "RED", "--image", "front_webcam_01131443_18886_IMG.png"]`

**Important note for using OpenCV**

If your VSCode project on the Pi uses OpenCV and your code has calls that display image output, such as cv2.imshow(), you will get a runtime error.

You can either use cv2.imwrite() to output a file to the Pi's file system and then view the file in VSCode or you can enable X11 forwarding for your project, which is beyond the scopr of this document.
