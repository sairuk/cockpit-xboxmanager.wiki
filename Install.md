## Requirements
- [extract-xiso](https://github.com/XboxDev/extract-xiso) installed in path
- mountpoint r/w by your runtime user
- local archive directory r/w by your runtime user

## Install
Run the installer as root, it will install the ui as a cockpit plugin and the scripts to `/opt/xboxmanager`
```
# ./xboxmanager-install.sh
```

## Configure
Edit `/opt/xboxmanager/xboxmanager.cfg` as required _or_ login to cockpit and configure through the gui