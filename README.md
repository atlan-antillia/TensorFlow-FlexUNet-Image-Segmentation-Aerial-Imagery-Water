<h2>TensorFlow-FlexUNet-Image-Segmentation-Aerial-Imagery-Water (2025/11/18)</h2>

Toshiyuki Arai<br>
Software Laboratory antillia.com<br>
<br>
This is the first experiment of Image Segmentation for <b>Aerial Imagery Water</b> (Singleclass)  based on 
our <a href="./src/TensorFlowFlexUNet.py">TensorFlowFlexUNet</a>
 (<b>TensorFlow Flexible UNet Image Segmentation Model for Multiclass</b>)
, and a 572x572  pixels 
<a href="https://drive.google.com/file/d/14bDN0tYyIqYWRTriqOTOYm6HnrlX62kY/view?usp=sharing">
<b>Augmented-Water-ImageMask-Dataset.zip</b></a>
which was derived by us from 
<a href="https://gisstar.gsi.go.jp/gsi-dataset/07/H1-No18-572.zip">H1-No18-572.zip
</a> in Japanese web site <a href="https://gisstar.gsi.go.jp/gsi-dataset/07/index.html">GSI Dataset-07 (Waters)</a><br><br>
<b>Data Augmentation Strategy</b><br>
To address the limited size of <b>GSI Dataset-07 (Waters)</b>, which contains 1,250 images and overlay-masks respectively,
we used our offline augmentation tool <a href="https://github.com/sarah-antillia/ImageMask-Dataset-Offline-Augmentation-Tool"> 
ImageMask-Dataset-Offline-Augmentation-Tool</a>
 to augment the original dataset.
<br><br>
<hr>
<b>Actual Image Segmentation for Images of 572x572 pixels</b><br>
As shown below, the inferred masks predicted by our segmentation model trained on the 
Augmented dataset appear similar to the ground truth masks, but they lack precision in certain areas<br>
<!--
<b>Shadowed areas problem</b><br>
Especially, on the third example, the dark areas of raw image that are covered by the shadow of another objects,
although they are marked as Water areas in the ground truth, 
 are classified as a different category region at this pixel level segmentation model, 
 and therefore, such shadowed areas cannot be recongnized as part of the Water region.
-->
<br>
<table>
<tr>
<th>Input: image</th>
<th>Mask (ground_truth)</th>
<th>Prediction: inferred_mask</th>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/Water/mini_test/images/897.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Water/mini_test/masks/897.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Water/mini_test_output/897.png" width="320" height="auto"></td>
</tr>
</tr>
<td><img src="./projects/TensorFlowFlexUNet/Water/mini_test/images/493.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Water/mini_test/masks/493.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Water/mini_test_output/493.png" width="320" height="auto"></td>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/Water/mini_test/images/1200.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Water/mini_test/masks/1200.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Water/mini_test_output/1200.png" width="320" height="auto"></td>
</tr>
</table>
<hr>
<br>
<h3>
1 Dataset Citation
</h3>
The dataset used here was derived from 

<a href="https://gisstar.gsi.go.jp/gsi-dataset/07/H1-No18-572.zip">H1-No18-572.zip</a>
in Japanese web site <a href="https://gisstar.gsi.go.jp/gsi-dataset/07/index.html">
GSI Dataset-07 (Waters)
</a>
<br><br>
Please see also English page 
<a href="https://www.gsi.go.jp/ENGLISH/index.html">
GSI: Geospatial Information Authority of Japan
</a>
<br>
<br>

<b>GSI Dataset-02 (Waters)</b><br>

