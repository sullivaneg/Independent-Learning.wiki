# Objective
Set up a Jellyfin media server on an ubuntu server (on an old laptop with very little storage) and use rclone to connect mega cloud storage for storage.

*** 
# Configure my laptop to not shut off when it gets closed
1. `sudo nano /etc/systemd/logind.conf`
2. Change and uncomment the following lines: 
    ```      
    HandleLidSwitch=ignore      
    HandleLidSwitchDocked=ignore       
    LidSwitchIgnoreInhibited=no      
    ```    
3. `sudo systemctl restart systemd-logind`

# Install Jellyfin
1. `curl https://repo.jellyfin.org/install-debuntu.sh | sudo bash`
2. Navigate to https//localhost:8096

# rClone
I don't have a ton of storage on this laptop but I have an old cloud account with storage thats encrypted, I'm going to see if I can use rclone and Mega to use cloud storage for Jellyfin.

1. Install rClone -> `