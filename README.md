## Exercise 0

Created a basic repo with a .gitignore that excludes everything VIM, .env and .vagrant, also adding the reflections.md to filled out later.

![description](https://github.com/Seb-nik/fileshare_corpIT/blob/main/assets/readme1.png)

## Exercise 1

Creating 3 new VM's (server and 2 clients) on the same local network making sure that they can all ping eachother. Also creating a new group called "staff" and add all vm's to that group.

Setup nfs and create a shared file on the server srv/nfs/share that is owned by the group "staff" and make sure that the other vm's can connect to it.

Lastly, mount the shared file in mnt/share and make sure that changes inside this folder from any device is shared by making/editing/deleting a few files on the machines.


![description](https://github.com/Seb-nik/fileshare_corpIT/blob/main/assets/readme2.png)


## Exercise 2

Install vagrant and setup 3 VM's using code in Vagrantfile.

Make sure that they are setup correctly using vagrant box for windows (due to my hostmachíne) and using provider VirtualBox.

Lastly make sure that there are 3 vms with different names, same local subnet and with different local IP addresses.

Successfully SSH in to all of them and have them ping eachother.

![description](https://github.com/Seb-nik/fileshare_corpIT/blob/main/assets/readme3.png)
