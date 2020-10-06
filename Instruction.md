#  Instruction
## Getting Started with Robotics

### Deployment of the Naos
#### Setup 
Before we can compile the Noas it's important so set them up first. <br>
Use the following in your root dictionary.This command will build the code for the Naos V6.

``./scripts/midas setup nao6`` 

#### Upload / Compile
In order to upload use the the following command. This command will execute the code after <br> uploading into the Nao with the IP 192.0.0.1 and the buildtype develop.

``./scripts/midas upload -e develop nao6 192.0.0.1``

### Simrobot
#### Run the Simrobot Setup
First off all we need to setup Simrobot. Execute the followings in your root directory.

``./scripts/midas setup simrobot``

#### Compile Simrobot
This command will build Simrobot
``./tools/SimRobot/build_simrobot``







