### Why I got the "Permission Denial" exception when try to end tasks?

This exception is due to android system cannot verify the requested permission for the running application. The typical exception message is like this:

`java.lang.SecurityException: Permission Denial: restartPackage() from pid=2300, uid=10055 requires`  `android.permission.RESTART_PACKAGES`  
`  at android.os.Parcel.readException(Parcel.java:1218)`  
`  at android.os.Parcel.readException(Parcel.java:1206)`  
`  at android.app.ActivityManagerProxy.restartPackage(ActivityManagerNative.java:2401)`  
`  at android.app.ActivityManager.restartPackage(ActivityManager.java:910)`  
`  ......`

This normally happened when user just upgraded the custom rooted system with APP2SD enabled. During the upgrade, the system may refresh the permission registry for all installed applications, while in this case, the system may not be able to correctly fix the permissions for those applications moved to SD card. Once this exception occurs, it may indicates the system is not functioning properly. You may either need reinstall the application, or restore the system, or contact the ROM author for a solution.

### Why I got the "Package file was not signed correctly" error when try to update the app to a new version?

Every android app need be signed with a signature from the author or official publisher. This is to identify the integrity of the app and ensure the binary is not modified by any third party. Some popular apps may be modified to inject malicious code and turned into a malware to make improper profit.

The safe way is to always download the app from the trusted websites or app markets, e.g. android official website or market. This is even more important when you first time install a new app, because once you installed the trusted version first, later even if you try to install a malicious version, since the signature is different, the android system will automatically block it. This somehow ensures your system is protected.

### Why widgets disappeared in Froyo(2.2) or later android system when moved the app to SD card?

Froyo and later android system have the built-in support to allow user to install the apps to SD card. While this implies that the widgets for this application will be disabled.

Please check out more details from Google: http://developer.android.com/guide/appendix/install-location.html#ShouldNot

If you really want to install the app on SD card but have the widgets functionality at the same time, please search for "**Quick System Info Widget Pack**" in the market. This provides an alternative solution for the widgets support.

### Why ending tasks sometimes doesn't work in Froyo(2.2) or later android system?

Froyo and later android system have tightened its security policy to only allow user applications to end background processes. So generic process killing capability now is only available to system applications. 

For non-rooted system, this means user can only use the system-provided "Force Stop" button in the application details view to end those foreground tasks.

### How can I enter the unlock key?

Goto the **Basic Info** tab and choose **Unlock** from the option menu, you will see the dialog where you can enter the user name and unlock key. Note normally the key is sent by email, as it's sure not a short word, the best way is to use the copy/paste function. For Gmail user, the Gmail app since Froyo has the built-in copy function; for old version or other mail providers, you can access their web interface and use the browser's copy function.

Since version 1.3.7, for users who also have **Barcode Scanner** app installed, it's possible to scan and input the unlock key automatically. Just click the *Scan* button in the unlock dialog.

Since version 1.4.4, you may also have received a "**Click to Unlock**" link in the unlock email. In this case, you can access this email from your android device and simply click the link to unlock. You need select "**Quick System Info PRO**" if get prompted to select the target application to handle the link. Note it's recommended to access the unlock email from Gmail(either web interface or client app) to best retain the mail format. You can forward the mail to your Gmail account if the original target address is from other mail providers.

### How can I remove the notification icons when the app exits?

By default, if you enable the notification icons, when the app exits the icons will still be there and showing the monitoring status. If you only want to see these status when the app runs, just go to the preferences under the "**Basic Info**" tab, toggle off the "**Sticky Notifications**" option. Thus when the app exits, the icons will be removed and the app goes to sleep.

Since version 1.6.9(Pro), you also have the new option to hide the icons from the notification bar but keep the notification details in the pull down list. Note this will still cause additional CPU/MEM consumption used by the notification system.