NotCPUCores uses Windows' own tools to tell it how to give CPU cores, disk usage priority, and other tasks to a game or application, compared to how it handles them by default. Most of what NotCPUCores does can be done through Task Manager in Windows itself. However, with the average user having a couple hundred processes and anywhere from 1 to 64 threads processes can be assigned to, the time it takes to adjust this can easily reach several minutes for the small gains this method provides. It should be noted that just like Task Manager, NotCPUCores does not reduce CPU usage, simply helps you re-arrange it to better suit your needs. NotCPUCores is made to take the hassle out of doing this all this manually compared to built-in Windows tools, however.

***

## Where does the increase in FPS, quicker loading, more stability, etc come from?

By taking it away from other processes on your system. For every second that your CPU isn't causing your game to lag it's causing something else, somewhere on your system, to lag. For every second your file loads faster, something on your system had to wait to be able to access it's own files. Sometimes it's visable, especially if the resources were adjusted improperly, most of the time it isn't.

***

### Is it possible to get the benefits of NotCPUCores WITHOUT installing it?

**ABSOLUTELY!** Manually do what NotCPUCores does using the "Details" tab of Windows Task Manager:

1. Find all the processes of the game or application you want to ensure gets the maximum resources
2. For each process, use "Change Priority" to change it's priority to something higher, be careful with Realtime!
3. For each process, use "Change Affinity" to change what cores you want it to run on, leave some for other processes though!
4. Find all the processes that aren't the game or application you want
5. For each process, use "Change Affinity" to change them to cores you left for other processes in step 3
6. Every so often follow steps 1-5 again to ensure new processes don't touch the system resources you gave to your game or application

Additionally using the "Services" tab of Windows Task Manager:

1. Find Services that you won't be using during gameplay such as the Print Spooler (used for printing) and stop them.

Additionally, using the "Power Options" in Control Panel 

1. Change your Power Plan to "High Performance"