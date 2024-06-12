https://github.com/jscastonguay/py-serial-scope/blob/master/pySerialScope.py
* Uses PyQt for interface
* DG - Untested, but comes with note that there are performance issues

***

https://pypi.org/project/SerialScope/
* Uses pysimplegui for interface
* Only accepts inputs as single-byte uint8 (for speed!), so can do 2 channels at (presumably at 14400 Bytes/sec, so 7200 Hz on each channel)
* DG - This seems to work, but I haven't yet managed to get microbit to output data in the right 'single byte' format…

***

https://github.com/arnaudhe/python-scope/tree/master
* Uses pygame for interface
* Can read UDP or Serial
* Uses regexp to interpret the line? But still requires ';' as separator…?
* DG - I can't get this to work - I no longer have error messages, but also no graphs!

***

https://learn.sparkfun.com/tutorials/graph-sensor-data-with-python-and-matplotlib/introduction
* Describes how to use Matplotlib and 'animate' to do real-time plotting
* DG - looks like this can work, but unclear if it has appropriate interactivity/GUI features

***

https://github.com/dgallichan/matlab-serialScope
* So I've made something that kind-of works in MATLAB already
* Rather 'glitchy' in terms of missing data 
* Relies on having MATLAB!
