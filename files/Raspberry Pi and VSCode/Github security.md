# Github security - passwordless push

Q: How do I set up passwordless pushing to Github from my VSCode project on a Raspberry Pi?\
A: To set up passwordless pushing, you must generate an SSH key pair on your Raspberry Pi and add the public key to your GitHub account.

**Remember: you only need to follow these steps once for each Raspberry Pi you want to configure.**

**Step 1: Generate the SSH Key on the Pi**\
Open the integrated terminal in VS Code on your Raspberry Pi (... Terminal -> New Terminal) and run the following command. Replace the email address with your GitHub email:

ssh-keygen -t ed25519 -C "your_email@example.com"

At the prompt "Enter file in which to save the key" press enter to accept the default location, but if you don't want the default you need to supply the full path, e.g.

 ~/.ssh/id_ftcrp4

Press Enter twice when asked for a passphrase to leave it completely blank. This allows passwordless pushing.

**Step 2: Start the SSH Agent**\
Run these commands to ensure your Pi automatically manages and loads your new security key:\

eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ftcrp4

**Step 3: Copy Your Public Key**\
Display your public key in the terminal so you can copy it.

cat ~/.ssh/id_ftcrp4.pub

Highlight the entire output text (which starts with ssh-ed25519 and ends with your email) and copy it to your clipboard.

**Step 4: Add the Key to GitHub**
1. Open your web browser and log into GitHub.
2. Click your profile picture in the top-right corner and select Settings.
3. In the left sidebar, click SSH and GPG keys.
4. Click the green New SSH key button.
5. In the Title field, give it a recognizable name (e.g., - Raspberry Pi VSCode).
6. Leave the Key type as Authentication Key.
7. Paste your copied text into the Key field.
8. Click Add SSH key (you may be asked to confirm your GitHub password).

**Step 5: Update Your Local Git Repository to Use SSH**
If you previously set up your local repository using an https:// link, Git will still prompt you for your username and password. You must switch it to use the git@github.com: SSH format. I didn't set up the repository in advance.

For an existing repository, inside your VS Code project terminal run this command to remove the old HTTPS link:

git remote remove origin

On both paths add the new SSH link (replace with your Org/User and Repo name)

git remote add origin git@github.com:your-organization-name/your-repo-name.git

Verify the link now starts with git@github.com\
git remote -v

**Step 6: Test the Connection**\
Run this command to test your connection to GitHub:

ssh -T git@github.com

Note: The terminal will ask if you want to continue connecting. Type yes and hit Enter. You should see a success message containing your GitHub username. You can now use the VS Code interface or run git push without ever entering a password.

Here are the results of the ssh -T command on my system;

ssh -T git@github.com\
The authenticity of host 'github.com (20.29.134.23)' can't be established.\
ED25519 key fingerprint is SHA256:+DiY3wvvV6TuJJhbpZisF/zLDA0zPMSvHdkr4UvCOqU.\
This key is not known by any other names.\
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes\
Warning: Permanently added 'github.com' (ED25519) to the list of known hosts.\
Hi AusreisserSF! You've successfully authenticated, but GitHub does not provide shell access