GSM Backup Tracker

Flash Raspbian Lite to an SD card (we’re using 32GB so we have space for photos)
Create a file called “ssh” on the sd card
Power up with a LAN connection
Ssh into pi
Change hostname to “pi-gsm”
Follow Dave’s tutorial: [https://www.daveakerman.com/?p=2340](https://www.daveakerman.com/?p=2340)

`sudo python gsmtrack.py GSM phonenumber`


