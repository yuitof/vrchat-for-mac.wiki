## VRChat doesn't start

If something goes wrong during startup, the app shows an alert. Click **Try Again** first.

| Message or problem | What to try |
| --- | --- |
| The previous VRChat session may still be running | Wait a moment for it to shut down, then try again |
| VRChat couldn't connect to, or couldn't find, Steam's update server | Check your Mac's internet connection and DNS settings. A VPN or firewall can also be the cause. |
| Could not find the VRChat for Mac disk | Run the installer again. See [Installing and updating](Installing-and-Updating). |
| The installer says "Fix these, then run the installer again" | Fix what it lists, such as free space or an open copy of VRChat |

## While playing

| Problem | What to try |
| --- | --- |
| The pointer is stuck in the game | Press Shift-Command-Escape. To have it released automatically, see [Permissions](Permissions). |
| The mouse doesn't turn the view | Click the game window |
| Nobody can hear you | Allow the microphone in System Settings > Privacy & Security > Microphone, and check that you aren't muted in VRChat |
| VRChat doesn't list your camera, or shows no picture | Install FFmpeg. See [Camera, voice and Discord](Camera-Voice-and-Discord). |
| Worlds or avatars don't load correctly | Choose **VRChat > Clear Cache** in the menu bar |
| VRChat closes by itself after a long session | The virtual machine may have run out of memory. Increase **Guest memory** in Settings. |

## Logs

In the menu bar, choose **Help > VM Log** or **Help > Launch Log**. The files are in `~/Library/Logs/VRChat for Mac/`.

## Report a problem

[Open an issue](https://github.com/yuitof/vrchat-for-mac/issues) and include:

- your Mac model and macOS version
- the VRChat for Mac version
- what you did, what you expected and what happened
- the part of the log from around that time

Read the log before you post it, and remove anything personal, such as your user name. Never post passwords, Steam Guard codes or sign-in QR codes.
