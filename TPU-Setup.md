**Ref:** https://pineboards.io/blogs/tutorials/how-to-configure-the-google-coral-edge-tpu-on-the-raspberry-pi-5

## Step 1: Configure Hardware Settings

First, you need to edit the Raspberry Pi configuration file to enable the necessary hardware settings for the Coral Edge TPU. Open the config file:

```
sudo vi /boot/firmware/config.txt
```

Add the following lines after [all] the file:

```
[all]
# Enable the PCIe External connector.
dtparam=pciex1
kernel=kernel8.img
# Enable Pineboards Hat Ai
dtoverlay=pineboards-hat-ai
```

Save the file then reboot.
```
sudo reboot
```

## Step 2: Install the PCIe Driver and Edge TPU Runtime
1. Update
```
sudo apt update
```

2. Add the Google Coral Edge TPU package repository:

```
echo "deb https://packages.cloud.google.com/apt coral-edgetpu-stable main" | sudo tee /etc/apt/sources.list.d/coral-edgetpu.list
```

3. Import the repository GPG key:
```
curl https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo apt-key add -
```

4. Update your package list again:
```
sudo apt-get update
```

5. Install necessary packages:
```
sudo apt-get install cmake libedgetpu1-std devscripts debhelper dkms dh-dkms
```

## Step 3: Install the Gasket Driver

1. Clone the Gasket driver repository:
```
git clone https://github.com/google/gasket-driver.git
```

2. Change into the directory and build the driver:
```
cd gasket-driver
```
```
sudo debuild -us -uc -tc -b
```

3. Go back to the parent directory and install the built package:
```
cd ..
```
```
sudo dpkg -i gasket-dkms_1.0-18_all.deb
```

## Step 4: Set Up the udev Rule Add a udev rule to manage device permissions:
1. Setup udev Rule
```
sudo sh -c "echo 'SUBSYSTEM==\"apex\", MODE=\"0777\", GROUP=\"apex\"' >> /etc/udev/rules.d/65-apex.rules"
```

2. Create a new group and add your user to it:

```
sudo groupadd apex && sudo adduser $USER apex
```

3. Reboot your Raspberry Pi to apply all changes:
```
sudo reboot
```

4. Verify if the driver is loaded using the following command:
```
sudo lspci -nnn
```

Expected output:

```
0000:00:00.0 PCI bridge [0604]: Broadcom Inc. and subsidiaries Device [14e4:2712] (rev 21)
0000:01:00.0 PCI bridge [0604]: ASMedia Technology Inc. ASM1182e 2-Port PCIe x1 Gen2 Packet Switch [1b21:1182]
0000:02:03.0 PCI bridge [0604]: ASMedia Technology Inc. ASM1182e 2-Port PCIe x1 Gen2 Packet Switch [1b21:1182]
0000:02:07.0 PCI bridge [0604]: ASMedia Technology Inc. ASM1182e 2-Port PCIe x1 Gen2 Packet Switch [1b21:1182]
0000:03:00.0 System peripheral [0880]: Global Unichip Corp. **Coral Edge TPU** [1ac1:089a]
0000:04:00.0 System peripheral [0880]: Global Unichip Corp. **Coral Edge TPU** [1ac1:089a]
0001:00:00.0 PCI bridge [0604]: Broadcom Inc. and subsidiaries Device [14e4:2712] (rev 21)
0001:01:00.0 Ethernet controller [0200]: Device [1de4:0001]
```