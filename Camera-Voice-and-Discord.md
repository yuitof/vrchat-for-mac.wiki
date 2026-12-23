## Voice chat

Click **Allow** when macOS asks whether VRChat can use the microphone.

From version 0.1.3, the app removes the game's own sound from your microphone, so other players don't hear it back when you use speakers. It doesn't remove other background noise, such as fans or typing, and it doesn't change the sound of other apps.

## Camera (Selfie Expression)

1. Install FFmpeg, which the app uses to read the camera: `brew install ffmpeg`
2. Restart VRChat.
3. In VRChat, open **Settings > Tracking & IK > Change Webcam Device** and choose a camera whose name starts with **Mac:**.
4. Turn on **Selfie Expression**, then allow camera access when macOS asks.

You can change the quality in the app's Settings, under **Webcam**. The camera is on only while VRChat uses it. More details: [camera documentation](https://github.com/yuitof/vrchat-for-mac/blob/main/docs/camera.md).

## Discord status

When the Discord app is open on your Mac, your status shows that you're playing VRChat.

To show VRChat's own details, link your VRChat account to Discord. In Discord, activity sharing must be on under **Settings > Activity Privacy**. More details: [Discord documentation](https://github.com/yuitof/vrchat-for-mac/blob/main/docs/discord.md).
