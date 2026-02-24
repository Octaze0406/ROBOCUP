## From the MINIPC :

### ssh into NUC first
ssh host@1p

### instal Tiger vnc 

sudo apt update
sudo apt install tigervnc-standalone-server tigervnc-common

### Set a VNC Password on the NUC

vncpasswd
{It will ask for a password (max 8 chars), then an optional view-only password. Just say n to view-only.}


### Step 3 — Start the VNC Server on the NUC

vncserver :1 -localhost no

vncserver -list
```
You should see something like:

TigerVNC server sessions:
X DISPLAY #    RFB PORT #    PROCESS ID
:1             5901          XXXX
```
### Install a VNC Viewer on Your Laptop

On your laptop: 
sudo apt install remmina remmina-plugin-vnc

### Connect From Your Laptop

vncviewer 192.168.1.113:5901
Open Remmina
Click + to add new connection
Protocol: VNC
Server: 192.168.1.113:5901
Password: (the one you set in Step 2)
Click Connect

