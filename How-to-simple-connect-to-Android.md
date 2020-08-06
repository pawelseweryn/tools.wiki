When you are using Android on your SoC it usually doesn't have ssh server or any other method to connect to it. 
Usually userdebug and eng versions of Android have turned on Development tools with adb. If not - you can turn it on by tapping few times Build in About in Settings:  
https://developer.android.com/studio/debug/dev-options  

Then in Development tools you can check whether adb is turned on and turn on TCP/IP one. After that you can connect to your Android by using SDK Platform Tools:  
https://developer.android.com/studio/releases/platform-tools 

Now you can use adb to push or pull files, install applications, use shell and other stuff:  
https://developer.android.com/studio/command-line/adb