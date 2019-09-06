# **CellProfiler: display segmentation outlines and data on images**

[CellProfiler](https://cellprofiler.org/) [1] includes modules to generate images displaying segmentation outlines and data over them, which is quite useful to inspect the segmentation output. 

**OverlayOutlines module**

This CellProfiler module displays the outlines of objects over an image. It is also possible to place the outlines on a blank image (with black background). This option may be more practical to check the outlines over a series of images (e.g., different channels of the same field-of-view). Displaying the outlines of nuclei and cells (see Figure 1) is an interesting option to visualize the objects over the raw data and check the accuracy of the segmentation.

![image](https://user-images.githubusercontent.com/39589980/64356761-b1eba300-d003-11e9-8070-46f2fd2267d9.png)

**Figure 1.** _OverlayOutlines_ module. Settings to display the outlines of the nuclei and the cells (FilteredNuc and FilteredCells objects in the pipeline, respectively) over a black background image (**left**). Example of output image (**right**).

**DisplayDataOnImage module**

![image](https://user-images.githubusercontent.com/39589980/64432557-1159b980-d0bd-11e9-88a7-4a0a572f9e9d.png)

**Figure 2.** _DisplayDataOnImage_ module. Settings to display the object number over the previously generated _Outlines_ image (**left**). Example of output image (**right**).

# **Fiji: merge outlines and raw data**

In order to visualize the output of the _OverlayOutlines_ and _DisplayDataOnImage_ modules over the raw data (e.g., DAPI channel), both images have to be merged. The _Merge_ootlines.ijm_ script was created to this aim. The macroinstruction is available as a downloadable Fiji plugin.

**Installation**

1. Start [ImageJ2](https://imagej.nih.gov/ij/?)/[Fiji](https://fiji.sc/) [2-4]
2. Start the ImageJ Updater [Help>Update...]
3. Click on _Manage update sites_
4. Click on _Add update site_ (see Figure 3)
5. A _New_ row is to be created at the bottom of the update sites list
6. Type **NeuroMol Lab** in the _Name_ column
7. Type **http://sites.imagej.net/Paucabar/** in the _URL_ column

![Snag_29e5797f](https://user-images.githubusercontent.com/39589980/58595799-27f8a500-8272-11e9-8c32-1c72b591c702.png)

**Figure 3.** _Manage update sites_ window. An update site is a web space used by the _ImageJ Updater_ which enables users to share their macros, scripts and plugins. By adding an update site the macros, scripts and plugins maintained there will be installed and updated just like core ImageJ plugins.

**Usage**

1. Start the _Merge outlines_ (Plugins>NeuroMol Lab>InCell Visualization>Merge outlines)
2. A dialog window is to pop-up
3. Browse the **directory** containing the original image dataset (raw data)
4. Browse the **directory** containing the outlines images (please note that the fields-of-view on both folders must be exactly the same for the macro to work)
5. Select a well
6. _OK_
7. A stack of the merged images will be dislayed (see Figure 4)

![B - 04](https://user-images.githubusercontent.com/39589980/64272692-2bba5880-cf40-11e9-8855-55e5ac120f8e.png)

**Figure 4.** Merge of a raw DAPI image with its corresponding outlines. The data displayed corresponds to the solidity of the nuclei, used as one of the measurements to filter cell-pairs and clumped cells. In the image, some cells have been filtered according to this and other measurements.

# **CellProfiler: filter objects**


# **References**
1. Carpenter AE, Jones TR, Lamprecht MR, Clarke C, Kang IH, Friman O, Guertin DA, Chang JH, Lindquist RA, Moffat J, Golland P, Sabatini DM (2006). [CellProfiler: image analysis software for identifying and quantifying cell phenotypes](https://genomebiology.biomedcentral.com/articles/10.1186/gb-2006-7-10-r100). Genome Biology. 7:R100.
2. Schneider CA, Rasband WS, Eliceiri KW (2012). [NIH Image to ImageJ: 25 years of image analysis](https://www.nature.com/articles/nmeth.2089). Nat Methods. 9(7): 671-675.
3. Rueden CT, Schindelin J, Hiner MC, DeZonia BE, Walter AE, Arena ET, Eliceiri KW (2017). [ImageJ2: ImageJ for the next generation of scientific image data](https://bmcbioinformatics.biomedcentral.com/articles/10.1186/s12859-017-1934-z). BMC Bioinformatics. doi: 10.1186/s12859-017-1934-z.
4. Schindelin J, Arganda-Carreras I, Frise E, Kaynig V, Longair M, Pietzsch T, Preibisch S, Rueden C, Saalfeld S, Schmid B, Tinevez JY, White DJ, Hartenstein V, Eliceiri K, Tomancak P, Cardona A.(2012). [Fiji: an open-source platform for biological-image analysis](https://www.nature.com/articles/nmeth.2019). Nat Methods. doi: 10.1038/nmeth.2019.