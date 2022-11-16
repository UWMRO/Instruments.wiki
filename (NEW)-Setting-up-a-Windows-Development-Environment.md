## 1. Overview
- **Just to keep things straightforward, let's not use Ubuntu WSL (for now).** Sorry for the confusion

## 2. Things you need to download (go down the list one by one)
- [Git for Windows](https://gitforwindows.org/) is for managing the files and changes that **happen on your computer.**
- [GitHub CLI](https://cli.github.com/). Not to be confused with Git for Windows. This helps you connect with your GitHub account and the code you have online.
- [VSCode](https://code.visualstudio.com/) is a text editor. If you use another editor, feel free to use (just that it will be easier to be on the same page with VSCode)
- [Conda for Windows](https://conda.io/projects/conda/en/latest/user-guide/install/windows.html) is a platform for using Python and related libraries and tools. Useful for astronomy!

## 3. Using Windows PowerShell (or other Command Line Interfaces, CLIs)
- When opening a CLI, make sure to right-click and select "Run as Administrator." This will help you get pass asking for permission when installing things.

## 4. Setting up GitHub CLI
i. Issue the command on Windows PowerShell
```
gh auth login
```
ii. Pick "Github.com"
iii. Pick "HTTPS"
iv. Pick "Y" (yes)
v. Pick "Login with a web browser"
vi. Copy-and-paste the code they give you in the prompt. Press Enter to open a webpage (the place to paste the code)

## 5. Did you fork UWMRO/Instruments?
- One the top right corner of this webpage, there will be a button that allows you to fork this repo.
- There is a checkbox that asks to fork only the `main` branch. **Uncheck that box.**