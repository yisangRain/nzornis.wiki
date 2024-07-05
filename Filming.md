# How to film - research

## Method 1: Use built-in camera app
- Access and rely on the device's default camera application to record a video.

Results in the best video quality. Yet it is difficult to extract device movement data during the filming.

## Method 2: Use OpenCV to write images into a video
- Extract texture from the RawImage object from Unity, and encode each frame's texture into a video using OpenCV VideoWriter
- Uses EMGU | OpenCVSharp4
- Requires runtime dll for Android

Most reliable option if the runtime issue with the Android devices can be resolved
Cannot use EMGU due to paywall

## Method 3: Use FFMPEG to write images into a video
- Extract texture from the RawImage object from Unity, and encode each frame's texture into a video using FFMPEG

Could not find suitable NuGet package to use with Android + Unity + C#

## Method 4: Develop a FFMPEG wrapper to use with the NZOrnis
- DIY option
- Huge learning curve and time allocation requirement
- Probably the best option in the long-term