# Limelight
About: A library for controlling and interacting with a computer vision camera (called limelight, duh) built specifically for FRC teams.

## Installing
As of 3/22/2024, there is no way to install limelight through pip.

To install limelight, do these steps:
* `git clone https://github.com/LimelightVision/limelightlib-python.git`
* `cd limelightlib-python; pip install .`

PLEASE FOR THE LOVE OF GOD DO NOT CLONE INTO THE Python-Robot REPOSITORY

This will build a wheel for limelight, since as of making this entry into the wiki, the python limelight library does not have wheel support for PyPi :(

## Updating
To update limelight libraries:
* Run `git pull` inside the 'limelightlib-python' folder (since this contains the correct '.git' file)
* Run `pip uninstall; limelightlib-python; pip install .` again to update the wheels