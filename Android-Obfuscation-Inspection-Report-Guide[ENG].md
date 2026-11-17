# Sending an Obfuscation Inspection Report

&nbsp;If your app applies obfuscation (for example, an app protection solution), you can send an obfuscation inspection report at the request of the Techlabs Platform Business operations team. The report is used to check that BidmadSDK and the ad network SDKs stay correctly connected after obfuscation.

## How to send the report

1. Connect the device to your PC and turn the inspection on with the command below. Replace `<package name>` with the package name of the app to inspect.
```
adb shell setprop debug.bidmad.inspect <package name>
```
2. Fully close the app and launch it again. The inspection runs once during SDK initialization and the report is sent. A summary of the result is available in logcat under the tag `BidmadInspector`.
3. When the inspection is finished, turn it off with the command below.
```
adb shell "setprop debug.bidmad.inspect ''"
```

> [!CAUTION]
> When you have finished, **be sure to clear the adb property (`debug.bidmad.inspect`)**. While it is set, the inspection runs and a report is sent every time the app is launched on that device. Restarting the device also clears the property.
