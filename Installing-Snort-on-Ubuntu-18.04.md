### Package Installation

Install the following packages:

`sudo apt install -y gcc libpcre3-dev zlib1g-dev libluajit-5.1-dev libpcap-dev openssl libssl-dev libnghttp2-dev libdumbnet-dev bison flex libdnet autoconf libtool`

### Installing Snort from Source Code

`mkdir ~/snort_src && cd ~/snort_src`

`wget https://www.snort.org/downloads/snort/daq-2.0.7.tar.gz`

`tar -xvzf daq-2.0.7.tar.gz`

`cd daq-2.0.7`

`autoreconf -f -i`

`./configure && make && sudo make install`

`cd ~/snort_src`

Installing the right version of snort is important. Check the snort website to see the available download version.

https://www.snort.org/downloads

![image](https://user-images.githubusercontent.com/55063643/184321389-84637116-aac7-436c-80dc-5ef5260a8e86.png)


`wget https://www.snort.org/downloads/snort/snort-2.9.20.tar.gz`

`tar -xvzf snort-2.9.20.tar.gz`

`cd snort-2.9.20`

`./configure --enable-sourcefire && make && sudo make install`

![image](https://user-images.githubusercontent.com/55063643/184315431-2357a365-480e-4094-9058-565e030f4bfc.png)
![image](https://user-images.githubusercontent.com/55063643/184315871-651575dd-6746-43a5-98b5-6dc16a78189e.png)
![image](https://user-images.githubusercontent.com/55063643/184315904-e8e512b9-c7d9-4c51-b03a-8905ff66ba1f.png)
![image](https://user-images.githubusercontent.com/55063643/184316587-e995f78f-33f2-4d97-8c72-130f780cef46.png)
![image](https://user-images.githubusercontent.com/55063643/184318475-50ad4b96-2202-487a-acea-3cce9acc2233.png)
![image](https://user-images.githubusercontent.com/55063643/184318231-fdf2a620-1135-4d78-a1f2-b652292c230f.png)
![image](https://user-images.githubusercontent.com/55063643/184319152-312d4884-1e75-4405-bd3f-21616c9add2d.png)
![image](https://user-images.githubusercontent.com/55063643/184319496-49c372d5-ffe2-4f5f-bbf9-21febbe2d157.png)
![image](https://user-images.githubusercontent.com/55063643/184320507-7ef8ff24-111c-40bb-a936-5c03d8c16930.png)
