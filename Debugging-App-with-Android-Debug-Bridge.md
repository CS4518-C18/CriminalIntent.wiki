## Setup adb on macOS

To setup adb on macOS, follow the tutorial below:

[Set up adb on Mac OS X
](https://stackoverflow.com/questions/17901692/set-up-adb-on-mac-os-x)


## Access App data with shell

To access app data with shell, run the following command in the terminal:
```bash
adb shell run-as com.bignerdranch.android.criminalintent
```

## Check out all the files located on external storage
```
cd /storage/emulated/0/Android/data/com.bignerdranch.android.criminalintent/files/
```

## Check out all the images
```
cd /storage/emulated/0/Android/data/com.bignerdranch.android.criminalintent/files/Pictures
```