<b>Overview</b><br>
This data is intended for use in machine learning, and is an 8-bit, 3-channel image of an aerial photograph taken with a 
ground pixel size of 20 cm, with pixels that show roads labeled in red (RGB:#FF0000). <br>
For use in machine learning, each piece of data consists of two pairs: the original image and the labeled image, 
and each pair can be identified by its file name.
<br><br>

<b>Image specifications</b><br>
Image sizes are available in two sizes: 572 x 572 pixels and 286 x 286 pixels. 
Both images have a bit depth of 8 bits per channel and are in PNG format.<br>
As of November 10, 2022, there are 1,250 pairs of 572 x 572 pixel images and 6,250 pairs of 286 x 286 pixel images available for download.
<br>
<br>
<b>Source</b><br>
 This data can be used under <a href="https://www.gsi.go.jp/ENGLISH/page_e30286.html">
 Geospatial Information Authority of Japan (GSI) Website Terms of Use</a>. <br>
 If you use it in a research presentation, etc., please indicate the source as follows:<br>
<b>
Geospatial Information Authority of Japan (2022): <br>
Training image data for road extraction using CNN, Geospatial Information Authority of Japan Technical Paper H1-No.17.
</b>
<br>
<br>
<b>License</b><br>
<a href="https://www.digital.go.jp/en/resources/open_data/public_data_license_v1.0">
Public Data License (Version 1.0)
</a>
<br>
<br>
<h3>
2 Water ImageMask Dataset
</h3>
 If you would like to train this Water Segmentation model by yourself,
 please download <a href="https://drive.google.com/file/d/14bDN0tYyIqYWRTriqOTOYm6HnrlX62kY/view?usp=sharing">
 <b>Augmented-Water-ImageMask-Dataset.zip </b></a>
on the google drive, expand the downloaded, and put it under dataset folder to be:
<pre>
./dataset
└─Water
    ├─test
    │  ├─images
    │  └─masks
    ├─train
    │  ├─images
    │  └─masks
    └─valid
        ├─images
        └─masks
</pre>
<b>Water Statistics</b><br>
<img src ="./projects/TensorFlowFlexUNet/Water/Water_Statistics.png" width="512" height="auto"><br>
<br>
As shown above, the number of images of train and valid datasets is large enough to use for a training set of our segmentation model.
<br><br>
In our dataset, each colorized mask  was generated by subtracting a raw image from the corresponding
 mask overlay, and colorizing the subtracted image with blue, as shown below.
 
<table>
<tr>
<th>mask overlay</th><th>raw image</th><th>colorized mask</th>
</tr>
<tr>

<td><img src="./projects/TensorFlowFlexUNet/Water/asset/overlay_14.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Water/asset/raw_14.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Water/asset/colorized_14.png" width="320" height="auto"></td>
</tr>
<tr>

<td><img src="./projects/TensorFlowFlexUNet/Water/asset/overlay_58.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Water/asset/raw_58.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Water/asset/colorized_58.png" width="320" height="auto"></td>
</tr>

<td><img src="./projects/TensorFlowFlexUNet/Water/asset/overlay_104.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Water/asset/raw_104.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Water/asset/colorized_104.png" width="320" height="auto"></td>
</tr>

</table>


<br><br>
<b>Train_images_sample</b><br>
<img src="./projects/TensorFlowFlexUNet/Water/asset/train_images_sample.png" width="1024" height="auto">
<br>
<b>Train_masks_sample</b><br>
<img src="./projects/TensorFlowFlexUNet/Water/asset/train_masks_sample.png" width="1024" height="auto">
<br>
<br>
<h3>
3 Train TensorFlowUNet Model
</h3>
 We trained Water TensorFlowFlexUNet Model by using the following
<a href="./projects/TensorFlowFlexUNet/Water/train_eval_infer.config"> <b>train_eval_infer.config</b></a> file. <br>
Please move to ./projects/TensorFlowFlexUNet/Water and, and run the following bat file.<br>
<pre>
>1.train.bat
</pre>
, which simply runs the following command.<br>
<pre>
>python ../../../src/TensorFlowFlexUNetTrainer.py ./train_eval_infer.config
</pre>
<hr>

<b>Model parameters</b><br>
Defined a small <b>base_filters = 16</b> and large <b>base_kernels = (7,7)</b> for the first Conv Layer of Encoder Block of 
<a href="./src/TensorFlowFlexUNet.py">TensorFlowFlexUNet.py</a> 
and a large num_layers (including a bridge between Encoder and Decoder Blocks).
<pre>
[model]
image_width    = 512
image_height   = 512
image_channels = 3

num_classes    = 2

base_filters   = 16
base_kernels   = (7,7)
num_layers     = 8
dropout_rate   = 0.05
dilation       = (1,1)

</pre>

<b>Learning rate</b><br>
Defined a very small learning rate.  
<pre>
[model]
learning_rate  = 0.00007
</pre>

<b>Online augmentation</b><br>
Disabled our online augmentation.  
<pre>
[model]
model         = "TensorFlowFlexUNet"
generator     = False
</pre>

<b>Loss and metrics functions</b><br>
Specified "categorical_crossentropy" and <a href="./src/dice_coef_multiclass.py">"dice_coef_multiclass"</a>.<br>
You may specify other loss and metrics function names.<br>
<pre>
[model]
loss           = "categorical_crossentropy"
metrics        = ["dice_coef_multiclass"]
</pre>
<b>Learning rate reducer callback</b><br>
Enabled learing_rate_reducer callback, and a small reducer_patience.
<pre> 
[train]
learning_rate_reducer = True
reducer_factor     = 0.5
reducer_patience   = 4
</pre>

<b>Early stopping callback</b><br>
Enabled early stopping callback with patience parameter.
<pre>
[train]
patience      = 10
</pre>

<b>RGB Color map</b><br>
rgb color map dict for Water 1+1 classes.
<pre>
[mask]
mask_datatype    = "categorized"
mask_file_format = ".png"
;                    water:blue
rgb_map = {(0,0,0):0,(0,0,255):1, }
</pre>

<b>Epoch change inference callback</b><br>
Enabled <a href="./src/EpochChangeInferencer.py">epoch_change_infer callback (EpochChangeInferencer.py)</a></b>.<br>
<pre>
[train]
epoch_change_infer       = True
epoch_change_infer_dir   =  "./epoch_change_infer"
num_infer_images         = 6
</pre>

By using this callback, on every epoch_change, the inference procedure can be called
 for 6 images in <b>mini_test</b> folder. This will help you confirm how the predicted mask changes 
 at each epoch during your training process.<br> <br> 

<b>Epoch_change_inference output at starting (epoch 1,2,3)</b><br>
<img src="./projects/TensorFlowFlexUNet/Water/asset/epoch_change_infer_at_start.png" width="1024" height="auto"><br>
<br>
<b>Epoch_change_inference output at middlepoint (epoch 29,30,31)</b><br>
<img src="./projects/TensorFlowFlexUNet/Water/asset/epoch_change_infer_at_middlepoint.png" width="1024" height="auto"><br>
<br>

<b>Epoch_change_inference output at ending (epoch 59,60,61)</b><br>
<img src="./projects/TensorFlowFlexUNet/Water/asset/epoch_change_infer_at_end.png" width="1024" height="auto"><br>
<br>


In this experiment, the training process was terminated at epoch 61.<br><br>
<img src="./projects/TensorFlowFlexUNet/Water/asset/train_console_output_at_epoch61.png" width="720" height="auto"><br>
<br>

<a href="./projects/TensorFlowFlexUNet/Water/eval/train_metrics.csv">train_metrics.csv</a><br>
<img src="./projects/TensorFlowFlexUNet/Water/eval/train_metrics.png" width="520" height="auto"><br>

<br>
<a href="./projects/TensorFlowFlexUNet/Water/eval/train_losses.csv">train_losses.csv</a><br>
<img src="./projects/TensorFlowFlexUNet/Water/eval/train_losses.png" width="520" height="auto"><br>

<br>

<h3>
4 Evaluation
</h3>
Please move to a <b>./projects/TensorFlowFlexUNet/Water</b> folder,<br>
and run the following bat file to evaluate TensorFlowUNet model for Water.<br>
<pre>
./2.evaluate.bat
</pre>
This bat file simply runs the following command.
<pre>
python ../../../src/TensorFlowFlexUNetEvaluator.py ./train_eval_infer.config
</pre>

Evaluation console output:<br>
<img src="./projects/TensorFlowFlexUNet/Water/asset/evaluate_console_output_at_epoch61.png" width="720" height="auto">
<br><br>Image-Segmentation-Water

<a href="./projects/TensorFlowFlexUNet/Water/evaluation.csv">evaluation.csv</a><br>

The loss (categorical_crossentropy) to this Water/test was not low, anot dice_coef_multiclass not high as shown below.
<br>
<pre>
categorical_crossentropy,0.162
dice_coef_multiclass,0.907
</pre>
<br>
<h3>
5 Inference
</h3>
Please move to a <b>./projects/TensorFlowFlexUNet/Water</b> folder<br>
,and run the following bat file to infer segmentation regions for images by the Trained-TensorFlowFlexUNet model for Water.<br>
<pre>
./3.infer.bat
</pre>
This simply runs the following command.
<pre>
python ../../../src/TensorFlowFlexUNetInferencer.py ./train_eval_infer.config
</pre>
<hr>
<b>mini_test_images</b><br>
<img src="./projects/TensorFlowFlexUNet/Water/asset/mini_test_images.png" width="1024" height="auto"><br>
<b>mini_test_mask(ground_truth)</b><br>
<img src="./projects/TensorFlowFlexUNet/Water/asset/mini_test_masks.png" width="1024" height="auto"><br>

<hr>
<b>Inferred test masks</b><br>
 
<img src="./projects/TensorFlowFlexUNet/Water/asset/mini_test_output.png" width="1024" height="auto"><br>
<br>
<hr>
<b>Enlarged images and masks for Images of 572x572 pixels </b><br>

<table>
<tr>

<th>Image</th>
<th>Mask (ground_truth)</th>
<th>Inferred-mask</th>
</tr>

<td><img src="./projects/TensorFlowFlexUNet/Water/mini_test/images/480.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Water/mini_test/masks/480.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Water/mini_test_output/480.png" width="320" height="auto"></td>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/Water/mini_test/images/605.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Water/mini_test/masks/605.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Water/mini_test_output/605.png" width="320" height="auto"></td>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/Water/mini_test/images/745.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Water/mini_test/masks/745.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Water/mini_test_output/745.png" width="320" height="auto"></td>
</tr>


<tr>
<td><img src="./projects/TensorFlowFlexUNet/Water/mini_test/images/1010.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Water/mini_test/masks/1010.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Water/mini_test_output/1010.png" width="320" height="auto"></td>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/Water/mini_test/images/1200.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Water/mini_test/masks/1200.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Water/mini_test_output/1200.png" width="320" height="auto"></td>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/Water/mini_test/images/deformed_alpha_1300_sigmoid_8_71.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Water/mini_test/masks/deformed_alpha_1300_sigmoid_8_71.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Water/mini_test_output/deformed_alpha_1300_sigmoid_8_71.png" width="320" height="auto"></td>
</tr>


</table>
<hr>
<br>

<h3>
References
</h3>

<b>1. TensorFlow-FlexUNet-Image-Segmentation-Model</b><br>
Toshiyuki Arai antillia.com <br>
<a href="https://github.com/sarah-antillia/TensorFlow-FlexUNet-Image-Segmentation-Model">
https://github.com/sarah-antillia/TensorFlow-FlexUNet-Image-Segmentation-Model
</a>
<br>
<br>
<b>2. TensorFlow-FlexUNet-Tiled-Image-Segmentation-Aerial-Imagery</b><br>
Toshiyuki Arai antillia.com <br>
<a href="https://github.com/atlan-antillia/TensorFlow-FlexUNet-Tiled-Image-Segmentation-Aerial-Imagery">
https://github.com/atlan-antillia/TensorFlow-FlexUNet-Tiled-Image-Segmentation-Aerial-Imagery
</a>
<br>
<br>
<b>3. TensorFlow-FlexUNet-Image-Segmentation-Aerial-Imagery-Solar-Panel</b><br>
Toshiyuki Arai antillia.com <br>
<a href="https://github.com/atlan-antillia/TensorFlow-FlexUNet-Image-Segmentation-Aerial-Imagery-Solar-Panel">
https://github.com/atlan-antillia/TensorFlow-FlexUNet-Image-Segmentation-Aerial-Imagery-Solar-Panel
</a>
<br>
<br>
<b>4. TensorFlow-FlexUNet-Image-Segmentation-Aerial-Imagery-Road</b><br>
Toshiyuki Arai antillia.com <br>
<a href="https://github.com/atlan-antillia/TensorFlow-FlexUNet-Image-Segmentation-Aerial-Imagery-Road">
https://github.com/atlan-antillia/TensorFlow-FlexUNet-Image-Segmentation-Aerial-Imagery-Road
</a>
