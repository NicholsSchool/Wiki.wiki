# FTC / How to compile FTC RobotCore classes for use in VSCode Syntax Suggestions

## Introduction
VSCode is our go-to IDE/Code Editor for FRC programming because of the WPILib distro. However, its sleek and uncluttered design and its expandability are major reasons to use them for other projects, such as FTC programming. However, if you've ever tried to program FTC in VSCode, you might have noticed the many `import ___ cannot be resolved` or `___ cannot be resolved to a type` errors when you try to use objects from the **com.qualcomm.robotcore** library. You may have also noticed the lack of code completion/suggestions. All of this is for one reason. Although OnBotJava can reference the robotcore library, VSCode, by default, cannot. However, by using some special programs, we can extract and recompile this library from the Robot Controller APK file.

## Prerequisites
In order to get a working JAR file that VSCode can reference, we need to prepare our workspace to handle all the different filetypes that are used in this process.To do this, you will need to install two extensions for VSCode. If you've used Java in VSCode before, you may already have these extensions. You will also need to install two free programs for decompilation.

### [Project Manager for Java by Microsoft](https://marketplace.visualstudio.com/items?itemName=vscjava.vscode-java-dependency)
![Project Manager for Java](https://user-images.githubusercontent.com/116019826/236653578-91cc393c-0da2-48de-9cbb-a4d3e1ed1d15.png)<br>
This extension will let you import your final JAR file and reference it in your code.

### [Language Support for Java(TM) by Red Hat](https://marketplace.visualstudio.com/items?itemName=redhat.java)
![image](https://user-images.githubusercontent.com/116019826/236654202-116360c1-e0c0-4a3e-8a80-4b7318a1e1bc.png)<br>
This extension provides functionality for building JAR files.

### [JADX](https://github.com/skylot/jadx) (or other DEX decompiler) (use GUI version with built in JRE)
![image](https://user-images.githubusercontent.com/116019826/236654912-683a1ea2-66a9-466b-af28-ce5a139aff5c.png) <br>
Allows you to decompile the DEX files used for storing classes in the Robot Controller APK. You can use any DEX Decompiler, but this one is recommended because of its easy-to-use and uncluttered GUI. Other possible options are **[JD-GUI](http://java-decompiler.github.io/)** and [DEX2JAR](https://github.com/pxb1988/dex2jar).

### [7-Zip](https://www.7-zip.org/)
![image](https://user-images.githubusercontent.com/116019826/236656453-864af833-ec2d-45bb-b8a5-f68c07857053.png)<br>
Allows you to unpack the RobotController APK and extract the DEX files which hold the robotcore classes.

## Step 1: Download the APK
Firstly, you will need to download the latest version of the Robot Controller App from the FTC GitHub. To do this, follow these steps.
- Go to [https://github.com/FIRST-Tech-Challenge/FtcRobotController](https://github.com/FIRST-Tech-Challenge/FtcRobotController).
- Navigate to the latest release (this will be on the **right side** of the screen).<br>
![image](https://user-images.githubusercontent.com/116019826/236656621-5c660638-fcba-4f10-91b1-405b829ffb68.png)
- Under Assets, choose "FtcRobotController-release.apk"<br>
![image](https://user-images.githubusercontent.com/116019826/236656730-516e4d09-793b-4ce3-9994-a51c09f87730.png)
- The APK file should now download to your local machine.

## Step 2: Unpack the APK
Next, we'll need to crack open the file that you just downloaded to get to the DEX files. To do this, follow these steps.
- Right click the file and choose 7-Zip > Open Archive (You will need to have 7-Zip installed for this step)<br>
![image](https://user-images.githubusercontent.com/116019826/236656899-6a9722ed-ec85-4df1-aef4-25b15abb6c0b.png)
- From the window that opens, drag the two files named "classes.dex" and "classes2.dex" out of the file.<br>
![image](https://user-images.githubusercontent.com/116019826/236713764-7042e8a8-200e-416a-97d4-30c0fabb03f4.png)
- You can save these files wherever you wish.

## Step 3: Decompile the DEX files
After you get the class files from the APK,  you will need to decompile them to get to the Java classes. To do this, follow these steps.
- Open JADX (You will need to have JADX installed for this step)
- Click the "Open File" button and select the Classes.dex file from the explorer window that opens.<br>
![image](https://user-images.githubusercontent.com/116019826/236722018-57f76373-0605-4efd-9da2-ecaf023d0094.png)
- Once you see the sidebar populate with the classes and folders, press the save icon at the top of the window to export these classes.<br>
![image](https://user-images.githubusercontent.com/116019826/236841223-57e9f2ae-a5c2-4458-a475-c417f986721e.png)
- Save these classes to a folder named "Classes".<br>
![image](https://user-images.githubusercontent.com/116019826/236844462-dac6d61b-d1c3-4f34-bf6f-75981f2bb903.png)
- Don't worry about the errors and warnings that appear during the export, these are likely missing references for the classes that you are exporting. They will not affect the syntax completion for your code.
- **IMPORTANT!** Remember to repeat this process for the "Classes2.dex" file.

## Step 4: Prepare classes for compilation
You can now consolidate both of your folders into one and delete any unwanted classes. To do this, follow these steps.
- Open both the Classes and Classes2 folders in separate explorer windows.
- Drag the "sources" folder within "Classes" **ON TOP OF** the "Classes2" folder.<br>
![image](https://user-images.githubusercontent.com/116019826/236988652-d7d1f302-c8bf-4198-8c01-9a44f5809d8b.png)
- Delete the classes2 folder as well as any unwanted classes. (com.qualcomm and com.vuforia will be enough for FTC, most of the other classes are android related things)<br>
![image](https://user-images.githubusercontent.com/116019826/236988822-6681b588-10e6-4430-935f-a8157ba24dc7.png)

## Step 5: COMPILATION
Finally, you can take these class files and combine them into a compiled JAR file for use in programming.
- Open VSCode (You will need to have Project manager and Java Language Support addons for this step).
- Click the "Open Folder" Button.<br>
![image](https://user-images.githubusercontent.com/116019826/236996209-ffd3731d-5925-4271-a3de-8c42e9c0ec07.png)
- Navigate to the "sources" folder inside your "Classes" folder and open it.<br>
![image](https://github.com/NicholsSchool/Wiki/assets/116019826/bc77ee18-1e96-43dd-8fb1-b3ed5a065861)
- Open the project manager towards the bottom of the sidebar.<br>
![image](https://github.com/NicholsSchool/Wiki/assets/116019826/48db8fec-2619-43f6-b6f5-3961dbb11b04)
- Click the export button at the top of the project manager section.<br>
![image](https://github.com/NicholsSchool/Wiki/assets/116019826/1bf99566-3c53-4b97-8793-44b2f4a24106)
- At the bottom right, you should recieve a notification that the build has failed. This is normal and due to the errors we saw earlier. However, we only want to compile, so click "Proceed".<br>
![image](https://github.com/NicholsSchool/Wiki/assets/116019826/676b7c5a-1674-49ab-8f6c-c968e514fcd3)
- At this point, you should see some activity in the terminal. This means that the compilation is underway.<br>
![image](https://github.com/NicholsSchool/Wiki/assets/116019826/42fb159f-081f-4c0e-a308-ee3a4adc0442)
- Once the compilation has finished, you should see your final file appear in the "Sources" directory.<br>
![image](https://github.com/NicholsSchool/Wiki/assets/116019826/d1403869-c38e-4921-959d-5ddfc4e77308)
- You can move and rename this file as you wish.

## Step 6: Using your JAR
Great job! You have just finished making your FTC classes JAR. This will help VSCode IntelliSense understand your code better. Let's find out how to use this in a practical application. To do this, follow these steps.
- Open your FTC Project of choice.
- Go to the Project Manager of this project and find "Referenced Libraries"<br>
![image](https://github.com/NicholsSchool/Wiki/assets/116019826/c41e4301-92ee-44ae-a909-27f9d1188c70)
- Click the plus icon and select your JAR file.<br>
![image](https://github.com/NicholsSchool/Wiki/assets/116019826/f007f2a7-283b-44d7-b9a1-8358fd704155)
- You should now see the `cannot be resolved` errors disappear.

## Appendix A: Project Manager not showing up
If you open your classes folder or your FTC Project and do not see the project manager, you can fix it by opening a .java file in the editor. This will tell the extension that you are working on a Java Project and it will initialize.

## Appendix B: Nonsensical Errors
You may see some new errors that don't make sense, such as, "The type __ must implement the inherited abstract method OpModeInternal.newGamepadDataAvailable(Gamepad, Gamepad)". These are obviously not legitimate errors, but to quote [W3Docs](https://www.w3docs.com/snippets/java/how-to-decompile-dex-into-java-source-code.html#:~:text=Keep%20in%20mind,it%20work%20properly.),<br>
> Keep in mind that decompiling DEX files is not an exact science, and the quality of the decompiled source code may vary depending on the complexity of the DEX file and the capabilities of the decompiler. The decompiled source code may not always be 100% accurate, and you may need to make manual adjustments to the code to make it work properly.

These errors can be easily ignored, and if they trip you up too much, you can manually edit the decompiled classes to fix them, and then recompile.