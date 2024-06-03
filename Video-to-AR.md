Here is the edited version of your markdown document:

# Options

1. OpenCV GrabCut
2. MediaPipe Segmentation
3. Segment Anything Model (SAM)

## Chosen: OpenCV GrabCut

Spike testing was performed for the other two ML-based options. MediaPipe produced similar output compared to the GrabCut algorithm performed at 3 iterations. However, MediaPipe was more susceptible to video noise (e.g., rain, snow, or dust) compared to GrabCut. SAM achieved the best segmentation results but was not chosen due to the lack of suitable documentation for timely implementation in the project.

# Converting to AR

The AR object can exist as either a flat 2D or full 3D object within Unity AR. Creating a 3D model for 3D AR requires a full 360-degree scan of the target object, which is not feasible for wild animals. Possible options for 3D include using pre-built models from Blender (or similar software) or wrapping an archetype 3D model with the extracted subject texture from the video. These options were not researched due to the significant overhead required (e.g., building a model for each bird archetype and rigging the skeleton).

Therefore, a 2D video with the main subject segmented was chosen as the method.

## Removing Background

The background needs to be removed from the source video. The GrabCut algorithm was used to create a new video from the source, replacing all background pixels with RGB green (0, 255, 0). These bright green pixels are then turned transparent using the Chroma-key shader within Unity.

### Shader Options

- Alpha is Black
- Chroma-key

The 'Alpha is Black' option refers to a shader that makes all black pixels RGB (0,0,0) transparent. This shader was tested but found unsuitable as it affected shadows and the black coloring of the birds.

The Chroma-key shader provided the most reliable results. Despite initial concerns, the shader did not affect green-colored birds (e.g., Kea).

### Other Thoughts

A dynamic application of the Chroma-key shader could be considered, with different base colors depending on the average color of the video. For example, if the average color is green, apply a segmentation mask to change all background pixels to red, then apply a Chroma-key red shader.