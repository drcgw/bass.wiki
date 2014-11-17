Which settings to use for your transformation? There isn't an easy answer. Here are some settings that I have used in the past. This may be a good place for you to start.

Remember, the purpose of transforming your data is to make nice, smooth events so the algorithms have an easier time of detecting them. 

# ECG
This data was sampled at 4k frames/second.
      
       Linear Fit: none
       
       Butterworth Band Pass: none
       
       Absolute Value: True
       
       Savitsky-Golay: 251, 4


# XII
This is some patch clamp recording. This data was sampled at 5k frames/second.
      
       Linear Fit: True
       
       Butterworth Band Pass: 30, 1000, 5
       
       Absolute Value: True
       
       Savitsky-Golay: 701, 4