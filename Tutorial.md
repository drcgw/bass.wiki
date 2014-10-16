Follow the steps in order to analyze your data. 

1. Open ipython notebook: 

	a. Open a terminal window.

	b. Type `ipython notebook` then press `Enter`

	c. the notebook should launch automatically in a web browser window. make sure that the window is not internet explorer (chrome is ideal). if the page doesn’t load, look for the line in the terminal window that reads: `The IPython Notebook is running at: http://###.#.#.#:8888/‘`. You can copy and paste the address into the address bar of your web browser.

	d. do not launch from Canopy! 

	e. Navigate through your folder tree to where you have saved the SWAN.ipynb file. Click on it to open it.

2. To run code blocks, click on the block then press the play button at the top of the page OR hit `Shift + Enter`. Blocks of code are identified here by the header above them. There are also helpful boxes that contain instructions imbedded in the notebook.

3. Initalize
	
	a. Run this block of code. It only needs to be run once at the beginning of each session.

4. Begin User Input

	a. Run this block of code.

	b. Enter the full file path for the location of the data. This should start with a `/` and end with `.txt`

	c. Enter the full file path for the root folder of where all of your files will be saved. This should start with a `/`, but NOT end with one.

	d. Enter the Sample Name. This will be used to create a new folder (if one does not exist) where all of the outputs will be saved. All output files will also contain this handle as part of their file name.

	e. Enter the sampling rate in seconds/frame. Ex: 4k is 0.00025, 5k is 0.0002. if your data looks misaligned later (after peak detection), this number may be incorrect.

	f. When the data is loaded, the notebook will print `Sample SAMPLE_NAME is ###.## seconds long`

5. Graph Data

	a. Run this block of code. This will launch a pop-up window with a plot of your raw data. You can save this plot by clicking on the save icon. You can also pan and zoom.

6. Transform and Shift Data

	a. Run this block of code. You will be prompted to Enter values for different transformation and filtering settings. Choose which of these is right for your dataset. 

	b. Linear Fit. Enter `True` or `False` to use this function.

		i. If you data has a gradual, linear slope, use this to flatten your data. Ex) photobleaching from fluorescence microscopy.
		ii. **SAMPLE PICTURE**

	c. Butterworth BandPass Filter. Enter values for the lowcut, highcut, and polynomial order seperated by commas. if you don't want to use this filter, enter `none`

		i. If you data has a consistent noise use this to filter your data. Ex) **EXAMPLE**.
		ii. **SAMPLE PICTURE**

