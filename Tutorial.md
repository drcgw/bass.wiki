##Requirements

Enthought distribution of Canopy installed : https://www.enthought.com/products/canopy/

**or** 

python with scipy, numpy, time, matplotlib, pandas, and datetime modules. 

##Optional modules

pyEEG: http://pyeeg.sourceforge.net/

gHRV: http://milegroup.github.io/ghrv/index.html

##Assumptions

This notebook assumes that your data is a text file (.txt) with two columns of data that are tab separated. It cannot currently handle other file types. 

__advanced option__To change the delimiter, you can search for the line of code 
`time, data = np.loadtxt(load_path, delimiter="\t", usecols=(0,1),  unpack=True)`
and change your delimiter to one of your choosing.

This notebook assumes that the units for time are in seconds and that the first 0.1 seconds of data are 'clean' baseline data. 

this notebook assumes that there are NO artifacts (that all events are real and subject to detection). If there are events, then you will need to clip your data in another program and run each clip separately.

You want to name all of your files with the 'Sample Name' in the file name, in a folder called 'Sample Name'. This is not currently customizable.

# Protocol

follow the steps in order to analyze your data. 

1. Open ipython notebook: 

	a. Open a terminal window.

	b. Type `ipython notebook` then press `Enter`

	c. the notebook should launch automatically in a web browser window. make sure that the window is not internet explorer (chrome is ideal). if the page doesn’t load, look for the line in the terminal window that reads: `The IPython Notebook is running at: http://###.#.#.#:8888/‘`. You can copy and paste the address into the address bar of your web browser.

	d. do not launch from Canopy! 

	e. Navigate through your folder tree to where you have saved the SWAN.ipynb file. Click on it to open it.