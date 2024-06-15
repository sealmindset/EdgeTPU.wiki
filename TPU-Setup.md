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