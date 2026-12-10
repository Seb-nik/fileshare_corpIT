Create a VM with 2gb ram, 1 core and 20gb and call it "Lab_server_nfs" (even if it is slightly overkill to have 3 machines like this, my pc can handle it).

Go through all the installations and make sure I can ssh in to the machine and install nfs-utils.

From there I clone this VM and name that lab_host1. 



Server

I disable UI based login seeing as the server is not gonna use that anyway. I create a file etc/exports which I add permission for host1 and also change the owner of said file from root to user.

I also enable the NFS server so that the VM so I will actually have shared storage.

After that I create folder srv/nfs/share, enable this file to be mounted and add nfs to my firewall.

Adding a group called staff and add the user to it (also doing this in the client), then I change ownership of srv/nfs/share to this new group "staff" and allow this group to read/write/execute in it.



Client

Mount the srv/nfs/share from the server to mnt/share and add it in fstab to make it permanent.



And finally:

Clone host 1, adding it in the export file on the server with the new IP and cross checking if everything works.
