### Installing the Server

`sudo apt install samba smbclient cifs-utils`

Once these are installed, you must edit the smb.conf file to match your environment.

`sudo vi /etc/samba/smb.conf`

You'll want to change the Workgroup and Interface settings to suit your environment.
![image](https://user-images.githubusercontent.com/55063643/182643537-29db5db8-a74e-410f-87c9-130ea3f17aba.png)

### Creating directories for Samba

Create some sample directories

`sudo mkdir /sambatest/public`

`sudo mkdir /sambatest/public`

Now, edit the Samba directory and set the permissions and configs for these directories to be used by Samba

`sudo vi /etc/samba/smb.conf`

![image](https://user-images.githubusercontent.com/55063643/182644004-4cdec976-eceb-4551-95f8-45b35b008a54.png)

### Create Samba Share User and Groups

This share will be used for accessing the private share. You may adjust this for your own network.

`sudo groupadd smbsharename`

Add the permissions for the group

`sudo chgrp -R smbsharename /sambatest/private/`

`sudo chgrp -R smbsharename /sambatest/public`

Change directories permissions 

`sudo chmod 2770 /sambatest/private/`

`sudo chmod 2775 /sambatest/public`

### Create a no login user for accessing the share

Create the user
`sudo useradd -M -s /sbin/nologin sambausername`

Add to group
`sudo usermod -aG smbshare sambausername`

Create a password

`sudo smbpasswd -a sambausername`

Enable the account
`sudo smbpasswd -e sambausername`

### Verify your configuration 

`sudo testparm`