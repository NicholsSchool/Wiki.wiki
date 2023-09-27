# Introduction
At Electric Mayhem, we use Visual Studio Code extensively for programming FRC Robots because of its versatility and lightweight nature. However, FTC has been stuck with two options. The primitive and unreliable OnBotJava, great for rapid prototyping, but lacking in features, and the relatively superior Android Studio, with more features, but more bloated and slow. We need a modern hybrid alternative, and here we present the solution. Using VS Code for building FTC classes effortlessly.

# Prerequisites

## Visual Studio Code Extensions

### [Gradle](https://marketplace.visualstudio.com/items?itemName=vscjava.vscode-gradle)
The building process involves using Gradle, although it is not necessary, it may provide helpful features while developing.

### [Extension Pack for Java](https://marketplace.visualstudio.com/items?itemName=vscjava.vscode-java-pack)
Helpful features for programming in Java using VSCode, most likely already installed if you have programmed programmed Java in VSCode before. A package which includes Maven, Project Manager, IntelliSense, Refactoring, and Debugging.

### [Github](https://marketplace.visualstudio.com/items?itemName=GitHub.vscode-pull-request-github) and [Gitlens](https://marketplace.visualstudio.com/items?itemName=eamodio.gitlens)

Useful for quickly committing/pushing code without messing with Git Bash, visualizing and tracking changes. Makes pushing as easy as pressing a button, with full control over which files are staged.

### [Live Share](https://marketplace.visualstudio.com/items?itemName=MS-vsliveshare.vsliveshare)

Real-time collaboration inside VS Code, similar to Google Docs. Useful for programming in groups, especially when not in-person. The process for collaborating is simple, you simply send a link to your partner and they are invited to your code space.

## Java

### [JDK](https://adoptium.net/)
This is a good to have tool for Java development and will prevent headaches in development and following this tutorial.

### [JRE](https://www.java.com/en/download/manual.jsp)
Same as JDK, good to have for Java development, keep up to date.

## Android
This is the most important area as it deals with the tools needed to push code to the robots. All steps to installation will be detailed.

The tools here are for **building the code only.** You do not need these if you are working with someone who can already push code to the RC and you are uncomfortable with setting these up. These tools are heavily **command line based** through the install process, although afterwards they don't need to be meddled with manually.

### Android Command Line Tools

