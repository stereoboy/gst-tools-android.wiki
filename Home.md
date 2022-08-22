# Descriptions

## Base Code
### Android
* Tutorial 2 in https://github.com/stereoboy/gst-docs/tree/master/examples/tutorials/android

### GStreamer Code
* gst-inspect
  * https://github.com/GStreamer/gstreamer/blob/1.20.2/subprojects/gstreamer/tools/gst-inspect.c
* gst-device-monitor
  * https://github.com/GStreamer/gstreamer/blob/1.20.2/subprojects/gst-plugins-base/tools/gst-device-monitor.c

# Setup
## Gstreamer 1.20.3
| Name    |  Version |
| --- | --- |
|gstreamer-binary | 1.20.3 |
### Settings
* new file `gradle.properties`
```
# references
# - https://tomgregory.com/gradle-project-properties-best-practices/
#
gstAndroidRoot=C:/Users/jylee/Documents/OculusVR/gstreamer_1_19_2
```
* `local.properties`
```
## This file must *NOT* be checked into Version Control Systems,
# as it contains information specific to your local configuration.
#
# Location of the SDK. This is only used by Gradle.
# For customization when using a Version Control System, please read the
# header note.
#Tue Jun 14 22:45:14 KST 2022
ndk.dir=C\:\\Users\\jylee\\AppData\\Local\\Android\\Sdk\\ndk\\19.2.5345600
sdk.dir=C\:\\Users\\jylee\\AppData\\Local\\Android\\Sdk