# General  
* Steps I did on the Raspberry pi for this project
* Used Raspberry pi 5 with 4gb ram
* 30 gb micro ssd

## Setup
1. Device:
    - Raspberry Pi 5
2. OS 
    * Press **Raspberry Pi OS (other)**
    * Choose **Lite(64-bit)**
    * For no Desktop environment
3. Chose storage device
4. Configure extra customization
    * Hostname
    * Localisation
    * Credentials
    * Wi-Fi
    * SSH for headless connection
5. Press **Write**
    * It will automatically eject when finnished
6. Start the Raspberry pi
    * Insert the micro ssd into the pi
    * Plug in the pi with a power adapter 
    * Wait a few minutes

## Connection
1. Get the pi ip
    ``` bash
    # Using arp from net-tools
    arp - a | grep HOSTNAME
    ```
    ``` bash
    # On Linux
    arp -a | grep HOSTNAME
    ```
2. SSH into it
    ``` bash
    # Using ip
    ssh USERNAME@IP_ADDRESS
    ```
    ``` bash
    # Using hostname
    ssh USERNAME@HOSTNAME
    ```
3. Check for updates and do them
    ``` bash
    # Check for updates
    sudo apt update
    ```
    ``` bash
    # Do the updates
    sudo apt upgrade
    ```





