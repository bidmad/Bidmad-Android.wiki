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

## Viewing the result

&nbsp;You can view a sent report right away on the Bidmad Inspector report page below.

**https://bidmad.github.io/bidmad-inspector-reports-viewer/**

1. Enter the app domain you use to initialize the SDK (for example, `12345-serving-bidmad.adop.co.kr`).
2. The app's inspection runs are listed, newest first. Select the run you want to check.
3. Review the result on the detail screen.
    - **검토할 항목 (Items to review)**: only the items marked Not found, Error, Not included, Warning or Skipped. If the section is empty, every item was found under its original name.
    - **점검 목록 (Inspection lists)**: every inspected item, grouped by SDK module and library. You can filter by status or search by class or module name.

> [!NOTE]
> The report page is in Korean. The table below lists each status label as it appears on the page.

| Status | Meaning |
|---|---|
| 확인됨 (Found) | Found under its original name after obfuscation |
| 찾을 수 없음 (Not found) | The class, member, service file or native library could not be found under its original name (missing or renamed) |
| 오류 (Error) | The name was found, but an exception occurred while initializing the class |
| 미포함 (Not included) | None of the items in that list were found under their original names (not integrated, or integrated but renamed) |
| 경고 (Warning) | Loaded by a class loader other than the app's default class loader |
| 건너뜀 (Skipped) | Not supported, or the 10-second inspection time limit was exceeded |
