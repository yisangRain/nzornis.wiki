# Options

1. OpenCV GrabCut
2. MediaPipe segmentation
3. Segment Anything Model (SAM)

## Chosen: OpenCV GrabCut

Spike was done for the other two ML based options.
MediaPipe resulted in similar output compared to the GrabCut algorithm performed at 3 iterations. MediaPipe solution was more susceptible to the video noises (i.e. rain, snow, or dust) compared to the GrabCut.
SAM performed the best when it came to the segmentation results. However, no suitable documentation was found to implement the model into the project in reasonable time. Therefore, SAM was not chosen as the segmentation method.

# Converting to AR

The AR object can exist as either flat 2D or full 3D object within Unity AR.
Yet, it requires full 360 degree scanning of the target object to create 3D model for 3D AR. Which is not a feasible option when the target subjects are wild animals. Possible options for full 3D includes using pre-built Blender (or similar) model, or wrapping the archetype 3D model with the extracted subject texture from the video. Both are not researched due to obvious heavy overhead work required to implement the option. (i.e. must build model per bird archetype, and rig the skeleton).

Thus 2D video with the main subject segmented is chosen as the method

## Removing background
Background needs to be removed from the source video - thus GrabCut algorithm was used to create a new video from the source with all of the background pixels replaced with RGB green (0, 255, 0). This bright green pixels are then turned transparent using the Chroma-key shader within Unity.

### Shader options
* Alpha is black
* Chroma-key

'Alpha is black' option refers to a shader that takes all black pixels RGB (0,0,0) and turns them transparent. This shader was trialed and decided not suitable for the purpose of the project. Shadows and black-colouring of the birds were affected as well.

Chroma-key shader gave most reliable results. Despite the prior worry, the shader did not eat through the green-coloured birds (i.e. Kea).

### Other thoughts
Maybe chroma-key shader could be applied dynamically with different base colours depending on the average colour of the video.
i.e. if average colour is green, apply segmentation mask to change all background into red pixels. Then apply chroma-key red shader.





