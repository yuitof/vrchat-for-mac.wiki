macOS asks before VRChat for Mac can use these. You can change each one later in **System Settings > Privacy & Security**.

| Permission | What it's for | If you don't allow it |
| --- | --- | --- |
| Accessibility | Releases the pointer and held keys when you open Mission Control, Notification Center, Control Center, Spotlight or the Command-Tab switcher | You can still play. Press Shift-Command-Escape to get the pointer back first. |
| Microphone | Voice chat | Other players can't hear you |
| Camera | Selfie Expression | VRChat can't use your camera |

## Accessibility

Version 0.1.3 and later ask for this access while VRChat starts.

1. When macOS asks, click **Open System Settings**. If you clicked Deny, open **System Settings > Privacy & Security > Accessibility** yourself.
2. Turn on **VRChat**.
3. Go back to VRChat. You don't need to restart it.

The app uses this access only to notice when those parts of macOS open and close.

### Why does it ask again after an update?

The app doesn't have an Apple Developer ID signature, so macOS links the permission to one exact version. After an update, the switch in System Settings can look on while macOS refuses the new version. The app asks once for each new version to fix this.

### The switch is on, but the pointer stays locked

The entry may belong to an older version. Select VRChat in the Accessibility list, click **−** to remove it, then click **+** and add VRChat from the Applications folder.
