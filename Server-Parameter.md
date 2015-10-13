The MoBat server is configurable on certain levels. Not only the position of the microphones, and therefore the tracking space is specified in the server-configuration file, but also parameters influencing the filtering and analyzation of incoming sound signals.

In the following, the different parameters specified in **the default_server.conf** are explained shortly.
The brackets behind the value indicate the possible values for each of the parameter, such that 

* **is_active**[ {0|1} ]

means, that _is_active_ is a boolean variable, which you are supposed to assign the variables 0 or 1,
whereas

* **vis_height**[ _float_ ]

indicates a variable you are supposed to assign a float value.

# Signal Visualization
Parameters of this section help a user to get a visual feedback of the different preprocessing parameters chosen currently and the resulting signal per channel and frequency.

## Parameters
* **show_signalvis**[ {0|1} ]: disables/enables the signal visualization of the server, respectively
* **svis_slot_width**[ _uint_ ]: width in pixels per frequency entry
* **svis_channel_height**[ _uint_ ]: width in pixels per audio channel

### Further Comments
Enabling the signal visualization therefore will open a window of 

(_#frequency_entries * svis_slot_width_; 
_#channels * svis_channel_height_) pixels


# Verbosity
Parameters of this section toggle additional information which will be printed on the terminal

## Parameters
* **show_times**[ {0|1} ]: enables timing of certain code parts for coarse profiling
* **make_server_verbose**[ {0|1} ]: prints all UDP packages before sending them out

# UDP related
These parameters specify the connection, which will be established by the server.

## Parameters
* **receiver_addr_p0** [ _uint8_ ] : -
* **receiver_addr_p1** [ _uint8_ ] : -
* **receiver_addr_p2** [ _uint8_ ] : -
* **receiver_addr_p3** [ _uint8_ ] : -
* **receiver_port** [ _uint16_ ] : -
* **sender_port** [ _uint16_ ] : -