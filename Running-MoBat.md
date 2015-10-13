In order to run an application using the tracking input obtained from a MoBat-Server three steps have to be considered:

1. Starting the provided MoBat-Server with an appropriate config-file
2. Starting your own application that receives the input from MoBat
3. Playing a suitable frequency with your own smartphone

In the following, some comments are made regarding the **server** and the **client application** as well as the **sound emitting smartphone app**, which might come in handy in using MoBat the first time.

# 1. Starting the MoBat-Server
After checking out the repository, the project inside of the "mobat" folder should be built by using CMake for the platform of your choice. After the compilation, the build folder contains a **mobat_localizer** binary file. Starting this together with the **default_server.conf** file will run the server with default settings, that have to be adjusted slightly for your own setup and particular use-case. Read more about the parameters on the server parameter page of this wiki. 

After running the server, it sends out one UDP package per position containing 
**{frequency: uint32_t, x_pos: float, y_pos: float, timestamp: uint32_t}**.
The timestamp is a logical, relative timestamp, which is incremented for each computational frame on the server, in which at least one position could be determined.

Note, that for N recognized frequencies per frame, N separate packets are sent.

***

# 2. Starting your own application
Since you probably want to start your own application that only depends on the