The first step to installing the necessary Android tools to push code to the robots is, ironically, going to the [Android Studio download page](https://developer.android.com/studio#:~:text=Command%20line%20tools%20only). Here, scroll down to the area "Command Line Tools Only" and download the latest version for Windows.

![image](https://github.com/NicholsSchool/Wiki/assets/116019826/8a65be8a-f2f5-40ab-a8d8-ec6fa24b9809)

Once this is completed downloading, create a folder for your Android SDK. This should be in a memorable location, such as `C:\android_sdk`. In this folder, create another folder called `cmdline-tools`. In this folder, create one more folder called `latest`. Finally, drop in the contents of the downloaded zip folder into the `latest` folder, as detailed below:

![image](https://github.com/NicholsSchool/Wiki/assets/116019826/2e75d485-0f63-4808-b5a5-6e93569c4fa5)

Once you are done, verify that your file structure looks like this. It is **VITAL** that the Commandline Tools be in `cmdline-tools > latest`.

![image](https://github.com/NicholsSchool/Wiki/assets/116019826/02864525-90ed-4c3e-981e-8e7bf4af0206)

We have now installed Android SDK Commandline Tools, which will allow us to install the platform tools necessary for pushing code to the robot.

### Android Platform Tools

The next step in preparing your workstation for FTC Android Development is the installation of Android Platform Tools, which will allow for the code to be pushed to and installed on the robot, either OTA (Over-The-Air) or using a cable.

First, ensure you are in the `cmdline-tools > latest > bin` directory. This directory should have these files:

![image](https://github.com/NicholsSchool/Wiki/assets/116019826/c66a17f7-bc6f-4d53-a738-7823abbf48a9)

Here, we need to open up a terminal (preferably Windows PowerShell). On Windows 11, you can simply right-click inside the directory and click `Open in Terminal`.

![image](https://github.com/NicholsSchool/Wiki/assets/116019826/94c49244-7cf4-4dc4-a85d-4293d4163886)

In the terminal window, enter the command `.\sdkmanager --install "platform-tools"`. This will install the Android SDK Platform Tools.

If you are encountering problems with this command, try the following:

- Make sure you are in the correct directory.
![image](https://github.com/NicholsSchool/Wiki/assets/116019826/53b0e90d-3e6b-4cf3-96f8-458e4135eecf)

- Make sure that your JRE and JDK are up-to-date

- Try running the command without the `.\` at the beginning. This is not necessary for some terminals and may cause problems.

You have now successfully installed everything you need to develop with Android and VS Code.

# Development

Now it's time to use these new tools to develop some code for your robot. If you are used to using OnBotJava, this process may be a little bit different to set up, but it is easy to get used to.

## Cloning the FtcRobotController code

The first step to creating an FTC project is cloning the FTC SDK, found at [github.com/FIRST-Tech-Challenge/FtcRobotController](https://github.com/FIRST-Tech-Challenge/FtcRobotController). You will need to `git clone` this into your project folder. This is made a lot easier with the GitHub extension, as you just need to use `Control + Shift + P` to open the Command Palette, and then use the Git:Clone command.

![image](https://github.com/NicholsSchool/Wiki/assets/116019826/620c889a-0ccf-41ab-b45d-1070a59ba2cc)

Then, click "Clone from Github" and search for FtcRobotController. Make sure to select the repository from FIRST-Tech-Challenge.

![image](https://github.com/NicholsSchool/Wiki/assets/116019826/df2109a1-d0b7-4215-b51f-cd9c08d95114)

Choose to clone into the folder for your project, then make sure you select "Open" or "Open in New Window" so that the cloned repository opens up in a new workspace.

## Setting up the repository for your own use

The first step to using the FTC SDK is to make sure you are working in your own GitHub repository instead of the one you just cloned from. To do this, we will again use VS Code's Git interface. Go to the Source Control tab on the sidebar.

![image](https://github.com/NicholsSchool/Wiki/assets/116019826/25f9ba03-856f-4d11-bee1-39e0315d84ec)

Here, make sure that the Git interface is initialized, then use the three dots to navigate to the `Remove Remote` option as shown below.

![image](https://github.com/NicholsSchool/Wiki/assets/116019826/272f1913-6e9a-4bbc-9392-593318243716)

Here, remove the remote to the FtcRobotController github.

![image](https://github.com/NicholsSchool/Wiki/assets/116019826/f8d1371a-836e-4c71-bdf6-47ec3c3f4d3f)

Then, navigate to the `Add Remote` option:

![image](https://github.com/NicholsSchool/Wiki/assets/116019826/35eb3d28-fb73-4aae-976e-9b41f5e2a90f)

Click `Add remote from GitHub` and then choose your project's repository. This should be a **fresh repository made specifically for this project**.

![image](https://github.com/NicholsSchool/Wiki/assets/116019826/ebcad4bb-07a1-41ee-a698-e6bf0cbabd46)

Be sure to name the remote `origin` just like the one we removed.

![image](https://github.com/NicholsSchool/Wiki/assets/116019826/ec0e4729-d920-41b4-8fcc-b2f52f5dab56)

Finally, click the `Publish Branch` button on the Source Control panel, and your repository should now be populated with the FTC SDK Code.

![image](https://github.com/NicholsSchool/Wiki/assets/116019826/ad642d11-a865-401b-b498-af7510016dd3)

You have now initialized the repository on GitHub. Now, let's get to developing.

## Developing using the FTC SDK

If you are used to developing with OnBotJava, you may not be familiar with the complete SDK file structure. However, your team's code should only be stored inside the `TeamCode\src\main\java\org\firstinspires\ftc\teamcode` folder, shown in VS Code like so:

![image](https://github.com/NicholsSchool/Wiki/assets/116019826/73610e7c-23f1-4a5f-afe7-717cc7d76114)

Here, there should be only a README file, but you can add your TeleOp and Auto here, as well as any Constants and HardwareMap classes.

The sample code for Iterative OpMode and Linear OpMode, as well as any others, are contained in the FtcRobotController\src\main\java\org\firstinspires\ftc\robotcontroller\external\samples\ folder, shown in VS Code as:

![image](https://github.com/NicholsSchool/Wiki/assets/116019826/2ccfa3ec-7183-49cc-958d-bacdd7eb2e77)

## Pushing Code to a Robot



## Pushing Code to GitHub
