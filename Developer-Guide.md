## Build OS, Kernel & Uboot instruction
## Get log file thru adb
### Android only

For Logcat:

`$ adb logcat > logcat.txt`

Logcat will save as logcat.txt

For Kernel:

`$ adb shell dmesg > kernel.txt`

Kernel log will save as kernel.txt

Reference:

https://developer.android.com/studio/command-line/adb

https://developer.android.com/studio/command-line/logcat

## Resize image/partitions for customers production
## How to run the application at startup