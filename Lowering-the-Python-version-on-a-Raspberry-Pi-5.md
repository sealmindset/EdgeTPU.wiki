Lowering the Python version on a Raspberry Pi 5:

python3 -V

Step 1: Install the desired Python version

1. Update your system:
   Open a terminal and update your package list:
```
sudo apt update && sudo apt upgrade
```
2. Install prerequisites:
   Install the required packages for building Python from source:
```
sudo apt install -y build-essential zlib1g-dev libncurses5-dev libgdbm-dev libnss3-dev libssl-dev libreadline-dev libffi-dev curl
```
3. Download the desired Python version source code:
```
wget x3.9.19/Python-3.9.19.tar.xz
```

4. Extract the downloaded archive:
```
tar -xvf Python-3.9.19.tar.xz
```
5. Compile and install Python (this takes a long time!)
   Navigate to the extracted directory and compile the source code:
```
cd Python-3.9.19
./configure --enable-optimizations
make -j $(nproc)
sudo make altinstall
```
   Note: `make altinstall` is used to prevent overwriting the default `python3` binary.

Step 2: Configure the system to use the new Python version

1. Check the installed Python versions:
```
ls /usr/local/bin/python*
```
   You should see entries like `python3.9`.

2. Update the python3 symlink:
   If you want the system to use Python 3.9 by default when you type `python3`, update the symlink:
```
sudo update-alternatives --install /usr/bin/python3 python3 /usr/local/bin/python3.9 1
```
3. Select the default Python version:
   Configure the update-alternatives system to use the new Python version:
```
sudo update-alternatives --config python3
```
   You will see a list of installed Python versions. Enter the selection number corresponding to the Python 3.9 entry.

Step 3: Verify the installation

1. Check the Python version:
   Verify that the correct Python version is being used:
```
python3 -V
```
2. Install pip for the new Python version:
   If pip is not already installed for the new Python version, you can install it:
```
pip3 install --upgrade pip
```

3. Verify pip installation:
```
   /usr/local/bin/python3.9 -m pip --version
```

Step 4: Continue with the installation as recommended by Google from 

```
sudo apt-get update

sudo apt-get install libedgetpu1-std

echo "deb https://packages.cloud.google.com/apt coral-edgetpu-stable main" | sudo tee /etc/apt/sources.list.d/coral-edgetpu.list

sudo apt-get update

sudo apt-get install libedgetpu1-max
```
Verify
```
ls /usr/lib/aarch64-linux-gnu/libedgetpu.so.1

export LD_LIBRARY_PATH=/usr/lib/aarch64-linux-gnu:$LD_LIBRARY_PATH

source ~/.bashrc

python3 -m pip install --upgrade --extra-index-url https://google-coral.github.io/py-repo/ pycoral

git clone https://github.com/sealmindset/EdgeTPU.git

cd EdgeTPU

git clone https://github.com/google-coral/test_data.git

git clone https://github.com/google-coral/pycoral.git

python3 test_tpu.py
```

#### Manual
```
bash examples/install_requirements.sh classify_image.py

python3 examples/classify_image.py \
--model test_data/mobilenet_v2_1.0_224_inat_bird_quant_edgetpu.tflite \
--labels test_data/inat_bird_labels.txt \
--input test_data/parrot.jpg
```