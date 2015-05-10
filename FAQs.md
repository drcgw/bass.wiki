## Can I run more than block at once?

Yes.

## How do I stop a block from running?

Press the stop button at the top. Check out the IPython Notebook Documentation for more information on how to use notebooks in general. Those guys are awesome and have lots of handy instuctions:
http://ipython.org/videos.html

## Do I have to set the transformation settings every time?

No! You can now load from a previous BASS settings file. You're welcome.  

## How do I pick the right settings for my data set?

There isn't an easy answer to that. You will have to play a bit with them to see which ones you need. Your data might have some historical or research precedent that suggests a particular way to preprocess. Maybe your PI knows. Know that the goal of the transformations is to make the event you want to detect clearer than the background. 

## How do I clip out artifacts in my recordings?

You have some weird artifacts in your data that you don't want to analyze. That's a bummer. BASS doesn't have the ability to clip out artifacts at the moment. If they are distinct from events, you can use any of the peak or burst filters to exclude them based on measurement (such as duration or amplitude). You will need to cut the data yourself in another piece of software and load each segment into BASS. This is another future feature that I will write later (hopefully).

##Something happened and there's an error message/no graphs work/general weirdness!

Try clearing the outputs of all cells and re-running the initialization block before starting over. To do this from the drop-down menu: `Cell` > `All Output` > `Clear`

If that doesn't work. Kill the kernel and relaunch.

If that doesn't work, there may be a problem with your python packages or some Windows incompatibilities. It may also be an actual bug. Please send me a screenshot of your error message. 

#HELP?! I'm stuck and NONE of the tutorials, FAQs, or videos answered my question.

Email me: aedobyns@gmail.com. I'm sort of nice. And feedback is important. 

##Help Fund Us!

Like our work? Help by donating.

[Use PayPal, ID: drcgw@yahoo.com](https://www.paypal.com/us/webapps/mpp/send-money-online)