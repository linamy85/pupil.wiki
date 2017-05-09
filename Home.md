# Welcome to the MHCI Pupil wiki!

## Install dependencies

Before ready to use it gracefully, please follow this [developer page](https://docs.pupil-labs.com/#macos-dependencies).

If you are using Mac, and some errors occur when installing `opencv`, please use the following command instead.
```
brew install opencv3 --with-contrib --with-python3 --without-python
```

## Player

```
cd pupil_src/player
python3 main.py [recording dir]
```

## Sort the recording file

```
cd [Pupil root directory]
python3 sort_recording.py -i [recording dir]/overlay.log [-o sorted output file]
```

For further usage, please see: `python3 sort_recording.py -h`
