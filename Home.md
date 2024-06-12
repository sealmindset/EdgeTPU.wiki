# Welcome to the EdgeTPU wiki!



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

wget https://github.com/google-coral/test_data/raw/master/parrot.jpg -O parrot.jpg

pip install --upgrade Pillow

ls -l /dev/apex_*

sudo chmod 777 /dev/apex_*
```


