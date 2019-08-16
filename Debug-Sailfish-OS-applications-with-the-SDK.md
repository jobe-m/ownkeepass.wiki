## Debug Sailfish OS applications with the SDK

**Tested on Ubuntu 19.04**

The SDK debugger (GDB) with the default configuration can not load debugging symbols and produces messages in assembler. To get the messages in a readable form one has to set the sysroot to the file system of the device on which an app is debugged (for example the file system of the Sailfish OS Emulator).

Here's how to do it.

### Install SSHFS

```bash
sudo apt install sshfs
```

### Start the Sailfish OS Emulator

```bash
VBoxManage startvm "Sailfish OS Emulator"
```

### Create a mount point

```bash
sudo mkdir -p /mnt/sfos_emulator/
```

### Mount the Sailfish OS Emulator file system to the mount point

```bash
sudo sshfs -o allow_other,port=2223,IdentityFile="$HOME/SailfishOS/vmshare/ssh/private_keys/SailfishOS_Emulator/root" root@localhost:/ /mnt/sfos_emulator/
```

### Set the mount point as the sysroot for the SailfishOS i486 target

- Launch the SDK
- Go to the *Tools → Options... → Build & Run → Kits → SailfishOS i486*
- Set the Sysroot value to */mnt/sfos_emulator/*
