# How to compile FTC RobotCore classes for use in VSCode Syntax Suggestions

## Introduction
VSCode is our go-to IDE/Code Editor for FRC programming because of the WPILib distro. However, its sleek and uncluttered design and expandability are major reason to use them for other projects, such as FTC programming. However, if you've ever tried to program FTC in VSCode, you might have noticed the many <br>
`import cannot be resolved` <br>
or <br>
`cannot be resolved to a type` <br>
errors when you try to use objects from the **com.qualcomm.robotcore** library. You may have also noticed the lack of code completion/suggestions. All of this is for one reason. Although OnBotJava can reference the robotcore library, VSCode, by default, cannot. However, by using some special programs, we can extract and recompile this library from the Robot Controller APK file.

## Prerequisites
In order to get a working JAR file that VSCode can reference, we need to prepare our workspace to handle all the different filetypes that are used in this process.To do this, you will need to install two extensions for VSCode. If you've used Java in VSCode before, you may already have these extensions. You will also need to install two free programs for decompilation.

### Project Manager for Java by Microsoft
![Project Manager for Java](https://user-images.githubusercontent.com/116019826/236653578-91cc393c-0da2-48de-9cbb-a4d3e1ed1d15.png)<br>
This extension will let you import your final JAR file and reference it in your code.

### Language Support for Java(TM) by Red Hat
![image](https://user-images.githubusercontent.com/116019826/236654202-116360c1-e0c0-4a3e-8a80-4b7318a1e1bc.png)<br>
This extension provides functionality for building JAR files.

### JADX (or other DEX decompiler)
![image](https://user-images.githubusercontent.com/116019826/236654912-683a1ea2-66a9-466b-af28-ce5a139aff5c.png) <br>
Allows you to decompile the DEX files used for storing classes in the Robot Controller APK. You can use any DEX Decompiler, but this one is recommended because of its easy-to-use and uncluttered GUI. Other possible options are **[JD-GUI](http://java-decompiler.github.io/)** and [DEX2JAR](https://github.com/pxb1988/dex2jar).

### 7-Zip
![image](https://user-images.githubusercontent.com/116019826/236656453-864af833-ec2d-45bb-b8a5-f68c07857053.png)<br>
Allows you to unpack the RobotController APK and extract the DEX files which hold the robotcore classes.

## Step 1: Download the APK
Firstly, you will need to download the latest version of the Robot Controller App from the FTC GitHub. To do this, follow these steps.
- Go to [https://github.com/FIRST-Tech-Challenge/FtcRobotController](https://github.com/FIRST-Tech-Challenge/FtcRobotController).
- Navigate to the latest release (this will be on the **right side** of the screen.<br>
![image](https://user-images.githubusercontent.com/116019826/236656621-5c660638-fcba-4f10-91b1-405b829ffb68.png)
- Under Assets, choose "FtcRobotController-release.apk"<br>
![image](https://user-images.githubusercontent.com/116019826/236656730-516e4d09-793b-4ce3-9994-a51c09f87730.png)
- The APK file should now download to your local machine.

## Step 2: Unpack the APK
Next, we'll need to crack open the file that you just downloaded to get to the DEX files. To do this, follow these steps.
- Right click the file and choose 7-Zip > Open Archive (You will need to have 7-Zip installed for this step)<br>
![image](https://user-images.githubusercontent.com/116019826/236656899-6a9722ed-ec85-4df1-aef4-25b15abb6c0b.png)

