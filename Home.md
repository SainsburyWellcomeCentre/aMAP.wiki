# A Manual for aMAP #
Welcome to the aMAP companion guide. This guide contains all the information needed to perform automated mouse atlas propagation on full-brain 3D datasets. If you have any questions regarding this manual or run into any issues trying to use aMAP, please contact me at Christian.Niedworok.12[at]ucl.ac.uk

# What is aMAP
aMAP is a tool for optimized automated mouse atlas propagation based on clinical registration software (NiftyReg) for anatomical segmentation of high-resolution 3D fluorescence images of the adult mouse brain. aMAP permits propagation of a 3D mouse atlas of the entire adult mouse brain in 40 min and its accuracy and reliability is shown to be on par with expert human raters. [Publication](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4941048/).

aMAP, internally uses and provides a graphical front-end to [NiftyReg](http://cmictig.cs.ucl.ac.uk/research/software/software-nifty/niftyreg) (a rapid image registration toolkit, originally developed for human MRI data), that we modified to enable rapid processing of high-resolution 3D light microscopy data. NiftyReg being originally devloped for MRI data, it uses the Neuroimaging Informatics Technology Initiative (NIfTI) image format which is often referred to by its .nii file extension.

aMAP consists of 3 main packages and an additional package with matlab tools to work with .nii images.
The main packages are:
* [the binaries for the registration software](http://www.gatsby.ucl.ac.uk/~test/aMAP-0.0.1.tar.gz)
* [the atlas used in the publication](http://www.gatsby.ucl.ac.uk/~test/atlas.tar.gz)
* [test data](http://www.gatsby.ucl.ac.uk/~test/testBrain.tar.gz).

# Installing aMAP
First see the prerequisites section below for a list of hardware and software requirements.

To install aMAP:
1. Download the above packages
2. Unpack the first (registration binaries) into any directory. This will create a new folder called **aMAP-0.0.1**.
3. Into this folder, uncompress the atlas and, if needed, the test data. This will create respective subfolders containing the relevant data.

We have also compiled a package to make working with .nii files in Matlab easier [(download here)](http://www.gatsby.ucl.ac.uk/~test/matlabTools.zip). It contains the [Nifti/Analyze toolkit](http://www.mathworks.com/matlabcentral/fileexchange/8797-tools-for-nifti-and-analyze-image) and a few additional helper functions used in this manual. The Matlab tools package can be extracted anywhere, but it will have to be added to matlab's search path (including subfolders).

## Prerequisites ##
<note>Segmentation requires a powerful machine. A workstation computer (e.g. Mac Pro or Dell Precision) **with at least 16GB of RAM** is necessary. For smooth viewing of .nii fils in matlab, we recommend **at least 24GB of RAM**.</note>
aMAP has been tested on Mac (OS X Yosemite) and Linux (Debian Jessie) machines, [for which binaries are provided](http://www.gatsby.ucl.ac.uk/~test/aMAP-0.0.1.tar.gz). The NiftyReg command line interface has been designed to also run on Windows, but this has not yet been tested by us and will require compilation from source. 
The following software is necessary:

### Image Viewer ###
Necessary to check the output of the registration. Recommended are [Fiji/ImageJ](http://fiji.sc/) or [ICY](http://icy.bioimageanalysis.org/)


**NOTE: Currently there is still a bug in the BioFormats library, that will likely prevent ImageJ and ICY from opening stitching results .nii files. Due to that, [Matlab](http://www.mathworks.com) with the addition of the [Nifti/Analyze toolkit](http://www.mathworks.com/matlabcentral/fileexchange/8797-tools-for-nifti-and-analyze-image) (which is also part of our [matlab tools package](http://www.gatsby.ucl.ac.uk/~test/matlabTools.zip)) is required to view the results or convert them to a format that ImageJ or ICY can read (see below)!**

### Input/Output File Conversion ###
Since [NiftyReg](http://sourceforge.net/p/niftyreg/git/ci/master/tree/), the registration tool used for aMAP, has been originally developed with MRI data in mind, it does not read .tiff files, but requires data to be either in the [Analyze (.img/.hdr)](https://en.wikipedia.org/wiki/Analyze_%28imaging_software%29) or [Nifti (.nii, .nii.gz)](http://nifti.nimh.nih.gov/) format. These formats provide additional information about the origin, physical size and orientation of the data that is necessary for the image registration. Fiji or ICY can read and display Nifti files, as long as the [BioFormats](http://www.openmicroscopy.org/site/products/bio-formats) library is installed, however BioFormats currently has a bug preventing it from reading large Nifti files. We have submitted a bugfix which has been accepted and should be included in the upcoming release of BioFormats. Until then, we recommend using [Matlab](http://www.mathworks.com) with the addition of the [Nifti/Analyze toolkit](http://www.mathworks.com/matlabcentral/fileexchange/8797-tools-for-nifti-and-analyze-image) (which is also part of our [matlab tools package](http://www.gatsby.ucl.ac.uk/~test/matlabTools.zip) to generate and open Nifti files.

### Atlas Data ###
aMAP has been verified using a smoothed version of the atlas developed by [Kim et al (2014)](http://www.cell.com/cell-reports/abstract/S2211-1247%2814%2901043-2), which is [available here](http://www.gatsby.ucl.ac.uk/~test/atlas.tar.gz). The structure associations for the brightness values in the segmentation file are noted in the accompanying .csv file and follow the nomenclature of the [Allen Mouse Brain Atlas](http://mouse.brain-map.org/).

## Using aMAP ##

### Data Preparation ###
For the image registration to work, the image data needs to be in the Nifti format. The Nifti format defines the default origin of the coordinate system as the most ventral, posterior, left voxel of the dataset. The positive axes are pointing away from that point, with x being left/right, y posterior/anterior and z ventral/dorsal:

![Nifti Origin Illustration](https://github.com/SainsburyWellcomeCentre/aMAP/blob/master/src/main/resources/wikiImgs/niftiorigin.png)

The atlas's coordinate system respects this default and using input data with a different axes arrangement will most likely result in failed segmentations. For comparability reasons, we further advise downsampling the images to the resolution used in our study (12.5µm isotropically) prior to conversion and registration. We have provided an example dataset in the testBrain folder showing a correctly oriented and formated Nifty file. When setting the voxel dimensions, please note that Nifti uses **mm** as its unit. Wrongly set units will cause the segmentation to fail.

#### Converting .tif to .nii using Matlab ####
<note>This paragraph assumes you have installed our [matlab tools package](http://www.gatsby.ucl.ac.uk/~test/matlabTools.zip) (see Prerequisites)</note>
To convert a .tif image to .nii, you can use our "tiff2nii" function:

For a coronal tiff with an isometric voxel size of 12µm, the code would be\\
```matlab 
niiImg = tiff2nii('/path/to/myImage.tiff', 'coronal', [0.012 0.012 0.012])
```
(you will need to adjust the path to your image accordingly). To view the resulting image, use the view_nii command:
```matlab 
view_nii(niiImg)
```

![Matlab Nii Viewer Image](https://github.com/SainsburyWellcomeCentre/aMAP/blob/master/src/main/resources/wikiImgs/niiviewer.png)

If the axes are oriented correctly, the view should be as shown in the image. The size of the images shown depends on the size of the surrounding window, so they may appear stretched or distorted, which can be remedied by resizing the window. However, if any of the axes are flipped you must either flip them manually using
```matlab 
flip(niiImg.img, 3);
```
with the number 3 representing the Axis to flip in the **output** image. Alternatively, you can recreate the nii adding any combination of the following flags: 'flipX', 'flipY', 'flipZ'; e.g.
```matlab 
niiImg = tiff2nii('/path/to/myImage.tiff', 'coronal', [0.012 0.012 0.012], 'flipX', 'flipZ')
```
In the above command, the axis names refer to axes in the **input** image.\\
When your Nifti file is correctly oriented, save it using
```matlab 
save_nii(niiImg, '/path/to/myImage.nii')
```
(you will need to adjust the path to your image accordingly). To load a saved .nii file in matlab use
```matlab 
myImage = load_nii('/path/to/myImage.nii')
```

###Automated Segmentation###
The easiest way to do automated segmentation is to use the **aMAP.jar** executable, which will provide a graphical interface to the whole process (part of the [aMAP binaries package](http://www.gatsby.ucl.ac.uk/~test/aMAP-0.0.1.tar.gz)). This interface has been tested on Mac and Linux machines. It is programmed in Java 7 and will require an adequate JRE/JDK. Alternatively, the niftyReg/bin folder contains subdirectories with the NiftyReg command line binaries for Linux and Mac systems. Finally, NiftyReg can be compiled from source (see below).

aMAP.jar can usually be started by double-clicking on it. If that doesn't work, you can start it from the command line by running
```bash 
java -jar /path/to/aMAP.jar
```
(with /path/to/ being replaced by the path to the .jar file).

### Parameter Explanation ###
The following parameters were used for the publication and are available, both through the graphical user interface and the command line tools. Parameters marked **aladin** concern the affine registration step, **f3d** parameters are used for the free-form registration and **transform** parameters concern the transformation of the atlas segmentation. Parameters marked **all** are applicable to all steps of the registration:

  * **-ref** (all) The "reference" image, the image that remains unchanged during the registration. This parameter is set to the downscaled brain that is to be segmented.
  * **-flo** (all) The "floating" image, the image that is morphed to increase similarity to the reference. This parameter is set to the average brain belonging to the atlas (aladin/f3d) or the atlas itself (resample).
  * **-res** (all) The output path for the resampled (transformed) floating image.
  * **-aff** The text file for the affine transformation matrix. The parameter can either be an output or input parameter: Aladin will output the affine matrix to this file, f3d will use the affine matrix generated by aladin as an input.
  * **-ln #** (aladin, f3d) Registration starts with further downsampled versions of the original data to optimize the global fit of the result and prevent "getting stuck" in local minima of the similarity function. This parameter determines how many downsampling steps are being performed, with each step halving the data size along each dimension.
  * **-lp #** (aladin, f3d) Determines how many of the downsampling steps defined by -ln will have their registration computed. The combination -ln 3 -lp 2 will e.g. calculate 3 downsampled steps, each of which is half the size of the previous one but only perform the registration on the 2 smallest resampling steps, skipping the full resolution data. Can be used to save time if running the full resolution doesn't result in noticable improvements.
  * **-sx #** (f3d) Sets the control point grid spacing in x. Positive values are interpreted as real values in mm, negative values are interpreted as the (positive) distances in voxels. Smaller grid spacing allows for more local deformations but increases the risk of overfitting. -sy and -sz are the equivalent for the y and z axis, respectively. If they are not defined separately, they are automatically set to the value given here.
  * **-be #** (f3d) Sets the bending energy, which is the coefficient of the penalty term, preventing the freeform registration from overfitting. The range is between 0 and 1 (exclusive) with higher values leading to more restriction of the registration.
  * **-smooR #** (f3d) Adds a gaussian smoothing to the reference image, with the sigma defined by the number. Positive values are interpreted as real values in mm, negative values are interpreted as distance in voxels.
  * **-smooF #** (f3d) Same as -smooF, only for the floating image.
  * **--rbn #** (f3d) Number of bins used for the generation of the histograms used for the calculation of Normalized Mutual Information on the reference image. **Note the double dash in front of this parameter!**
  * **--fbn #** (f3d) Same as --rbn, only for the floating image.
  * **-inter #** (transform) Defines the interpolation method used. Use -inter 0 for nearest neighbor interpolation, which is necessary to transform the atlas segmentation without corrupting the brain structure associations and is automatically applied when using the aMAP graphical user interface.

Additional Details about the underlying algorithms can be found in **Modat, M. et al. Fast free-form deformation using graphics processing units.** Computer methods and programs in biomedicine 98, 278-284, doi:10.1016/j.cmpb.2009.09.002 **(2010)**.

### Known issues with the graphical interface ####
Nifty data with invalid headers or wrong dimensions (e.g. voxel size of 12.5mm instead of 12 microns) can cause reg_aladin to crash with a segfault, which prevents the error log from being written.

## Working with the result ##
### Output files ###
When run from the graphical interface, aMAP will produce the following output files (myImage.nii is used as a placeholder for the dataset that is to be segmented):
* **myImage.niiAVERAGE_TRANSFORMED.nii** The average brain registered onto myImage.nii
* **myImage.niiSEGMENTATION.nii** The automated segmentation of myImage.nii
* **myImage.niiAFF.txt** The transformation matrix describing the affine registration of the average brain to myImage.nii
* **myImage.niiCPP.nii** The the control-point grid describing the complete (affine and free-form) registration of the average brain to myImage.nii

### Viewing .nii files in Matlab ###
As described above, [Matlab](http://www.mathworks.com) with the addition of the [Nifti/Analyze toolkit](http://www.mathworks.com/matlabcentral/fileexchange/8797-tools-for-nifti-and-analyze-image) can be used to work with and view .nii files. To open and view e.g. the segmentation, use
```matlab 
segmentation=load_nii('/path/to/myImage.niiSEGMENTATION.nii');
view_nii(segmentation);
```

### Converting .nii files to .tiff using Matlab ###
In the near future, ImageJ and ICY should be able to open .nii files without requiring file conversion. In the meantime, .nii files can be converted to .tiff using Matlab (this section assumes you have installed our [matlab tools package](http://www.gatsby.ucl.ac.uk/~test/matlabTools.zip)):
```matlab 
segmentation=load_nii('/path/to/myImage.niiSEGMENTATION.nii');
saveTiffStack(uint16(permute(segmentation.img, [2 1 3])), '/path/to/myImage.niiSEGMENTATION.tif');
```

### Quality Control ###
It is advisable to check all automated segmentations to ensure that the image registration worked correctly. A convenient way is to overlay the structure borders of the segmentations with the downscaled dataset that should be segmented. The outlines can be generated in matlab by first loading the segmentation file and then using our helper script to generate coronal outlines (this section assumes you have installed our [matlab tools package](http://www.gatsby.ucl.ac.uk/~test/matlabTools.zip)):
```matlab 
segmentation=load_nii('/path/to/myImage.niiSEGMENTATION.nii');
outlines = makeMultiOutline(segmentation.img);
saveTiffStack(uint16(permute(outlines, [2 1 3])), '/path/to/myImageOutlines.tif');
```
(You will need to adjust the path to your images accordingly.) The tiff can then be opened in e.g. Fiji/ImageJ and overlaid with the original image. Similarly, the registered average brain can be overlaid as well. It is stored as myimage.niiAVERAGE_TRANSFORMED.nii (where myimage.nii is the name of the original .nii file to be segmented).

## Command-line based segmentation ##
Instead of using the aMAP GUI, the registration can also be run by directly running the NiftyReg backend via the command line.
<note>The following assumes the NiftyReg binaries have been globally installed (either by linking/copying them to an executable folder or using the "make install" command when compiling from source). If not, you will have to provide the full path to the binaries in the commands (e.g. /home/myusername/aMAP/niftyReg/bin/linux_x64/reg_f3d). Any files marked in angle brackets e.g. <MyDownscaledDataset.nii> are placeholders which need to be replaced with the full path to the relevant file.</note>

First, the average brain of the atlas dataset has to be registered to the downscaled version of the individual dataset in two steps:\\
First the affine registration:
```bash 
reg_aladin -ref <MyDownscaledDataset.nii> -flo <Kim_OstenRef_ARA_v2_Average_Brain.nii> -ln 6 -lp 5 -aff <MyDownscaledDatasetAFF.txt>
```
This is the most time-consuming step and will produce the output the transformation matrix to <MyDownscaledDatasetAFF.txt>. This matrix is now used by the free-form registration:
```bash 
reg_f3d -ref <MyDownscaledDataset.nii> -flo <Kim_OstenRef_ARA_v2_Average_Brain.nii> -ln 6 -lp 4 -be 0.95 -smooR -1 -smooF -1 --fbn 128 --rbn 128 -sx -10 -aff <MyDownscaledDatasetAFF.txt> -cpp <MyDownscaledDatasetCPP.nii>
```
Finally, the combined transformation has to be applied to the atlas segmentation data:
```bash 
reg_resample -ref <MyDownscaledDataset.nii> -flo <Kim_ORL_ARA_v2.3_Segmentation_Smoothed.nii> -cpp <MyDownscaledDatasetCPP.nii> -res <MyDownscaledDataset_SEGMENTATION.nii> -inter 0
```

## Compilation from source ##
### Development tools ###
In order to build the image registration tools from scratch, a functional compiler toolchain, cmake and git are required. Prior knowledge of these tools is helpful but not strictly necessary.

**[GIT](https://git-scm.com/)** is a command line tool to control different versions of documents. It is mostly used to manage software development, especially if multiple people work on the same software. You will need it to download NiftyReg. On Linux, if it isn't already installed it is certainly in your distributions package manager (e.g. ''sudo aptitude install git'' on debian). On mac, it is recommended to install the XCode command line tools, which include git and a number of other extremely useful tools, such as GCC (see below). Windows users can find git at [[https://git-scm.com/download/win]]

**[CMAKE](http://www.cmake.org/)** is a build management tool, meaning it is used to organize and simplify all the steps needed to turn source code into a executable program. Linux users should, again, either have it installed already or find it in the package manager of their distribution (e.g. ''sudo aptitude install cmake'' on debian). Mac and Windows users can find it at [[http://www.cmake.org/download/]]

**C(++) compiler.** This is the program that actually translates the source code into a runnable program. There are a number of options for choosing the compiler, but we recommend the [Gnu Compiler Collection (GCC)](https://gcc.gnu.org/) which is freely available for all platforms. Linux users will almost certainly have it installed already (if not, most distributions include a sort of essential development package containing compilers and all necessary other tools. For Ubuntu or Debian, this can be installed using `sudo apt-get install build-essential`), mac users can install apple's XCode command line tools package to obtain it, along with git (see above) and a number of other useful tools. 

### NiftyReg ###
Used to perform the actual image registration and transformation of the segmentation from the atlas onto the individual datasets. NiftyReg's homepage is at (http://cmictig.cs.ucl.ac.uk/wiki/index.php/NiftyReg). It can be downloaded with the command
```bash 
git clone git://git.code.sf.net/p/niftyreg/git niftyreg-git
```
which will download NiftyReg into a subfolder called niftyreg-git. To compile, first change into that folder:
```bash 
cd niftyreg-git
```
The exact version used in the publication, is the following: 83d8d1 (commit 83d8d1182ed4c227ce4764f1fdab3b1797eecd8d on the master branch) This version is also provided in binary form in this package, but can be specifically used after the above steps by executing
```bash 
git checkout 83d8d1182ed4c227ce4764f1fdab3b1797eecd8d
```
Next, you will need to make a new folder that will be used to build the program, change into it and start the configuration progress:
```bash 
mkdir build
cd build
cmake ../
```
After a successful run, the cmake command will finish with a line similar to "-- Build files have been written to: /home/myusername/niftyreg-git/build" (the path at the end will vary depending on the system). Now it is time to build the actual software: run
```bash 
make
```
This can take a few minutes depending on the speed of the computer. It will put the finished NiftyReg tools into the reg-apps subdirectory. If a global installation is needed (requires adminstrator rights), run
```bash 
sudo make install
```
and enter your password when prompted.
After building the binaries, they can also used by the aMAP graphical interface. The "Backend Settings" contains fields that allow to enter the full path to the NiftyReg binaries. If the binaries are installed globally, it is enough to provide just the name of the program (as it would be typed into a command line, e.g. ''reg_aladin'')

# Validation Pipeline
The pipeline and manual segmentation data with which aMAP has been validated is [available here](https://github.com/SainsburyWellcomeCentre/aMAP_Validation/wiki)