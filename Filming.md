# Converting a Series of Textures into a Video 

## Use FFMPEG for Mobile

As the OpenCV solution, although the easiest, is not available due to the paywall (EMGU) or runtime package issues (OpenCVSharp4) when running on the Android platform, the alternative solution of FFMPEG was chosen.

The solution uses the [Mobile FFMPEG](https://github.com/tanersener/mobile-ffmpeg) NuGet package. 
Note: The repository is no longer maintained.

For more information, visit: [Using MobileFFmpeg in Unity](https://github.com/tanersener/mobile-ffmpeg/wiki/Using-MobileFFmpeg-in-Unity).

## Future Ideas

For maintainability and reliability, the ideal long-term solution is to develop an in-house method to convert the series of Unity Texture data into a video. However, within the context of the immediate project, this solution would require significant resources to develop within the given project timeframe.

# Research

## Method 1: Use Built-In Camera App

- Access and rely on the device's default camera application to record a video.

This method results in the best video quality but makes it difficult to extract device movement data during filming.

## Method 2: Use OpenCV to Write Images into a Video

- Extract texture from the RawImage object in Unity and encode each frame's texture into a video using OpenCV VideoWriter.
- Uses EMGU or OpenCVSharp4.
- Requires runtime DLL for Android, which does not exist for OpenCVSharp4 that is compatible with Unity Android.

This method is the most reliable option if the runtime issue with Android devices can be resolved. EMGU cannot be used due to the paywall.

### To Use OpenCVSharp4 with Unity (Windows, Linux, or iOS):

1. Install the NuGetForUnity asset in the Unity editor.
2. Get the OpenCVSharp4 NuGet package.
3. Get the runtime for the target platform.
4. If a .dll is missing, download the full package from [OpenCVSharp GitHub](https://github.com/shimat/opencvsharp) and take the .dll from the extracted package.
5. Paste the .dll into the Assets/Plugins folder.
6. You might need an H264 encoder as well: [OpenH264 Releases](https://github.com/cisco/openh264/releases).

## Method 3: Use FFMPEG to Write Images into a Video

- Extract texture from the RawImage object in Unity and encode each frame's texture into a video using FFMPEG.
- To use FFMPEG, save each frame as an image and then use it to encode into a video.
- The saving process may cause memory issues.

## Method 4: Develop an FFMPEG Wrapper or Similar Solution to Use with NZOrnis

- DIY option.
- Huge learning curve and time allocation requirement.
- Probably the best option in the long-term.