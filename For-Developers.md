The technical documentation lives in the repository, next to the code. This page only points to it.

## How it works

```
VRChat (x86-64 Windows, unmodified)
  -> Proton (Wine) under FEX, which translates x86-64 to ARM64
  -> ARM64 Linux virtual machine (libkrun + Hypervisor.framework)
  -> Direct3D 11 -> DXMT -> GPU remoting over virtio-gpu
  -> Metal on the Mac, shown in a native window
```

## Start here

- [Documentation index](https://github.com/yuitof/vrchat-for-mac/blob/main/docs/README.md)
- [Architecture](https://github.com/yuitof/vrchat-for-mac/blob/main/docs/architecture.md)
- [Design decisions](https://github.com/yuitof/vrchat-for-mac/blob/main/docs/decisions.md)
- [Roadmap](https://github.com/yuitof/vrchat-for-mac/blob/main/docs/roadmap.md)
- [Building from source](https://github.com/yuitof/vrchat-for-mac#trying-it-development)
- [Licensing](https://github.com/yuitof/vrchat-for-mac/blob/main/docs/licensing.md)

## Ground rules

- Easy Anti-Cheat and VRChat are never modified, disabled or bypassed.
- The project never fakes hardware identity.
- Proprietary Steam, VRChat and EAC files stay out of the repository.
