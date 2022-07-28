## Dependencies Needed

`sudo apt-get update`

`sudo apt-get install curl apt-transport-https lsb-release gnupg2`

## Installing Wazuh Management Software

### Add the Wazuh GPG Key and Repository

The GPG key and Repository for Wazuh are required to securely download Wazuh Server from packages.wazuh.com. 

`curl -s https://packages.wazuh.com/key/GPG-KEY-WAZUH | sudo apt-key add -`

`echo "deb https://packages.wazuh.com/4.x/apt stable main" | sudo tee /etc/apt/sources.list.d/wazuh.list`

### Installing Wazuh Server

`sudo apt install wazuh-manager`

Then, enable Wazuh

`sudo systemctl enable --now wazuh-manager`


## Installing Elasticsearch

### Install GPG Key and Repository

`wget -qO - https://artifacts.elastic.co/GPG-KEY-elasticsearch | sudo apt-key add -`

`echo "deb https://artifacts.elastic.co/packages/7.x/apt stable main" | sudo tee /etc/apt/sources.list.d/elastic-7.x.list`

Now, Elasticsearch can be installed:

`sudo apt-get install elasticsearch=7.9.3`

You will then need to edit the configuration file. The changes well be making are, establishing a cluster name, configuring the IP address of the host and the port for Elasticsearch to use (9200), and setting the discovery type to be single node. 

![image](https://user-images.githubusercontent.com/55063643/181530210-5d9e1e1e-3430-433b-af48-45f06de16f5e.png)
![image](https://user-images.githubusercontent.com/55063643/181530522-a0cc3592-3d17-4f64-9c6a-7f37c2f2aacf.png)

You can now start elasticsearch

`sudo systemctl enable --now elasticsearch`


## Installing Kibana

`sudo apt-get install kibana=7.9.3`

You will need to edit the Kibana configuration file to be coordinated with elasticsearch and the  IP settings present in your system. 

`sudo vim /etc/kibana/kibana.yml`

Edit it to match this configuration:
![image](https://user-images.githubusercontent.com/55063643/181533155-10484fa0-a02a-4538-b291-1ac1d79cbf70.png)
![image](https://user-images.githubusercontent.com/55063643/181533396-cf5b346c-00a3-4b9d-9897-28ef249df874.png)



