Install the latest Raspberry Pi Kernel Headers.

Ref: https://pineboards.io/blogs/tutorials/how-to-update-your-raspberry-pi-kernel-and-install-kernel-headers

Step 1: Update Your System
```
sudo apt update && sudo apt full-upgrade
```

Step 2: Install rpi-update
```
sudo apt install rpi-update
```

Step 3: Update the Kernel
```
sudo rpi-update
```
```
sudo reboot
```

Step 4: Install rpi-source to Fetch Kernel Headers
```
sudo apt install git bc bison flex libssl-dev make libncurses5-dev
```
```
sudo wget https://raw.githubusercontent.com/jgartrel/rpi-source/master/rpi-source -O /usr/bin/rpi-source
```
```
sudo chmod +x /usr/bin/rpi-source
```
```
rpi-source --tag-update
```

Step 5: fetch the Kernel Headers
```
rpi-source --default-config
```