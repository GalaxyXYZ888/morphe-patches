# Disable video frame rate matching

On some phones the screen drops to 60 Hz or lower while a YouTube video plays, and touching it doesn't bring back 120 Hz. Scrolling the comments feels slow until you pause or close the video.

I ran into this on a vivo X300 Ultra with Android 16. My Galaxy S21 Ultra never did it.

## Cause

When a video starts, the YouTube player asks Android for a refresh rate that matches the video, such as 30 Hz for a 30 fps video. Most phones still speed the screen up when you touch it. On the vivo, the player's request won over the touch, so the screen stayed at 60 Hz for as long as the video was playing.

The official `App refresh rate` patch didn't help there, because the phone ignores the refresh rate that apps ask for in that way.

## What the patch does

It makes the player send 0, which tells Android that the video has no preferred frame rate. The phone then picks the refresh rate as it does in any other app.

There is no switch in the settings. The patch is on if you include it, and to turn it off you patch again without it.

## When to use it

Try it if your screen gets stuck at a low refresh rate only while a video is playing. If your phone already goes back to 120 Hz when you touch it, you don't need this patch.

The screen may run faster during videos than it did before, which can use more battery.
