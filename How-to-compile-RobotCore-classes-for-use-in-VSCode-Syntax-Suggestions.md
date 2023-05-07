# How to compile FTC RobotCore classes for use in VSCode Syntax Suggestions

## Introduction
VSCode is our go-to IDE/Code Editor for FRC programming because of the WPILib distro. However, its sleek and uncluttered design and expandability are major reason to use them for other projects, such as FTC programming. However, if you've ever tried to program FTC in VSCode, you might have noticed the many <br>
`import cannot be resolved` <br>
or <br>
`cannot be resolved to a type` <br>
errors when you try to use objects from the **com.qualcomm.robotcore** library. You may have also noticed the lack of code completion/suggestions. All of this is for one reason. Although OnBotJava can reference the robotcore library, VSCode, by default, cannot. However, by using some special programs, we can extract and recompile this library from the Robot Controller APK file.

## Prerequisites
In order to get a working JAR file that VSCode can reference, we need to prepare our workspace to handle all the different filetypes that are used in this process.
<br>
<br>
Firstly, you will need to install two extensions for VSCode. If you've used Java in VSCode before, you may already have these extensions.

### Project Manager for Java by Microsoft
![Project Manager for Java](https://user-images.githubusercontent.com/116019826/236653578-91cc393c-0da2-48de-9cbb-a4d3e1ed1d15.png)
This extension will let you import your final JAR file and reference it in your code.

### Language Support for Java(TM) by Red Hat
![image](https://user-images.githubusercontent.com/116019826/236654202-116360c1-e0c0-4a3e-8a80-4b7318a1e1bc.png)
This extension provides functionality for building JAR files.

## JADX (or other DEX decompiler)
![image](https://user-images.githubusercontent.com/116019826/236654912-683a1ea2-66a9-466b-af28-ce5a139aff5c.png)
Allows you to decompile the DEX files used for storing classes in the Robot Controller APK. You can use any DEX Decompiler, but this one is recommended because of its easy-to-use GUI.

## 7-Zip