Day to Day helps:
How do I mount shared folders in Ubuntu using VMware tools?
Ans(https://askubuntu.com/questions/29284/how-do-i-mount-shared-folders-in-ubuntu-using-vmware-tools):
Virtual Machine settings
Folder sharing = Always Enabled
Make sure you have at least one Folder shared between the host and guest
On the Ubuntu Guest
check /mnt/hgfs that you can access your shared folder.

If you don't see your shared folders (automounted) inside /mnt/hgfs , run VMware configuration tools:

sudo vmware-config-tools.pl

update your fstab using the details below:

gksu gedit /etc/fstab

(I am using ubuntu desktop so use other text editor to enter the next line at the end of the file)

.host:/{shared-folder} /{path-to-mount-on} vmhgfs defaults,ttl=5,uid=1000,gid=1000   0 0

Restart your vm (You may need to restart few times or get error message saying unable to mount just skip the error and restart)

