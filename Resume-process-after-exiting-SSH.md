```
sudo apt install screen
```

1. Start a new screen session:
```
screen -S <name of session>
```

2. Run your script inside the screen session:
```
sudo python install_deps.py
```

3. Detach from the screen session by pressing `Ctrl+a` followed by `d`.

4. Log out of SSH session

5. To reattach to the screen session later, use:
```
screen -r <name of session>
```
