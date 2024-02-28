# Git Linux SSH Script
## Introduction

***

In this lab, we set up and used Git, GitHub, and SSH. Outlined here are the steps to install Git on both Linux and Windows, generate personal access tokens on GitHub's developer settings, and use Git commands. We also cloned GitHub repositories, pulled repositories on different computers and lastly created a script to allow for a passwordless SSH login.

## Setting Up Git

***

## Installing Git
Ubuntu - `apt install git`

Centos7 - `yum install git`

Windows - [here](https://git-scm.com/download/win)

### GitHub Configuration

***

## Generating Personal Access Tokens
Go [here](https://github.com/settings/tokens) OR navigate yourself to `github.com` > `Account Settings` > `Developer Settings` > `Personal Access Tokens` > `Tokens (classic)`. Do not create a fine grained token that is not what we want.

**Generate a token and DO NOT LOSE IT !! (very important)**

I gave mine all of the available permissions due to not knowing what would be needed for this lab

This will be used as your password when you run the command git push and are prompted to login, **NOT** your usual github password, using your normal password will never work.

Copy it then when puttied in right click once when prompted it will appear as if nothing has happened, then hit enter this usually works.

***


### Git Essentials
## Basic Git Commands
`git add .` - adds what you have currently into what WILL be committed then pushed to github

`git config user.email` - add your github email here

`git config user.name` - add your github username here. For me that was Benjamin-Coombe

`git commit -m "input message here"` - commits what you added to github with a message, basically gets it ready to be pushed onto official github

`git push` - You will be prompted to login here. Use the generated token from previous steps. This finalizes the git commit command.

`git clone https://github.com/YourRepoHere/` - clones a github repository to your computer. This creates a local git directory that is used to push and pull from your remote repository

`git pull` pulls any new edits to the repository that you have cloned

## SSH

***

## Generating RSA Key Pair
`ssh-keygen -t rsa -C "sys265"`

Do not give it a password

### creating passwordless user
Copy my [secure-ssh.sh](https://github.com/Benjamin-Coombe/Tech-Journal/blob/main/SYS265/linux/centos7/secure-ssh.sh) bash script
you run this by typing `sudo bash secure-ssh.sh`