## Converting .tif to .nii using Matlab ##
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