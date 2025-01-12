# Accessing Raspberry Pi 5 (given by Vince) 

Username: pig

Hostname: pig

Password: pig

## SSH
`ssh pig@pig`

If not working: 
-> Make sure your computer and the pi are on the same Wi-Fi network

## Desktop Version
Cables needed: micro USB to HDMI cable from pi to monitor, keyboard & mouse (USB A in pi), power cable (USB C in pi).

1. Click terminal button to open terminal window (pig@pig for Vince's pi, pig@raspberrypi for Teles' pi)
2. `ls` to see available directories/files available in the rot directory
3. Navigate to strawberry-plant-lysimeter-capstone using command `cd strawberry-plant-lysimeter-capstone`
4. Click _raspberry icon -> Programming -> Geany_ to write/edit code
5. Inside Geany, File -> Save As, navigate to directory and name/save as desired. This creates a LOCAL version of the code you've just written but hasn't been pushed to GitHub yet
6. `python filename.py` to run in terminal

# GitHub Basics
## Pushing


## Cloning Repository
`git clone git@github.com:jillianmalherbe/strawberry-plant-lysimeter-capstone.git`
Find above address by clicking Code -> SSH -> copy address
