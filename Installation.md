# Installation on Linux

The following instructions were tested on the distribution debian buster, and should work on most apt-based linux distributions.

## Dependencies
The following packages are needed:
> sudo apt-get install scons libblitz-dev gfortran gcc g++ swig libnetcdff-dev python-dev python-matplotlib

## Get the source code
A clone of the github repository can be obtained through HTTPS or SSH. If needed, install git on your computer.
> sudo apt-get install git gitk
>
> git clone https://github.com/sshaerosol/ssh-aerosol.git ~/ssh-aerosol

## Compilation
Go to the aforementioned directory, clean the build folders and compile the code
> cd ~/ssh-aerosol
>
> ./clean
>
> ./compile

## Done!
Installation is completed. At this stage, one can run the existing cases. For instance, to run the coagulation case:
> ./ssh-aerosol INIT/namelist_coag.ssh

# Installation on Windows 10

1. Use the start menu to launch the Microsoft Store application.
2. Search for Ubuntu and select the first result, ‘Ubuntu', published by Canonical Group Limited.
3. Click on the Install button.
4. Launch the installed program and complete the installation (username, password)
5. Follow the instructions to install SSH-aerosol on Linux