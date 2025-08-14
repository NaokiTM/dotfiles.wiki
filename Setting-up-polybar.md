# Installing and setting up polybar for the first time: 

## Installation: 
1. * download polybar since its on most distros package lists. 
2. * Create a folder in config called polybar, and in it create polybar.ini and launch.sh
3. * REMEMBER TO CHANGE launch.sh PERMISSIONS TO ALLOW FOR EXECUTION (chmod +x ~/.config/polybar/launch.sh)
4. * Add polybar to i3 config file to load it with the x session (Add this: exec_always --no-startup-id $HOME/.config/polybar/launch.sh)
5. * Default config file can be found at /etc/polybar/config.ini