# Develop Python code in VSCode on Windows but run on a Raspberry Pi

A: The most seamless way to develop Python code in VS Code on Windows and run it on a Raspberry Pi is by using the official Microsoft Remote - SSH extension. This method lets you write code on Windows while your workspace files, terminal, and Python debugger run natively on the Raspberry Pi.

**Step 0: follow the standard instructions to install the Raspbian Linux OS on the Raspberry Pi.**

For our installations use the manual that comes with the Vilros packaged system. During installation you will need to connect a display, keyboard, and mouse to your Pi.

Select a host name and user name that don't conflict with any of our other Pi systems.

Make sure you connect the Raspberry Pi to the same local network as your Windows PC.

After you've completed all of the steps shown in this document, you can disconnect the display, keyboard, and mouse from your Pi and run your programs remotely from VSCode on Windows. In this way you can run your Pi as an embedded system.

**Step 1: Prepare the Raspberry Pi**

Enable SSH on your Pi. You can do this by opening a terminal session on the display connected directly to your Pi and running sudo raspi-config, navigating to Interface Options, and selecting SSH to enable it. Find your Pi's IP address by running hostname -I in the Pi terminal.

**Step 2: Install the Remote - SSH Extension in VS Code**

Open VS Code on your Windows machine.\
Click on the Extensions icon on the left sidebar (or press Ctrl+Shift+X).\
Search for Remote - SSH (published by Microsoft) and click Install.

**Step 3: Connect VSCode on Windows to the Raspberry Pi**

Press Ctrl+Shift+P in VSCode to open the Command Palette.
Type and select Remote-SSH: Connect to Host. Choose Add New SSH Host and type your connection string: username@your_pi_ip (e.g. pi@192.168.1.50).

Select your Windows SSH configuration file (usually the default one under C:\Users\YourName\.ssh\config) to save the host. I didn't have this file so I created it by following the model in the Bronson Phillippa YouTube video (start at the beginning
but stop at :57, before he sets up a public/private key password - we'll get to this below). See https://www.youtube.com/watch?v=Lt65Z30JcrI.

Click Connect in the bottom-right popup notification, select Linux as the platform if prompted, and enter your Raspberry Pi user password. You will see a green badge in the bottom-left corner of VS Code that says SSH: <your_pi_ip> once you are successfully connected.

**Connection Refinements**

The Caroline Dunn YouTube video mentions setting up a static IP for the Pi; this requires configuring the router. Start at 1:12 in https://www.youtube.com/watch?v=AiHyxkmdwEc. So far I haven't needed to do this.

An alternative may be a direct connection via an ethernet cable. See https://www.circuitbasics.com/how-to-connect-to-a-raspberry-pi-directly-with-an-ethernet-cable/.

**Definitely** set up SSH Key-Based Authentication so you can log in without typing your password every time. Go back to the Bronson Philippa video at :57 and watch to 2:45.

RSA keys are now deprecated so you'll see the following when you enter ssh-keygen.exe:\
Generating public/private ed25519 key pair.
Enter file in which to save the key (C:\Users\lonep/.ssh/id_ed25519)

I gave the public key a name that includes the identifier of the PC from which I want to connect to the Raspberry Pi (Mendel), id_client_mendel.pub.

See also the notes to the video where there's a link to
written instructions here: https://chrisjhart.com/Windows-10-ssh-copy-id/. **However**, there are a couple of updates: 1. the use of rsa keys has been superseded in keygen and 2. the arguments to the Windows "type" command are slightly different. So instead of this:

**obsolete** - from the Chris Hart link\
type $env:USERPROFILE\.ssh\id_rsa.pub | ssh {IP-ADDRESS-OR-FQDN} "cat >> .ssh/authorized_keys"

**use the next line as a model**, and make sure to include the word "type" in the PowerShell command:\
type C:\Users\lonep\.ssh\id_client_mendel.pub | ssh toypicker@192.168.1.118 "mkdir -p .ssh && cat >> .ssh/authorized_keys"

**Remember to replace** C:\Users\lonep\.ssh with the correct path to the hidden .ssh directory on your PC, **replace** id_client_mendel.pub with the name you have given to the public key file in your ssh-keygen.exe command, and **replace** "toypicker" with the host name you chose during installation. **Note** including toypicker@192.168.1.118 was necessary to avoid a permission error, so make sure to use your Pi's host name and IP address.

Add the path to the private key (using your name) to .ssh/config\
IdentityFile ~/.ssh/id_client_mendel

Go back to the Extensions tab (Ctrl+Shift+X) while connected.
You will notice a section titled SSH: [Your Pi IP Address] - INSTALLED. Search for the Python extension by Microsoft and click Install on SSH: [Your Pi's IP Address]. This installs the extension directly on the Pi so it can handle auto-complete and debugging natively. On my Pi this extension was already installed.

**Step 4: Write and Execute a simple test program**

Configure the Python Environment on the Pi by using the Integrated Terminal in VSCode on Windows.
1. Open a new terminal session inside VS Code by going to Terminal > New Terminal in the top menu.
Your terminal prompt will automatically target your Raspberry Pi file system.
2. Once Python is installed, press Ctrl+Shift+P, type Python: Select Interpreter, and select the Python version installed on your Pi, e.g. 3.13.5 usr/bin/python
2. Run the standard mkdir Linux command to create a project directory under your home directory, e.g.

    mkdir -p VSCodeProjects/python/hello

3. In the VSCode Explorer walk down the directory tree, starting with VSCodeProjects, until you reach the "hello" directory, then click OK. 
4. Create a new file named hello.py inside the open folder.
Enter the single line print("Hello ToyPicker") and save the file with Cntl+S.
5. To run the program just hit Cntl+F5 to run without debugging.

**Step 5: Shut down the Raspberry Pi**

Shut down the Pi remotely from a terminal session in VSCode.
If a terminal session is not already open at the bottom of your VSCode window, open a new terminal by going to Terminal > New Terminal in the top menu. Then type in the next line and enter your password at the prompt:

sudo shutdown -h now

Disconnect VSCode from the Pi so that VSCode won't attempt to reestablish a connection:

- Using the main Menu: Click File > Close Remote Connection.

- Or just close VSCode: Simply closing the VS Code window or quitting the application will safely terminate your client session.

