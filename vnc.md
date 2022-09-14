Use x11vnc for Kali (it just works)

## Install
`$ sudo apt-get install x11vnc`

## Start
1. get the ip address of the server
1. ssh in to the server
1. start the server using: `$ x11vnc`
    1. It will tell you the port (e.g., 5900) to connect with
    1. Console stays running in the foreground

## Connect
1. Use the ip address and port with your VNC client of choice (RealVNC works well)

## Terminate
1. kill the x11vnc that is running in the foreground
1. exit out of the ssh session