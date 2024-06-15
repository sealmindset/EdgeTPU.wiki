## Load Test the Pi
First, perform a load test of the Raspberry Pi.
```
sudo apt-get install stress-ng
```
```
stress-ng --cpu $(nproc) --timeout 60s
```

Expected results:
> ```
> stress-ng: info:  [2431] setting to a 60 second run per stressor
> stress-ng: info:  [2431] dispatching hogs: 4 cpu
> stress-ng: info:  [2431] successful run completed in 60.12s (1 min, 0.12 secs)
> ```

## Load Test the TPUs
Verify the TPU's performance and stability underload when performing AI/ML tasks.

**PREQ:** [Python 3.9](https://github.com/sealmindset/EdgeTPU/wiki/Python-3.11-to-Python-3.9.19)
