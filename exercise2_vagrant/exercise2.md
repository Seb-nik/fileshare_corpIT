Install vagrant itself and vscode to more easily write code for my VMs and spin them up easily.

Make sure to use a vagrant box (Vm settings) for windows for my vm's.

Disable sharing folder between vm and host.

Create 3 vms with provider VirtualBox and name them nfs-server, nfs-client1 and nfs-client2. Also making sure that all of these are on the same private network with different local IP addresses.

Adding .vagrant to .gitignore so that sensitive data wont be automatically uploaded to github.

Spin up the vm's. Successfully ssh in to all of them and they are also able to ping one another.
