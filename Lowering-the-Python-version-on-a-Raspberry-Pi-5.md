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
   Visit the Python release page at [https://www.python.org/ftp/python/](https://www.youtube.com/redirect?event=video_description&redir_token=QUFFLUhqbHl0S05OTmpySF96Skh4UDRDakJwVEtqTS1hd3xBQ3Jtc0tuUDg4d0I1VS0wWGtESWM3c2duLTBiRGN1Q3B5MFlMSDFhaERrbU9hS0hIVERfcTlDMmZPOWNNdzJpeTZhMnZmUEZVcFNZQlJ2UTE0TVVKYmMtbV8wUXg1SFR4U0ZpWHF4NTRnU3Q5ZUZrLVlsWGNSVQ&q=https%3A%2F%2Fwww.python.org%2Fftp%2Fpython%2F&v=JF_P130v3AM) and find the version you want. For this example, let’s say you want to install Python 3.9.19:

4. Extract the downloaded archive:
```
   tar -xf Python-3.9.19.tgz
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



3. Verify pip installation:
```
   /usr/local/bin/python3.9 -m pip --version
```
Step 4: Continue with the installation as recommended by Google from 

```
   sudo apt-get update

   sudo apt-get install libedgetpu1-std

   mkdir coral && cd coral

   cd pycoral

   bash examples/install_requirements.sh classify_image.py

   python3 examples/classify_image.py \
--model test_data/mobilenet_v2_1.0_224_inat_bird_quant_edgetpu.tflite \
--labels test_data/inat_bird_labels.txt \
--input test_data/parrot.jpg
```