In this tutorial, we explain how to preprocess raw images to enhance their quality, which directly improves the accuracy of segmentation and tracking. We provide instructions on running CellProfiler, using TrackRefiner on the results from CellProfiler, and interpreting the output of TrackRefiner. 

The dataset used in this tutorial, available for download from the provided link, is based on the ‘agar’ scenario with a 3-minute interval time and a 10-minute doubling time.

[raw_images_K12.zip](https://github.com/user-attachments/files/18551009/raw_images_K12.zip)


**Be Careful**: Ensure your images are in the correct order.

Sometimes, issues arise when images are named inconsistently, such as `frame_9, frame_10, ..., frame_100`. This naming format can cause problems because the file system may sort the images in an unexpected order (e.g., `frame_100` might appear between `frame_10 and frame_11`). To avoid this, the number of digits in the filenames should be consistent. For example, use names like `frame_009, frame_010, ..., frame_100`. This ensures proper numerical sorting and prevents issues during processing.


## 1. Preprocessing
### 1.1 Enhancing Image Quality
Improving image quality reduces the risk of noise, segmentation errors, and inaccurate tracking.

To achieve this, you can use tools such as <a href='https://imagej.net/'>ImageJ</a>. 

An important recommendation during preprocessing is to maximize the contrast between the borders and interiors of objects, as this helps segmentation tools better detect and define the complete regions of objects and distinguish between them. For instance, you can apply the **Unsharp Mask filter** in ImageJ, **adjust brightness/contrast**, or utilize other methods that improve clarity and make object boundaries more distinguishable.

Additionally, you can crop the region of interest (ROI) in your images using ImageJ's crop option. By cropping, you can remove noisy or irrelevant parts of the images, such as bacteria outside the walls of a microfluidic scenario or regions beyond your area of interest.


### 1.2 Remove Jitter
Jitter can significantly affect tracking accuracy. To reduce jitter, you can use the following script provided by TrackRefiner (<a href='https://github.com/Ati-74/Trackrefiner/blob/main/script/jitterRemover.py'> jitterRemover.py</a>):

```
python jitterRemover.py -i raw_images_K12 -o modified_images_K12
```

In this script, the `-i` argument specifies the folder containing your input images, which can be the output from the <a href='https://github.com/Ati-74/Trackrefiner/wiki/Tutorial#11-enhancing-image-quality'>Enhancing Image Quality</a> step or your raw images if their quality is sufficient. The `-o` argument defines the output directory where the corrected images will be saved. This script removes jitter from the specified folder of images using phase cross-correlation and saves the aligned images to the designated output directory.

**Note:** If the amount of jitter in your images is high, this script will reduce it but may not completely eliminate it. It’s a good idea to visually inspect your images before and after jitter removal to evaluate the improvements.

The results of preprocessing on K12 data are available for download from the following link:

[modified_images_K12.zip](https://github.com/user-attachments/files/18551075/modified_images_K12.zip)

