### Contents
### Docker installation guide for Windows 7,8 and 10(Home) users

[1.1 Change BIOS setting](https://github.com/osu-msban-ai/Deep-Learning-Course-Files/wiki/Docker-Installation#change-bios-setting)

[1.2 Download docker toolbox](https://github.com/osu-msban-ai/Deep-Learning-Course-Files/wiki/Docker-Installation#download-docker-toolbox)

[1.3 Create a few folders](https://github.com/osu-msban-ai/Deep-Learning-Course-Files/wiki/Docker-Installation#create-a-few-folders)

[1.4 Download Dockerfile](https://github.com/osu-msban-ai/Deep-Learning-Course-Files/wiki/Docker-Installation#download-dockerfile)

[1.5 Start docker and build image](https://github.com/osu-msban-ai/Deep-Learning-Course-Files/wiki/Docker-Installation#start-docker-and-build-image)

[1.6 Start jupyter notebook](https://github.com/osu-msban-ai/Deep-Learning-Course-Files/wiki/Docker-Installation#start-jupyter-notebook)

[1.7 View graphs in tensorboard](https://github.com/osu-msban-ai/Deep-Learning-Course-Files/wiki/Docker-Installation#view-graphs-in-tensorboard)


### Change BIOS setting
(this may not be necessary in most computers. You may go straight to the following sections and if something does not work, you might like to set the BIOS up as follows)
1. Find the process to change the BIOS set up of your PC. For example in Lenovo, keep pressing ‘shift’ and then ‘restart’ then choose ‘PC reset or advanced options’ and from ‘advanced options’ choose ‘UEFI bios’ setting from the menu
2. In BIOS set up, go to ‘configuration’ (with the arrow keys) and choose ‘Intel Virtual Technology’ and enable it
3. Save and exit

### Download Docker Toolbox
1. Go to [Docker Toolbox](https://docs.docker.com/toolbox/toolbox_install_windows/)
2. Download the Windows version
3. Follow instructions to install docker toolbox in your PC
4. Choose to have the ‘Docker Quick Start’ option shortcut installed in your desktop. (This is necessary as you will be using it to open a docker specific command terminal. Using normal command terminal will require some additional steps to access the Docker toolbox)

There are many youtube videos on this. One of them is [here](https://www.youtube.com/watch?v=S7NVloq0EBc)

### Create a few folders
1. Go to my PC, then C: drive.
2. Go to Program Files -> Docker Toolbox,
3. Create a folder called ‘mydocker’
4. Create a folder called ‘notebooks’ and within it 2 folders (a) nbs and (b) data

### Download Dockerfile
1. Download the Dockerfile from [here](https://github.com/osu-msban-ai/Deep-Learning-Course-Files)
2. Copy the file to C:/Program Files/Docker Toolbox/mydocker

### Start docker and build image
1. Double click ‘Docker Quick start’ from the desktop. **Wait until you can see the docker whale in your terminal window.**
2. At the $ prompt do the following:

   a. docker-machine rm default

   b. docker-machine create -d virtualbox --virtualbox-cpu-count=2 --virtualbox-memory=4096 --virtualbox-disk-size=50000 default _(Note:your machine should have at least 8GB RAM. In general set the virtualbox-memory flag to half of your machine's RAM. Less than 4GB in virtualbox-memory will make your models very very slow)_

   c. docker-machine stop

   d. exit

3. Double click ‘Docker Quick Start’ from desktop again
4. At the $ prompt do the following:

    a. docker-machine ip (this will give you the ip of the virtualbox in which the docker container is running. It will be 192.168.99.xxx, note down this ip)

    b. Type "cd mydocker" and hit enter, then type "docker build -t osu_dl_container:1.0 . " The dot at the end is important. It will take 15 to 20 minutes to build the docker image and wait till the "image successfully built" message comes in the terminal and the $ prompt returns

    c. If your “cd mydocker” command doesn’t work then figure out your present working directory using “pwd” and navigate to the “mydocker” folder accordingly.

**NOTE: If your terminal gets stuck at any point, click in the window and press "Enter". This will update the window/resume processes.**

### Start jupyter notebook
1. Continuing at the $ prompt

    a. docker run -ti --rm -p 8888:8888 -p 6006:6006 -v ~/notebooks:/notebooks --name mynotebooks osu_dl_container:1.0 /bin/bash

    b. The /notebooks# prompt will appear. At the prompt type:

        jupyter notebook --ip=0.0.0.0

    c. There will be a message ‘Copy/paste this URL into your browser when you connect for the first time, to login with a token: http://0.0.0.0:8888/?token=xxxxxx

    d. Copy the token

2. Go to your browser and open a new tab
3. Paste the token in the url address
4. Before hitting ‘enter’ change the ip address with the ip address of the docker machine i.e. 192.168.99.xxx instead of 0.0.0.0. Do not change anything else
5. Hit enter and the jupyter notebook should open
6. Download the test_notebook from [here](https://github.com/osu-msban-ai/Deep-Learning-Course-Files) into your mydocker/notebooks/nbs folder. Run the notebook cell by cell. If all works, then your installation is successful

### View graphs in tensorboard
1. Go to desktop and double click ‘Docker Quick start’ again. This will open another quick start terminal
2. At the $ prompt:
   
   a. docker ps (this will display the containers running. Copy the name of the container - usually the last item in the display)

   b. docker exec -ti _paste the copied name_ /bin/bash

   c. At the /notebooks# prompt:

        tensorboard --logdir=data/tf_tmp 

(after a minute or so it will say ‘Starting TensorBoard b'47' at http://0.0.0.0:6006’)

3. Go to the browser and open a new tab
4. In the url address type in the ip address of the docker instead of 0.0.0.0 i.e. 192.168.99.xxx:6006
5. Tensorboard will open in the browser
6. On the top nav bar of tensorboard items e.g ‘scalar’, ‘graph’ etc will appear. Click them and see what they are	
7. To stop your notebook, open a new terminal and type "docker stop <paste the copied name>"
8. You may then proceed to type exit twice to close your docker quickstart terminal.



