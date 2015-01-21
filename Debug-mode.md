Debug mode lets you run your code as normal, but pause execution at certain points so you can check out what's going on/awry.  

To pause your code, you set "breakpoints."  When Eclipse starts to execute the line of code at a break point, it pauses, and usually switches to debug view (if it doesn't, it's one of the perspectives you can open up in Eclipse). You set a break point by double-clicking in the far left column of the source code editing pane on the line where you want a break point.  It's blue.  You can also right click that region and select "toggle breakpoint."

A breakpoint looks like:
![breakpoint](https://github.com/GirlsOfSteelRobotics/GitPlaytime/blob/master/LearningGit/breakpoint.png)

 When execution is paused, you can look at all the variables that exist at that point and see what their values are.  This helps you learn more about exceptions.  You might also check variables in your own code and see if they are what you expect them to be at particular points.

Once it's paused, you can either hit "play" to keep running from there (and it'll do its thing, at least until it hits another breakpoint).  You can "step over", which means just execute this one line of code and stop at the next line to execute.  You can "step into", which means to enter the functions being called on a line.  You can "step return" which, if you're in a function you've stepped into, executes the function until it finishes and then stops again at the next line after the function has returned.

For example, the robot was failing to initialize with a really  (like the example we saw where the Robot failed to load and we didn't know why---by looking at the exception variable in more detail in debug mode, we saw that it corresponded to a problem with the channel setup).  