# Big Picture

End Goal: Side channel keylogger - Create a mobile web app that takes phone accelerometer data and outputs a best guess for which keystroke an accelerometer event corresponds to. 

### Possible Guess Behaviors:
- digraphs
- english words
- build a history to "rebuild" the keyboard in the model (would be sensitive to phone movement)

# Development Steps

## Environment Setup 2025-06-29
- github setup
    - keypairs push/pull
    - 2 factor authentication
    - pages
    - test builds and local testing (local network website for testing)
- IDE setup
    - LSP
    - key pushes
## Building the Web App 2025-07-13
 - framework for rust web applications (all computation will be client side)
    - yew framework?
    - web assembly
 - hello world example
 - show realtime sensor data on webpage
 - save sensor data in some local file format/scheme
## Collecting Data
- dependent on what ml/statistics approach we're choosing [Arima & Sarima modeling explanation](https://people.stat.sc.edu/gregorkb/STAT_720_sp_2019/STAT_720_sp_2019_Lec_09.pdf) [My School Deep Learning Class](https://cse.sc.edu/~foresta/csce790.html)
- collect typing sample with full size keyboard [Stackover flow example of spell checker work](https://stackoverflow.com/questions/346757/how-do-spell-checkers-work)
- do we need multiple samples from different distances/angles? [Multivariable Time Series](https://people.stat.sc.edu/gregorkb/STAT_720_sp_2019/STAT_720_sp_2019_Lec_10.pdf)
- central location of data
## Model Creation
- find and pick ml/statistics approach
- Implement corresponding implementation
- do we need to differentiate between key press and key release?
- Train model
## Simulation Testing
- record test sample and feed it into the model
- decide on some target accuracy
- is there some self-correcting algorithm we can implement with longer
## Conclusion
- Put trained model into webpage
- pipeline sensor to model
- get model to read and output in realtime
- print predictions to webpage
    - correct previous low-confidence predictions?
## Next Steps
- Generalize model for non-english keyboards?
- guess desktop state from meta key presses
- mouse movements?
- change guess based on key combinations (lowercase a vs uppercase A)
- build a synthetic dataset (text file -> synthetic sensor data)
