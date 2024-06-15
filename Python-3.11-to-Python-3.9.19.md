## Step 1: Install the desired Python version

1. Update your system:
```
sudo apt update && sudo apt upgrade
```

2. Install prerequisites:
```
sudo apt install -y build-essential zlib1g-dev libncurses5-dev libgdbm-dev libnss3-dev libssl-dev libreadline-dev libffi-dev curl
```

3. Download the desired Python version source code (i.e., between 3.7 to 3.9):

```
wget https://www.python.org/ftp/python/3.9.19/Python-3.9.19.tar.xz
```

4. Extract the downloaded archive:
```
tar -xvf Python-3.9.19.tar.xz
```

5. Compile and install Python (this takes a long time!)
```
cd Python-3.9.19
```
```
./configure --enable-optimizations
```
```
make -j $(nproc)
```
```
sudo make altinstall
```

**Note:** `make altinstall` is used to prevent overwriting the default `python3` binary.

## Step 2: Configure the system to use the new Python version

1. Check the installed Python versions:
```
ls -l /usr/local/bin/python*
```

Expected results:
> ```
> -rwxr-xr-x 1 root root 14374504 Jun 14 20:11 /usr/local/bin/python3.9
> -rwxr-xr-x 1 root root     3055 Jun 14 20:12 /usr/local/bin/python3.9-config
> ```

2. Update the python3 symlink:
To use Python 3.9 by default when you type `python3`, update the symlink:
```
sudo update-alternatives --install /usr/bin/python3 python3 /usr/local/bin/python3.9 1
```

3. Select the default Python version:
Configure the update-alternatives system to use the new Python version:
```
sudo update-alternatives --config python3
```

## Step 3: Verify the installation

1. Check the Python version:
Verify that the correct Python version is being used:
```
python3 -V
```

2. Upgrade to the latest pip version:
```
pip3 install --upgrade pip
```

3. Verify pip installation:
```
/usr/local/bin/python3.9 -m pip --version
```

***

_Continue to [TPU setup](https://github.com/sealmindset/EdgeTPU/wiki/TPU-Setup)_