# Accessing Raspberry Pi 5 

Username: pig

Hostname: pig

Password: pig

## SSH
`ssh pig@pig`

If not working: 
-> Make sure your computer and the pi are on the same Wi-Fi network

## Desktop Version
Cables needed: micro USB to HDMI cable from pi to monitor, keyboard & mouse (USB A in pi), power cable (USB C in pi).

1. Click terminal button to open terminal window (pig@pig for Vince's pi, pig@raspberrypi for Teles' pi).
2. `ls` to see available directories/files available in the rot directory.
3. Navigate to strawberry-plant-lysimeter-capstone using command `cd strawberry-plant-lysimeter-capstone`.
4. Click _raspberry icon -> Programming -> Geany_ to write/edit code.
5. Inside Geany, File -> Save As, navigate to directory and name/save as desired. This creates a LOCAL version of the code you've just written but hasn't been pushed to GitHub yet.
6. Paper plane button to run in Geany, `python filename.py` to run in terminal.

# GitHub Basics
## Pushing
1. Show local/untracked files using `git status` (everything in red is local).
2. Add file to staging area using `git add filename.py`. Check by using `git status` again - files in staging area will be green. Reminder: file is not committed yet!!
3. Can add more file to staging area by repeating step 2. Files will all be committed at the same time. 
4. Commit file using `git commit -sv`. This will open a new window. First line is used to write your commit message (what has been changed in the code). Plus indicated new code, minus indicates removed code. Instructions on the bottom of the window! 
5. Press CRTL+X and select Yes to save changes. Hit Enter.
6. `git status` should display message "your branch is ahead of 'origin/main' by 1 commit. (use "git push" to publish your local commits)." 
7. `git push` to push. `git status` will display message "Your branch is up to date with origin/main.". All done! 

## Pulling 
1. `git pull` will pull all changes others have made. 

## Cloning Repository
`git clone git@github.com:jillianmalherbe/strawberry-plant-lysimeter-capstone.git`

Find above address by clicking Code -> SSH -> copy address

# Create New Virtual Environment
```
python3 -m venv <virtual-environment-name>
#example: python3 -m venv venv
```

### Activate Virtual environment
`. venv/bin/activate`

### Deactivate Virtual environment
`deactivate`

# Install Adafruit Libraries (used for SCD30)

https://learn.adafruit.com/circuitpython-on-raspberrypi-linux/installing-circuitpython-on-raspberry-pi
https://github.com/adafruit/Adafruit_CircuitPython_SCD30
https://learn.adafruit.com/adafruit-scd30/python-circuitpython

## Update Pi and Python
`sudo apt-get update`

`sudo apt-get -y upgrade`

`sudo apt-get install python3-pip`

`sudo apt install --upgrade python3-setuptools`

## Install Blinka and SCD30 Libraries

`source venv/bin/activate`

`pip3 install git+https://github.com/adafruit/Adafruit_Blinka.git`

`pip3 install adafruit-circuitpython-scd30`

Edit the config.txt library since Ri GPIO is not accepted with Raspberry Pi 5:

If GPIO pin 23 an 24 is not working as an output, /boot/firmare/config.txt must be edited and the following line must be commented
`dtoverlay_something'

`cd /boot/firmware`

`sudo nano config.txt` 

Comment out the dtparam=spi=on line and add dtoverlay=spi0-0cs:

`#dtparam=spi=on`

`dtoverlay=spi0-0cs` 

Then run the program.

`python3 /home/pig/strawberry-plant-lysimeter-capstone/CO2etal.py`

# Install Adafruit Libraries (used for Substrate Sensor)

## Install Seesaw Library

`source env/bin/activate`

`pip3 install adafruit-circuitpython-seesaw`

# Getting Access to the Amazon Web Services (AWS) Server from the Raspberry Pi

### Install Required Packages
```
# activate vitural environment
. venv/bin/activate

# install required packages
sudo apt update
sudo apt install awscli -y
pip install boto3
```
### Configure Credentials for AWS Server Access
An access key for the AWS S3 "bucket" has already been created
```
aws configure
# AWS Access Key ID (from your AWS IAM account): AKIAUBKFCQ3BFLTTH3EH
# AWS Secret Access Key: lKe6ksh3qNrVVyhCgoMOMVdBwxSNBjzq/2DJuQF+
# Default region name: us-east-1
# Default output format: (leave blank)

# Check if credentials are working
aws s3 ls
# Output should show bucket name "strawberry-lysimeter-data"
```
### Using Crontab
Crontab is something that allows you to run scripts at specific times/intervals.

File "upload.py" in the repository uploads a specific csv file to the AWS bucket "database".

We want to use a crontab that runs this script every minute.

```
# Open Crontab (If it asks, in vim
crontab -e

# Add this line below the comments
* * * * * cd /home/pig && /home/pig/venv/bin/python /home/pig/strawberry-plant-lysimeter-capstone/upload.py command arg

```

Check server to see if csv file is updated every minute.

# Wire Convention
BLACK = GND 

RED = VCC 

WHITE = SDA 

GREEN = SCL

# I2C Sensor Addresses

Soil moisture: 0x36

Pressure: 0x76

Lead IR: 0x44

CO2: 0x61 


Load: (Not I2C)

SCK (GPIO 10)

SDA (GPIO 9)

# Troubleshooting Steps

### 12V Power Supply
If the valve isn't working, the first thing to check is if the blue LED on the power supply block is ON. If not, the cable might not be pushed in enough.

# PCB Notes

* PCB can successfully convert 12V to 5V. (TP1 = 12V, TP2 = GND, TP3 = 5V)

# # Warnings
Successfully Powers on the raspberry pi with some warnings.

# # Low voltage warning: This is because raspberry pi likes 5.1/5.2 V but we have about 4.99 V

Change the buck converter to output this voltage for the next iteration.

# # The power supply is not capable of supplying 5A warning

To fix this change edit the config.txt file by doing the following:
Edit the config.txt library since Ri GPIO is not accepted with Raspberry Pi 5

`cd /boot/firmware`

`sudo nano config.txt`

Add this line into the file:

`usb_max_current_enable=1`

