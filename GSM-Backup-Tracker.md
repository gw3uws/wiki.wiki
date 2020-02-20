To avoid having a headache:
Check that the SIM works and has credit! Do this before playing with Pi's!


GSM Backup Tracker

Flash Raspbian Lite to an SD card (we’re using 32GB so we have space for photos)
Create a file called “ssh” on the sd card
Power up with a LAN connection
Ssh into pi
Change hostname to “pi-gsm”
Follow Dave’s tutorial: [https://www.daveakerman.com/?p=2340](https://www.daveakerman.com/?p=2340)

UART configuration of Raspberry Pi

Because UART of Raspberry Pi is used for Linux console output by default, if we want to use the UART, we need to change the settings. Executing this command to enter the configuration page ：

sudo raspi-config
Choose Advanced Options -> Serial -> no, to disable Linux’s use of console UART Open /boot/config.txt file, find the below statement and uncomment it to enable the UART. You can directly append it at the end of file as well.

enable_uart=1


`sudo python gsmtrack.py GSM phonenumber`


Follow dave's tutorial for creating the start-up script; use bashrc to start the script on boot



# Stopping the running script
ps -A
sudo kill -KILL [PID of bash task]
sudo kill -KILL [PID of python task]