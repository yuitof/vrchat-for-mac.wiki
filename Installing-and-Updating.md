## What you need

- A Mac with Apple silicon and macOS 15 or later
- At least 20 GB of free space, and more for VRChat itself
- A Steam account and an internet connection

You don't need Xcode or any other developer tools.

## Install

Use **one** of these commands in Terminal.

With [Homebrew](https://brew.sh):

```sh
brew install --cask yuitof/tap/vrchat-for-mac
```

Without Homebrew:

```sh
curl -fsSL https://raw.githubusercontent.com/yuitof/vrchat-for-mac/main/install.sh | sh
```

Then open **VRChat** from the Applications folder. The first launch installs Steam in the virtual machine and downloads VRChat, so it takes longer than later launches. The [install guide](https://yuitof.github.io/vrchat-for-mac/guide.html) shows each step.

## Update

From version 0.1.2 on, the app checks for a new version each time it opens and installs it before VRChat starts. Your Steam sign-in and VRChat stay on the virtual disk.

- To update by hand, quit VRChat, then run the `curl` command again. With Homebrew, use `brew upgrade --greedy`.
- To turn off automatic updates:

  ```sh
  defaults write org.vfm.launcher checkForUpdatesAtLaunch -bool false
  ```

- After an update, macOS asks for Accessibility access again. See [[Permissions]].

Apps built from source never update themselves.

## Remove

**Installed with Homebrew:**

```sh
brew uninstall --cask vrchat-for-mac
```

This keeps the virtual disk with your Steam sign-in and VRChat. Add `--zap` to move the disk, logs and settings to the Trash too.

**Installed with the `curl` command:**

```sh
curl -fsSL https://raw.githubusercontent.com/yuitof/vrchat-for-mac/main/uninstall.sh | sh
```

It asks before it deletes the virtual disk. Your screenshots stay.
