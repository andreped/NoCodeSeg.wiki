**A tutorial/description of how to predict (multiclass) with DeepMIB on the WSI level (no need for patches) on exported rendered downsampled whole slide images (WSIs) from QuPath, and importing the predictions directly back into QuPath**

- Download and install the latest MIB-version, with support for creating TIFs directly from predictions: http://mib.helsinki.fi/web-update/MIB2_Win.exe

- Download and install the latest QuPath-version: https://github.com/qupath/qupath/releases/download/v0.3.2/QuPath-0.3.2-Windows.msi

- This is an example from the PANDA dataset, which can be downloaded from here (whole slide images from prostate with corresponding masks with the following annotations (color nr 1, 2, 3, 4, 5 = "Stroma", "Benign", "Gleason3", "Gleason4", "Gleason5"): https://www.kaggle.com/competitions/prostate-cancer-grade-assessment/data

- In this example we've use a few images from the PANDA Radboud dataset:
![Screenshot_1672](https://user-images.githubusercontent.com/43611111/166731138-645a29d6-5bdc-46c0-a0cd-01ba0868c408.png)

- Annotations can be imported by using the same script as we'll use later to import downsampled WSI prediciton tifs from DeepMIB, which can be found in the NoCodeSeg repository: https://github.com/andreped/NoCodeSeg/blob/main/source/importStitchedTIFfromMIB.groovy

Remember to chose the "FastPathology" setting so that the script does not expect "Labels_" before each file name:
```
def masksPath = "G:/DeepMIBprojects/PANDA/4_Results_Predict_10_PANDA_WSIs_multiclass_demo_040522/Testset_10_WSIs_040522/Masks_full_resolution/"
def downsample = 1.0;
def extension = ".tif"
def classNames = ["Stroma", "Benign", "Gleason3", "Gleason4", "Gleason5"]  // example class names, for single class use ["Benign"]
boolean fromFP = true  // if predictions are stored in a FP-like manner (two-level folder structure = true)
boolean fromMIB = false  // if predictions are from MIB, they will need to be renamed adding "labels_"
```
![Screenshot_1685](https://user-images.githubusercontent.com/43611111/166806657-8075fdfe-e3c2-46f4-a41a-181a990d2b7f.png)

- Say we've already trained a deep segmentation network in DeepMIB from the PANDA dataset, by exporting tiles from QuPath and training in DeepMIB, as described here in this tutorial: https://youtu.be/9dTfUwnL6zY

- The network was trained from exported patches from the PANDA WSIs with corresponding imported annotations. We've deleted the "Stroma" class (import value 1) annotations and creating a combined "Tumor" class for "Gleason3", "Gleason4", and "Gleason5" with this QuPath script: 
```
replaceClassification('Gleason3', 'Tumor')
replaceClassification('Gleason4', 'Tumor')
replaceClassification('Gleason5', 'Tumor')
```

-  A lot of the PANDA dataset is incompletely or falsely labelled, so say we want to use the trained deep segmentation netowk to predict a few more WSIs which we've identified as incorrectly labelled, so we later can correct the annotations in QuPath and then add to our training data. 

- First, we'll export a rendered 2x downsampled version of the PANDA WSIs we want to predict in DeepMIB using this script from Pete Bankhead, the creator of QuPath:
```
/**
 * Script to export a rendered (RGB) image in QuPath v0.2.0.
 *
 * This is much easier if the image is currently open in the viewer,
 * then see https://qupath.readthedocs.io/en/latest/docs/advanced/exporting_images.html
 *
 * The purpose of this script is to support batch processing (Run -> Run for project (without save)),
 * while using the current viewer settings.
 *
 * Note: This was written for v0.2.0 only. The process may change in later versions.
 *
 * @author Pete Bankhead
 */

import qupath.imagej.tools.IJTools
import qupath.lib.gui.images.servers.RenderedImageServer
import qupath.lib.gui.viewer.overlays.HierarchyOverlay
import qupath.lib.regions.RegionRequest

import static qupath.lib.gui.scripting.QPEx.*

// It is important to define the downsample!
// This is required to determine annotation line thicknesses
double downsample = 2

// Add the output file path here
String path = buildFilePath(PROJECT_BASE_DIR, 'Rendered_DS2_WSIs_040522', getProjectEntry().getImageName() + '.jpg')

// Request the current viewer for settings, and current image (which may be used in batch processing)
def viewer = getCurrentViewer()
def imageData = getCurrentImageData()

// Create a rendered server that includes a hierarchy overlay using the current display settings
def server = new RenderedImageServer.Builder(imageData)
    .downsamples(downsample)
    .layers(new HierarchyOverlay(viewer.getImageRegionStore(), viewer.getOverlayOptions(), imageData))
    .build()

// Write or display the rendered image
if (path != null) {
    mkdirs(new File(path).getParent())
    writeImage(server, path)
} else
    IJTools.convertToImagePlus(server, RegionRequest.createInstance(server)).getImage().show()

```
- The 2x downsampled images are stored in a folder in the QuPath project. Remember to move the resultant jpg images into an "Images" folder before proceeding to DeepMIB prediction, as DeepMIB looks for an "Images" folder in the specified prediction folder:
![Screenshot_1682](https://user-images.githubusercontent.com/43611111/166802418-8d001698-20b6-4a8e-95be-d266b164c5d6.png)

- We'll set this as the prediction folder in DeepMIB and create a "4_Results...." folder which will contain the tif files from the predictions.
![Screenshot_1675](https://user-images.githubusercontent.com/43611111/166795740-10c65747-2620-44b7-8506-764313a7adac.png)

- We'll set the output from the prediction to TIF compressed format and also tick the "bigimage mode" (this prevents overloading the GPU when predictiing on larger image files). 
![Screenshot_1678](https://user-images.githubusercontent.com/43611111/166798418-7b174b89-0648-4d62-9b06-c719b5137dae.png)

- The resultant tifs can now be found here after pressing "Predict":
![Screenshot_1684](https://user-images.githubusercontent.com/43611111/166802590-f6e689c0-e6b6-4fe5-ab44-c56c0508c24e.png)

- For this demo I've use jpg converted from the original tiff images in the PANDA dataset to save some disk space. The ".jpg" is included in the filename for some reason after the rendering export from Qupath, so we'll remove ".jpg" from the filename in BulkRenameUtility (https://www.bulkrenameutility.co.uk/):
![Screenshot_1681](https://user-images.githubusercontent.com/43611111/166802852-707d1cc3-36cd-4fd9-8482-9f40fb149641.png)

- We'll also copy the path to the "ResultsModels" folder in our DeepMIB project directory and change the slashes in Notepad first:
![Screenshot_1680](https://user-images.githubusercontent.com/43611111/166803449-e44a6699-565e-423e-9c81-56c3a75b1fed.png)

- Now we're ready to import the WSI-predictions into QuPath - just copy the path to the "ResultsModels" folder into the script from above and run in batch mode for all the images you've predicted in DeepMIB (script can be found here: https://github.com/andreped/NoCodeSeg/blob/main/source/importStitchedTIFfromMIB.groovy)
![Screenshot_1683](https://user-images.githubusercontent.com/43611111/166803788-b73705ae-b66e-46dc-8be9-ef888a37369d.png)

- That's it. You've now predicted WSIs with a multiclass deep segmentation network in DeepMIB from downsampled WSIs exported from QuPath, and imported the multiclass predictions into QuPath, all without patch generation. You're now ready to correct your predictions in QuPath and expand your dataset further through this active learning process.

- The multiclass supported import script below was created by @andreped