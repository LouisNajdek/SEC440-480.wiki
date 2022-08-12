### Package Installation

Install the following packages:

`sudo apt install -y gcc libpcre3-dev zlib1g-dev libluajit-5.1-dev libpcap-dev openssl libssl-dev libnghttp2-dev libdumbnet-dev bison flex libdnet autoconf libtool`

### Installing Snort from Source Code

Create directories for the snort source code installation
`mkdir ~/snort_src && cd ~/snort_src`

Install the tar ball available from the snort website for the snort daq package
`wget https://www.snort.org/downloads/snort/daq-2.0.7.tar.gz`

Extract
`tar -xvzf daq-2.0.7.tar.gz`

`cd daq-2.0.7`

This command will autoreconfigure the daq packages
`autoreconf -f -i`

Compile the program with make and install the program
`./configure && make && sudo make install`

`cd ~/snort_src`

Installing the right version of snort is important. Check the snort website to see the available download version.

https://www.snort.org/downloads

![image](https://user-images.githubusercontent.com/55063643/184321389-84637116-aac7-436c-80dc-5ef5260a8e86.png)

Here is the version we will be using for this demonstration
`wget https://www.snort.org/downloads/snort/snort-2.9.20.tar.gz`

Extract
`tar -xvzf snort-2.9.20.tar.gz`

`cd snort-2.9.20`

Configure with sourcefire enabled, make and install the program.

`./configure --enable-sourcefire && make && sudo make install`

### Configure Snort to run in Network Intrusion Detection System Mode

Update the shared libraries

`sudo ldconfig`

Create a symbolic link for snort on the system

`sudo ln -s /usr/local/bin/snort /usr/sbin/snort`

### Creating unprivileged user and folders

Create a group for snort and a user

`sudo groupadd snort`

`sudo useradd snort -r -s /sbin/nologin -c SNORT_IDS -g snort`

Create the directories for snorts folder structure

`sudo mkdir -p /etc/snort/rules`

`sudo mkdir /var/log/snort`

`sudo mkdir /usr/local/lib/snort_dynamicrules`

Set the permissions for these directories

`sudo chmod -R 5775 /etc/snort`

`sudo chmod -R 5775 /var/log/snort`

`sudo chmod -R 5775 /usr/local/lib/snort_dynamicrules`

`sudo chown -R snort:snort /etc/snort`

`sudo chown -R snort:snort /var/log/snort`

`sudo chown -R snort:snort /usr/local/lib/snort_dynamicrules`

Create the files for whitelists, blacklists, and the local rules. This is done with the Touch command

`sudo touch /etc/snort/rules/white_list.rules`

`sudo touch /etc/snort/rules/black_list.rules`

`sudo touch /etc/snort/rules/local.rules`

Copy the configuration files from the download folder to the main folder

`sudo cp ~/snort_src/snort-2.9.20/etc/*.conf* /etc/snort`

`sudo cp ~/snort_src/snort-2.9.20/etc/*.map /etc/snort`

### Download rules

For our testing purposes, we will be downloading community rules. You may be interested in registering with snort and using registered rules.

Download the rules, extract then copy them to the main folder.

`wget https://www.snort.org/rules/community -O ~/community.tar.gz`

`sudo tar -xvf ~/community.tar.gz -C ~/`

`sudo cp ~/community-rules/* /etc/snort/rules`

### Configure snort.conf

This file is located at /etc/snort/snort.conf, utilize your favorite text editor to make the following changes. You will need to change IP settings to that of your own network.
![image](https://user-images.githubusercontent.com/55063643/184315431-2357a365-480e-4094-9058-565e030f4bfc.png)
![image](https://user-images.githubusercontent.com/55063643/184315871-651575dd-6746-43a5-98b5-6dc16a78189e.png)
![image](https://user-images.githubusercontent.com/55063643/184315904-e8e512b9-c7d9-4c51-b03a-8905ff66ba1f.png)
![image](https://user-images.githubusercontent.com/55063643/184316587-e995f78f-33f2-4d97-8c72-130f780cef46.png)
![image](https://user-images.githubusercontent.com/55063643/184318475-50ad4b96-2202-487a-acea-3cce9acc2233.png)

### Perform test initilization

This can be done with the command

`sudo snort -T -c /etc/snort/snort.conf`

![image](https://user-images.githubusercontent.com/55063643/184318231-fdf2a620-1135-4d78-a1f2-b652292c230f.png)

### Making a local rule for testing

Edit the local rule file to add the following test rule. We will be testing detecting pings.
`sudo nano /etc/snort/rules/local.rules`
![image](https://user-images.githubusercontent.com/55063643/184319152-312d4884-1e75-4405-bd3f-21616c9add2d.png)

Run snort from the command line
`sudo snort -A console -i YOUR_ADAPTER_HERE(example: eth0) -u snort -g snort -c /etc/snort/snort.conf`

This is an example of testing on the project network, where DebianWazuh is pinging the Ubuntu system.

![image](https://user-images.githubusercontent.com/55063643/184319496-49c372d5-ffe2-4f5f-bbf9-21febbe2d157.png)

### Setting snort to run in the background

Edit the following file to configure snort to run in the background.

`sudo nano /lib/systemd/system/snort.service`

![image](https://user-images.githubusercontent.com/55063643/184320507-7ef8ff24-111c-40bb-a936-5c03d8c16930.png)
