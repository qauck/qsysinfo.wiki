# Introduction 

Quick System Info is an utility application for quick access of the basic system information for your Android platform, including information for CPU, memory, SD Card, running processes, network states and installed applications. 

# FAQ

Check out the [FAQ](https://github.com/qauck/qsysinfo/wiki/FAQ) for frequently asked questions.

# Features

## Basic Info

The **Basic Info** screen lists miscellaneous information about current system. 

Items in gray provide read-only information. Items in white allow you to click and trigger further actions.

### Preferences

 * **Show Info Icon**  
 Specifies if show the shortcut icon in the notification area to launch Quick System Info.

 * **Show Task Killer Icon**  
 Specifies if show the shortcut icon in the notification area to kill all running tasks.

 * **Automatic Icons**  
 Specifies if show the shortcut icons in the notification area automatically after phone reboots.

 * **Default Email Address**  
 Specifies the default email address used by the send actions.

 * **Default Tab**  
 Specifies the default active tab when you launch Quick System Info.

 * **Configure Widgets**  
 Enables or disables the widgets.

### Memory

The **Memory** action shows you the detailed information about current memory usage.

### Processor

The **Processor** action shows you the detailed information about current processor.

### Network

The **Network** action shows you the detailed information about current active network connection.

### Battery

The **Battery** action shows you detailed information about current battery status.

### Sensor

The **Sensor** action shows you detailed information about available sensors in current system.

### View Logs

The **View Logs** action allows you to check the "Dmesg" and "Logcat" logs in a more visible way.

The log level is represented by colored titles:

 * **Dmesg**

 <font color="magenta">[*●*]</font> Emergency

 <font color="#F183BD">[*●*]</font> Alert

 <font color="#8737CE">[*●*]</font> Critical

 <font color="red">[*●*]</font> Error

 <font color="yellow">[*●*]</font> Warning

 <font color="cyan">[*●*]</font> Notice

 <font color="green">[*●*]</font> Info

 <font color="gray">[*●*]</font> Debug

 * **Logcat**

 <font color="gray">[*●*]</font> Verbose

 <font color="cyan">[*●*]</font> Debug

 <font color="green">[*●*]</font> Info

 <font color="yellow">[*●*]</font> Warning

 <font color="red">[*●*]</font> Error

 <font color="magenta">[*●*]</font> Fatal

By long-click the log item, you can see option to copy the selected log content to system clipboard.

You can also send the log content in Plain Text, HTML or CSV format, whether compressed or not.

#### Preferences

 * **Log Level**  
 Specifies the minimum log level you want to view.
 * **Ring Buffer**  
 Specifies the ring buffer type for the log. This is only available for Logcat.
 * **Tag Filter**  
 Specifies the partial string appears in log tag as the filter. This is only available for Logcat.
 * **PID Filter**  
 Specifies the process id as the filter. This is only available for Logcat.

### Send Report

The **Send Report** action allows you to collect all available information in one shot.

The report format can be Plain Text or HTML, compressed or not.

## Applications

The **Applications** screen lists all the installed applications in current system. 

The check box for each item allows you to select multiple applications and export them to the preferred backup folder.

When you tap on individual item, it will bring up another screen and show more details about the application, where you can do more operations like uninstall application, clear application data or application cache.

By long-click the application item, you can see other actions you can perform. 

### Preferences

 * **Backup Folder**  
 Specifies the default location for exporting applications.

 * **Application Type**  
 Specifies the application type you want to show in the list.

 * **Show Application Size**  
 Specifies if display the size info for each application.

 * **Show Application Date**  
 Specifies if display the install date for each application.

 * **Show Application Icon**  
 Specifies if display the icon for each application.

 * **Show Backup State**  
 Specifies if check application backup state and display in different colors.

 * **Default Tap Action**  
 Specifies the default action when tap the application item.

 * **Sort**  
 Specifies the sort settings.

### Backup States

If the **Show Backup State** option is enabled, applications with different backup state are represented with different colors:

 <font color="#00bb00">[*●*]</font> Backuped with exactly same version

 <font color="yellow">[*●*]</font> Backuped with lower version

 <font color="#F183BD">[*●*]</font> Backuped with higher version

 <font color="white">[*●*]</font> Not backuped

### Protected Applications

You may see a special ![lock](http://ywunqg.bay.livefilestore.com/y1pp2wwgMnhm52EJTB38ptJM6Dyi811JkEQfnkGqeJ_Ou1iT4smExUa00uYQ-aFg4LaJU9H7iI-k7jN9nwumUKzTkzX7GiVJlr7/lock.png?psid=1) icon for certain applications. This means these applications are *protected*. Normally protected applications are not allowed to be copied out of the internal storage.

### Batch Uninstall and Share

When application items are selected, you can do a batch-uninstall or share the application info through the options menu.

### Restore Applications

The **Restore Applications** screen shows all the user applications that previously exported to the backup folder and allows you to do a quick reinstall.

By long-click the application item, you can see other actions you can perform.

Applications with different installation state are represented with different colors:

 <font color="#00bb00">[*●*]</font> Installed with exactly same version

 <font color="yellow">[*●*]</font> Installed with lower version

 <font color="#F183BD">[*●*]</font> Installed with higher version

 <font color="white">[*●*]</font> Not installed

#### Preferences

 * **Restore Folder**  
 Specifies the search folder for applications to restore.

 * **Search Subfolder**  
 Specifies if search the subfolder recursively.

 * **Show File Size**  
 Specifies if display the size info for each file.

 * **Show File Date**  
 Specifies if display the date info for each file.

 * **Show File Path**  
 Specifies if display the path info for each file.

 * **Sort**  
 Specifies the sort settings.

## Processes

The **Processes** screen lists all the running applications in current system. Note the list is already pre-filtered to hide some system processes to avoid inadvertent operations.

Tap on individual item will end the associated task, tap on the header view will end all the tasks.

The color of the item denotes the importance for each process:

 <font color="cyan">[*●*]</font> Foreground

 <font color="green">[*●*]</font> Visible

 <font color="gray">[*●*]</font> Service

 <font color="yellow">[*●*]</font> Background

 <font color="white">[*●*]</font> Empty

By long-click the process item, you can see other actions you can perform on the selected task.

### Preferences

 * **Update Speed**  
 Specifies the refresh rate for updating the process items.

 * **Show Memory Usage**  
 Specifies if display the memory usage for each process.

 * **Show CPU Usage**  
 Specifies if display the CPU usage for each process.

 * **Show System Process**  
 Specifies if display system processes to check their CPU and memory footprint as well. System process is always protected and cannot be ended.

 * **End Task Warning**  
 Specifies if show a prompt message when tap to end tasks in the processes screen. Note if you choose to end tasks from menu, it always show no prompt.

 * **Default Tap Action**  
 Specifies the default action when tap the process item.

 * **Sort**  
 Specifies the sort settings.

 * **Ignore**  
 Specifies the ignore settings. In "Protected" mode, the ignored item will be prevented from being ended.

## Net States

The **Net States** screen lists all the active network connections in current system.

If "Remote Information Query" is enabled, tap on each connection item will invoke detailed information about the remote IP address, where you can view the host name, IP location info and further locate it in the Google Map (if available). The host name is also clickable which will redirect you to the remote web site.

By long-click the connection item, you can see option to copy the remote address info to system clipboard.

### Preferences

 * **Update Speed**  
 Specifies the refresh rate for updating the connection items.

 * **Remote Information Query**  
 Specifies if remote information query is enabled. "Wi-Fi Only" means it's enabled only when Wi-Fi connection is available.

 * **Display Remote Name**  
 Specifies if show remote host name or still IP address after remote query.

 * **Show Local Address**  
 Specifies if show local address info for each connection.

 * **Sort**  
 Specifies the sort settings.

# PRO Features

Following features are only available in the **PRO** version. **PRO** version is ad-supported, but can be unlocked by donations.

## Holo Theme Support

The PRO version supports the new Holo theme introduced by ICS and later android version, which looks better on some devices.

## Properties Viewer

The **Properties Viewer** is a shortcut to view low-level system properties. This is useful for those advanced users. 

You can also send the properties content as plain text.

## Live CPU/Memory/Wi-Fi Activity Monitor

When the notification area icons are enabled, you can choose to show live CPU/Memory/Wi-Fi activity icons respectively. When notification area get expanded, you can further see details of these activities.

You can also see the history graph for the CPU/MEM usage if it's enabled in the preferences.

### Floating Live Monitor

For ICS and newer android version, the live monitor can be detached from the notification area and placed on top of other applications. This is convenient when you want to monitor the status while still seeing the applications running.

## One-click Cache Cleaner

You can one-click to clear the cache for all applications in system. A widget is provided as a shortcut to this function.

## History Cleaner

You can also invoke the *History Cleaner* to clear the search history for browser or other applications. Note the 'Read/Write Bookmark' permission is needed to clean the history for 'Browser' app.

## Secondary Sort

The sorting for each view supports the primary and secondary options, which can provide better sorting results.

## Extra Application States

In the **Applications** tab, you may find there are some additional icons displayed for some applications. They hold the following meanings:

 * ![sdinstalled](http://public.bay.livefilestore.com/y1pceZ9048FcJzrhDnP2DwCZOLWz9Sp6qQEUeQnCEBVgKDiaGsqwBLqCfQvGT5oH8giaFyLmnWkx6bbbiyE54livw/sd-installed.png?psid=1) This application is currently installed on SD card. **(Requires 2.2 or above)**

 * ![sdinstallable](http://public.bay.livefilestore.com/y1pPVqz-6Gq50Gta16BK44NH5GUk-Xd9iU3KNsVPfS6MsIVJfxEyHNxl7cIMcb6o3v187NVKAqkfgpTMYHmUhCECw/sd-installable.png?psid=1) This application supports being installed on SD card but not yet. **(Requires 2.2 or above)**

 * ![admob](http://public.bay.livefilestore.com/y1pPVqz-6Gq50H5eclhSftFcajoCGG-w2UnHYE0rmkYc6wyuJIl43vr7CWZ4w7xqKL5Jaf0-lvjkSul8S0SOBWHSg/admob.png?psid=1) This application contains the Admob module.

 * ![autostart](http://ywunqg.bay.livefilestore.com/y1pNiwu7Ojs7LB5Ll_8T12QGvJTnE_PY3XZUNP4onIaknC6VZ97-GycfrN0BeOXKfkB95J90ML7a0izLFWwmEH180DynYLUjX-9/autostart.png?psid=1) This application requests automatic start permission at boot.

## Application Tag View

The **Applications** and **Restore Applications** list support a new tag view mode, which allows user to easily switch between the predefined categories and provides count summary for each category.

You can also define custom tags and toggle the visibility for each tag.

The **Restore Applications** list further supports the grouped view. Applications with different versions are grouped together for better management.

## Process Supervision List

The **Supervision List** feature provides a white list for user to limit which processes can be ended in relevant actions.

The process in the supervision list will have its name suffixed with "@".

## Process Services View

In Processes Viewer, you can also view the running services associated with each process by enabling the "Show Running Services" option.

## View Process Specific Logs

You can view logs only for specific process. Just choose *View Logs* action from the process context menu, this will automatically use the PID of current process as the filter.

## Network Connection Source

In the **Net States** tab, you can show source applications for each connection.

You can also view the traffic stat for each process when primary sort by "Source".
