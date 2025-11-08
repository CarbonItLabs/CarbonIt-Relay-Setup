# Tutorial :
# Step 1. Pre-Requisite Installs :

1.1. Setup a device with Ubuntu server LTS on it.

1.2. During the setup, You could (optional) name the Relay as 'carbonit_relay' or 'carbonitrelay'.

1.3. After Setup, run 
```
sudo apt update && sudo apt upgrade
```

# step 2. Installing Dependencies :

## 2.1. Python

   Import deadsnakes repository for new python versions (as of Nov 2025)
   ```
   sudo add-apt-repository ppa:deadsnakes/ppa
   ```
   ```
   sudo apt update
   ```
   ```
   sudo apt install python3.13 pip3 nano 
   ```
   Add your desired version after python<'version'>.
   Format: pythonX.Y where X is the generation and Y is the update. 
   (ex: python3.13, Where 3 is the generation and .13 is the update version)

   Verify python installation :
   ```
   python3 --version
   ```
## 2.2. Tor

   The networking capabilities of Tor is used, Credits in CREDITS.md

   Install Tor :
   ```
   sudo apt install tor
   ```
   Verify the installation :
   ```
   sudo systemctl status tor
   ```
   If it shows this, Tor is active. 

   ![Tor Status](./images/image-1.png)

## 2.3. aiohttp-socks :
   This is a python module with SOCKS connectivity features.

   Install aiohttp-socks :
   ```
   pip3 install aiohttp-socks
   ```
   If that doesn't work, try
   ```
   sudo apt install python3-aiohttp-socks
   ```

## 2.4. Git :
   If you're coming from README.md of this repo, skip this step.

   Git is a version control tool. Use it to copy the CarbonIt repo.

   To Install :
   ```
   sudo apt install git
   ```
   To Verify :
   ```
   git --version
   ```
   To clone the repository :
   ```
   git clone https://github.com/CarbonItLabs/CarbonIt-Relay-Setup.git
   ```
## 2.5. Testing software :
   To test the relay connection, several tools will be used. Run this command.
   ```
   sudo apt install torsocks
   ```
   Normally, torsocks resolves DNS resolution through tor, if you face any issues, (Your relay can't be tested properly.) edit the .conf files by running :
   ```
   sudo nano /etc/tor/torsocks.conf
   ```
   In this file :

   Uncomment the line that says 'AllowInBound 1'

   Comment the line that says 'OnionAddrRange'

   The final file should look like this

   ![Final torsocks file](./images/image-2.png)

## 2.6. curl
   Verify if curl came with your installation :
   ```
   curl --version
   ```
   If it says 'curl: command not found'

   Run :
   ```
   sudo apt install curl
   ```
   Then rerun the 'Verify' step.

# Important : Use ssh
To check, Run :
```
sudo systemctl status ssh
```
If it says Inactive / Dead, run :
```
sudo systemctl enable ssh && sudo systemctl start ssh
```
## Uses of ssh (Skip if you know)
ssh allows users to connect their pcs over LAN. It can be helpful for diagnosing errors.
after enabling ssh, connect it (command given below) on a device with a GUI terminal for ease of access & copy paste capabilities.

## Connecting via ssh :
Run on a device with a GUI terminal. Exclude the /24 at the end.
That /24 is the subnet mask which isn't needed / can be safely ignored.
```
ssh <user name>@<device ip>
```
Example : 'ssh username@192.168.0.150'

Your username will be the sudo profile you use now, check ip by running 
```
ip addr show
```
(Usually on Number 2), and note the ip under enp0s3. Ignore the ones that say something like 'lo'.
The ip format should be someting like 192.168.x.xx/24, Note that ip.
![ip command output](./images/image-2.png)
In my case, username is carbonit_relay and ip is 192.168.1.xx

## Step 3. Tor setup