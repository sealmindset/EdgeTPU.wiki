Welcome to the EdgeTPU wiki!

wget https://github.com/oberluz/pycoral/releases/download/2.13.0/pycoral-2.13.0-cp311-cp311-linux_aarch64.whl
pip install pycoral-2.13.0-cp311-cp311-linux_aarch64.whl --no-deps
pip install tflite-runtime==2.14.0


export PYTHONIOENCODING=UTF-8

## Test TPU

```
wget https://dl.google.com/coral/canned_models/mobilenet_v2_1.0_224_inat_bird_quant_edgetpu.tflite -O model.tflite
```
```
wget https://github.com/google-coral/test_data/raw/master/parrot.jpg -O parrot.jpg
```
```
pip install --upgrade Pillow
```


