In this lab we configured an operating system called CentOS and connected it to our .local domain

pwd: shows the directory you are in
history -c: clears the bash history
ls: lists all of the directories and files under the current one
man: shows the manual for the program after the command
cd ~: brings you to the home directory
mkdir: makes a directory
sudo: elevates the user to a "super user" basically admin
groups: shows what groups the user belongs to
ssh+username: starts a ssh session, command line remote access

For a while I could not ping from the workstation to the linux machine, to correct this I deleted the a record from ad01 and recreated it, this solved the issue