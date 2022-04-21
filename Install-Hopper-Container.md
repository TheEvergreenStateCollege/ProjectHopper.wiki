This document is a guide for installing the [Hopper container](https://github.com/TheEvergreenStateCollege/ProjectHopper/wiki/Hopper-Container) 

***

# Pre-installation
* It is recommended to have at least 16gb free on your main drive before downloading Hopper
## Prerequisites for Windows
* Virtualization must be enabled for Docker Desktop
    * Check if it's enabled in the task manager under the performance tab
    * If virtualization is not set to enabled it will have to be enabled in your BIOS
* Windows requires WSL2 to run Linux container
    * Installation and instructions can be found [here](https://docs.microsoft.com/en-us/windows/wsl/install)
 
***
# Install Docker Desktop
Docker desktop is required to use the Hopper container. instructions are provided on the [Docker website](https://docs.docker.com/desktop/)
Docker desktop can take a little while to install and a reboot will be necessary to complete installation
## Download Hopper container
The hopper container is downloaded through a terminal (or command prompt)
`docker pull sethlei/hopper_ssh`
# Building the container
After installing, head back over to Docker desktop and click “Images” on the left side panel

![unnamed (3)](https://user-images.githubusercontent.com/7241703/164560546-f48fbe97-7657-43e0-9138-04192609e7aa.png)

There should now be an image named “sethlei/hopper_ssh”
Hover over the container image and click “run” on the right

![unnamed (2)](https://user-images.githubusercontent.com/7241703/164560640-e6e50a94-ea20-40e5-ae74-e6ba39e6b5a3.png)

A window like this should pop up 

![unnamed (1)](https://user-images.githubusercontent.com/7241703/164560713-5da79ddb-ab00-489b-a016-0bbb8497b01f.png)

ignore this message and click run

After running, Docker will redirect to “Containers / Apps” 

![unnamed](https://user-images.githubusercontent.com/7241703/164560755-7f7e370e-3019-43c8-a7a6-7fdb1e027532.png)

Notice the container is now running

To interact with the container, click the “>_” symbol on the right
To look at a list of installed software enter the command: 
 	`apt list --installed`

Once finished using the container be sure to close the terminal and click the square stop button. Docker will continue to run in the background until stopped


 