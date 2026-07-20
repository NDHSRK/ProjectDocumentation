# Publish to a Github organization

Q: In VSCode how can I publish a local git repo to a specific organization in Github?

A: The default "Publish to GitHub" button in VS Code does not allow you to select an organization; it automatically publishes directly to your personal GitHub account.

To publish a local repository to a specific organization, you must use one of the two straightforward workarounds outlined below.

**Method 1:**\
 Create the Org Repo First (Recommended)\
 This is the most reliable method and completely bypasses the personal account limitation.
 
 1. Go to GitHub in your browser and create a new repository inside your organization (leave it empty without a README or .gitignore).
 2. Copy the SSH repository URL (because we've already set up SSH authentication).
 3. Open your project in Visual Studio Code.
 4. Open the Source Control tab (Ctrl+Shift+G or Cmd+Shift+G) and click Initialize Repository if you have not already done so. Commit your current files locally.
 5. Open the Command Palette (Ctrl+Shift+P), type Git: Add Remote, and press Enter.
 6. Provide a remote name (usually origin), paste the organization repository URL you copied earlier, and press Enter.
 7. Click the Publish Branch or Sync Changes button in the Source Control panel to push your code.
 
**Method 2:**\
 Use the GitHub CLI inside the VS Code Terminal.\
 1. Open the integrated terminal in VS Code.
 2. Initialize and commit your repository locally if you haven't already done so:\
 git init\
 git add .\
 git commit -m "Initial commit"\

3. Run the following command to create and link the organization repository natively:\
  gh repo create Your-Organization-Name/your-repo-name --public --source=. --remote=origin

4. Change --public to --private depending on your privacy preference.
5. Push your local branch to the newly created repository:\
  git push -u origin main