**Ref: ** https://pineboards.io/blogs/tutorials/how-to-update-your-raspberry-pi-kernel-and-install-kernel-headers

## Step 1: Install RPI-Update
1. Update
```
sudo apt update && sudo apt full-upgrade
```

2. Install rpi-update
```
sudo apt install rpi-update
```

3: Update the Kernel
```
sudo rpi-update
```

4: Reboot
```
sudo reboot
```

## Step 2: Install rpi-source to Fetch Kernel Headers
1. Install dependencies
```
sudo apt install git bc bison flex libssl-dev make libncurses5-dev
```

2. Get the rip-source
```
sudo wget https://raw.githubusercontent.com/jgartrel/rpi-source/master/rpi-source -O /usr/bin/rpi-source
```

3. Grant execute permission
```
sudo chmod +x /usr/bin/rpi-source
```

4. Update Tags
```
rpi-source --tag-update
```

5: fetch the Kernel Headers
```
rpi-source --default-config
```

***
_Continue to Downgrading [Python 3.11](https://github.com/sealmindset/EdgeTPU/wiki/Python-3.11-to-Python-3.9.19) to 3.9_