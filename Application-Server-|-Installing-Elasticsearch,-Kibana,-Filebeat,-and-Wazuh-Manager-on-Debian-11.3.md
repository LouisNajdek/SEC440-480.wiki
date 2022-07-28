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

Save and then enable kibana.

`sudo systemctl enable --now kibana`


## Install Filebeat

`sudo apt-get install filebeat=7.9.3`

`sudo systemctl daemon-reload`

`sudo systemctl enable --now filebeat`

It is advised to make a backup version of the original filebeat.yml file before you install the Wazuh created preconfigured yml.

`sudo mv /etc/filebeat/filebeat.yml{,.bak}`

Then, to install the preconfigured yml.

`sudo curl -so /etc/filebeat/filebeat.yml https://raw.githubusercontent.com/wazuh/wazuh/v4.0.3/extensions/filebeat/7.x/filebeat.yml`

You will then need to edit the new filebeat.yml

`sudo nano /etc/filebeat/filebeat.yml`

Add the highlighted line with your elasticsearch information.

![image](https://user-images.githubusercontent.com/55063643/181542157-a06bb1a1-5a64-4f7b-b118-a5451c41d3b7.png)

To save your logs to a file (in this case /var/log/filebeat), add the following lines to the bottom of that yml file.

![image](https://user-images.githubusercontent.com/55063643/181544393-0da91a2e-e570-44ec-8430-13b5c5506042.png)

### Installing the Filebeat Wazuh module

`wget https://packages.wazuh.com/4.x/filebeat/wazuh-filebeat-0.1.tar.gz -P /tmp/`

`sudo mkdir /usr/share/filebeat/module/wazuh`

`sudo tar xzf /tmp/wazuh-filebeat-0.1.tar.gz -C /usr/share/filebeat/module/wazuh/ --strip-components=1`

### Load the Wazuh Elasticsearch Index Template

`sudo curl -so /etc/filebeat/wazuh-template.json https://raw.githubusercontent.com/wazuh/wazuh/v4.0.3/extensions/elasticsearch/7.x/wazuh-template.json`

`sudo filebeat setup --path.config /etc/filebeat --path.home /usr/share/filebeat --path.data /var/lib/filebeat --index-management -E setup.template.json.enabled=false`

Now restart filebeat.

`sudo systemctl restart filebeat`

### Install Kibana Wazuh Plugin

You will need to adjust the ownership of Kibana's directories to make these changes.

`sudo chown -R kibana: /usr/share/kibana/{optimize,plugins}`

Enter the user share directory for Kibana

`cd /usr/share/kibana`

Then as that user perform the installation

`sudo -u kibana bin/kibana-plugin install https://packages.wazuh.com/4.x/ui/kibana/wazuh_kibana-4.0.3_7.9.3-1.zip`

### Restart all services.

`sudo systemctl restart kibana`

`sudo systemctl restart elasticsearch`

`sudo systemctl restart wazuh-manager`


The dashboard will now be viewable by accessing http://(YOUR_IP):/5601

![image](https://user-images.githubusercontent.com/55063643/181547417-07a5af09-a4fd-4d9c-b404-0e2e45cab8cb.png)
