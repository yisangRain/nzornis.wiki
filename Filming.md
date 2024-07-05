# How to film - research

## Method 1: Use built-in camera app
- Access and rely on the device's default camera application to record a video.

Results in the best video quality. Yet it is difficult to extract device movement data during the filming.

## Method 2: Use OpenCV to write images into a video
- Extract texture from the RawImage object from Unity, and encode each frame's texture into a video using OpenCV VideoWriter
- Uses EMGU | OpenCVSharp4
- Requires runtime dll for Android - which does not exist for OpenCVsharp4

Most reliable option if the runtime issue with the Android devices can be resolved. Cannot use EMGU due to paywall.

### To use OpenCVSharp4 with Unity Windows (or Linux, or iOS):
1. Install NuGetForUnity asset on Unity editor
2. Get OpenCVSharp4 NuGet
3. Get Runtime for the target platform
4. if .dll missing, download the full package from https://github.com/shimat/opencvsharp and take .dll from the extracted package.
5. Paste the .dll into the Assets/Plugins
6. Might need H264 encoder as well: https://github.com/cisco/openh264/releases

## Method 3: Use FFMPEG to write images into a video
- Extract texture from the RawImage object from Unity, and encode each frame's texture into a video using FFMPEG
- to use FFMPEG, must save each frame into an image and then use it to encode into video
Testing https://github.com/tanersener/mobile-ffmpeg/wiki/Using-MobileFFmpeg-in-Unity

## Method 4: Develop a FFMPEG wrapper to use with the NZOrnis
- DIY option
- Huge learning curve and time allocation requirement
- Probably the best option in the long-term