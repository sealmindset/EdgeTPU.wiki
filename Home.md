Welcome to the EdgeTPU wiki!

wget https://github.com/oberluz/pycoral/releases/download/2.13.0/pycoral-2.13.0-cp311-cp311-linux_aarch64.whl
pip install pycoral-2.13.0-cp311-cp311-linux_aarch64.whl --no-deps
pip install tflite-runtime==2.14.0


export PYTHONIOENCODING=UTF-8

## Test TPU
```
echo "deb https://packages.cloud.google.com/apt coral-edgetpu-stable main" | sudo tee /etc/apt/sources.list.d/coral-edgetpu.list

curl https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo apt-key add -

sudo apt-get update

sudo apt-get install libedgetpu1-std
```

Verify where the lib is located
```
ls /usr/lib/libedgetpu.so.1
```

If not found
```
ls /usr/lib/aarch64-linux-gnu/libedgetpu.so.1

sudo ln -sf /usr/lib/aarch64-linux-gnu/libedgetpu.so.1.0 /usr/lib/aarch64-linux-gnu/libedgetpu.so.1
sudo ln -sf /usr/lib/libedgetpu.so.1.0 /usr/lib/libedgetpu.so.1

```

```
export LD_LIBRARY_PATH=/usr/lib:$LD_LIBRARY_PATH
```

### Model
```
wget https://dl.google.com/coral/canned_models/mobilenet_v2_1.0_224_inat_bird_quant_edgetpu.tflite -O model.tflite
```
```
wget https://github.com/google-coral/test_data/raw/master/parrot.jpg -O parrot.jpg
```
```
pip install --upgrade Pillow
```
```
ls /dev/apex_*

sudo chmod a+rw /dev/apex_0 /dev/apex_1
```


