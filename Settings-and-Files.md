Open Settings with **VRChat > Settings** in the menu bar, or press Command-Comma.

## Settings

| Setting | What it does |
| --- | --- |
| Guest disk | Which virtual disk to use, if you have more than one |
| CPU cores, Guest memory | How much of your Mac the virtual machine can use |
| Maximum data capacity | How large the virtual disk can grow. It takes up space on your Mac only as it fills. You can increase it later. |
| Screenshots | The folder on your Mac for photos taken in VRChat |
| Webcam | Camera quality |

Click **Apply**, then **Permit** to save. Virtual machine and screenshot changes take effect at the next launch. Camera quality changes right away.

## In the VRChat menu

- **Clear Cache** deletes downloaded worlds, avatars and images, then restarts VRChat.
- **Sign Out of Steam** signs you out of Steam in the virtual machine (version 0.1.3 and later).

## Where files are stored

| What | Where |
| --- | --- |
| Screenshots | `~/Pictures/VRChat/`, unless you changed it |
| Virtual disk, with Steam and VRChat | `~/Library/Application Support/VRChat for Mac/Instances/default/` |
| Logs | `~/Library/Logs/VRChat for Mac/` |

Don't move or edit the virtual disk while VRChat is open.

## Reset the settings

This resets the app's settings and shows the first-launch settings again. It doesn't delete the virtual disk.

```sh
defaults delete org.vfm.launcher
```
