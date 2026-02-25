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

# rClone
I don't have a ton of storage on this laptop but I have an old cloud account with storage thats encrypted, I'm going to see if I can use rclone and Mega to use cloud storage for Jellyfin.

1. Install rClone -> `sudo -v ; curl https://rclone.org/install.sh | sudo bash`
2. Enter the configuration menu -> `rclone config`
  * `n` -> new remote
  * name -> `mega`
  * Storage type -> `mega`
  * Enter my user email for mega
  * Enter `y` to type my own password -> Enter my user password for mega
  * Leave advanced config -> `n`
  * Save -> `y`  and quit -> `q`
3. Create mount directory     
  ```    
  sudo mkdir -p /mnt/media    
  sudo chown $USER:$USER /mnt/media     
  ```    
4. Mount Mega
  ```     
  rclone mount mega: /mnt/media \     
  --vfs-cache-mode writes \     
  --dir-cache-time 10m \      
  --daemon     
  ```      
5. Check -> `ls /mnt/media` -> SUCCESS!
6. Auto-Start on Boot
  * `sudo nano /etc/systemd/system/rclone-mega.service`
  * Add this   
    ```     
    [Unit]    
    Description=Rclone MEGA Mount    
    After=network-online.target    
        
    [Service]
    Type=simple    
    User=<HOST username>
    ExecStart=/usr/bin/rclone mount mega: /mnt/media \     
      --vfs-cache-mode writes \    
      --dir-cache-time 10m    
    Restart=on-failure    

    [Install]    
    WantedBy=multi-user.target    
    ```    
7. `sudo systemctl daemon-reload` (do this everytime you change the services file) -> `sudo systemctl enable rclone-mega` -> `sudo systemctl start rclone-mega` -> `sudo systemctl status rclone-mega` -> SUCCESS!

# Set up Jellyfin
1. Restart and enable Jellyfin (Restart not necessary, my VPN just turned on and I didn't notice on my other computer so I couldn't connect to the web interface) 
2. Navigate to `<server IP>:8096`
