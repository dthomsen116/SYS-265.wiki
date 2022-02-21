# Lab Git and SSH


## Common Responses

This lab was working with Git and Cloning, Pushing, and Pulling, a Git Repo. It then also uses the Git to pass a key to allow passwordless SSHing.

## Notes
* Install Git on Docker01
* Use Git to clone the Repo
* Create a PAT in Github to authenticate for Git
* Now actually Clone the Repo
* On MGMT01, Download GitBash
   * This is basically a linux shell used on Windows to run Git commands
* Add Files on Windows, Pull them on Ubuntu
* Generate a key pair on Web01
* Copy this public key to the Repo
* Pull the Repo
* Create a new user and give it the key and permissions to SSH without a password
   * Script Syntax 
`` #secure-ssh.sh
#author dthomsen116


#creates a new user using $1 parameter
sudo adduser $1
sudo mkdir /home/$1/.ssh

#adds a public key from a local repo or curled from the remote repo
sudo cp /home/david/Git_SSH/linux/public-keys/id_rsa.pub /home/$1/.ssh/authorized_keys
sudo chmod 700 /home/$1/.ssh
sudo chmod 600 /home/$1/.ssh/authorized_keys
sudo chown -R $1:$1 /home/$1/.ssh

#removes roots ability to ssh in on Centos
#sudo sed -i "s/PermitRootLogin yes/PermitRootLogin no" /etc/ssh/sshd_config
#sudo systemctl restart ssh sshd ``
   





## Important Key Words/Commands:

* [Docker Commands](https://towardsdatascience.com/12-essential-docker-commands-you-should-know-c2d5a7751bb5)

## Problems and Solutions

As always, Syntax was a big problem and caused my config file to not work properly for a few hours. The solution (as much as I hate to admit) was literally to just copy and paste it from the example that was given.

Another issue was working around the differences between Ubuntu and Centos. While these are very similar OSes, there are very slight differences (yum->apt) that had thrown me off. Overall though I enjoyed working with a new Machine and New OS.
