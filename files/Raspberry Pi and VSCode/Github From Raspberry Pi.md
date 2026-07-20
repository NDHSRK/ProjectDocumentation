Q: I have code under VSCode on a Raspberry Pi that I would like to put on Github. Should I create the remote Github repository first?
A: Because your code already exists locally on your Raspberry Pi, the most efficient approach is to use Visual Studio Code's built-in Publish to GitHub feature. This tool automatically builds the remote repository, configures your tracking remotes, and executes your initial commit push all in a single action.

Q: Should I set up the SSH key on the Pi first, before I create the repository and push?
A: Yes, setting up the SSH key first is the best approach.
Setting it up beforehand allows you to link your local code directly to the remote repository using the SSH URL right from the start. This prevents you from having to fix and update the URL later.

**Set up the SSH Key:**\
Complete the SSH key generation and add it to your GitHub settings as outlined in the the file **Github security.md**. Remember: you only need to follow these steps once for each Raspberry Pi you want to configure.

**Set up the local respository and push to Github**

Now that the SSH security with Github has been set up, use the VS Code GUI to create and publish your project directly through the user interface.

1. Open your project folder inside VS Code on your Raspberry Pi.
2. Navigate to Source Control by clicking the source control icon on the left sidebar (or press Ctrl + Shift + G).
3. Initialize the local repository by clicking the Initialize Repository button.
4. Before you hit the blue commit button, do these steps:\
    Open the integrated terminal inside VS Code) and run these two configuration commands:
    
    git config --global user.name "Your Actual Github User Name"\
    git config --global user.email "your_github_email@example.com"\

    Verify the Settings to confirm Git saved your details correctly.
    
    git config --list


5. Publish to GitHub

    Now you'll have to take some extra steps because we want to push to a Github repository under the NDHSRK organization but the VSCode GUI does not support pushing to an organization.
    
    Follow the steps in the document **Publish to Github organization.md**.