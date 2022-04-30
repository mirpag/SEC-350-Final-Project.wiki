## Splunk Installation
```
wget -O splunk-8.2.6-a6fe1ee8894b-linux-2.6-amd64.deb "https://download.splunk.com/products/splunk/releases/8.2.6/linux/splunk-8.2.6-a6fe1ee8894b-linux-2.6-amd64.deb"
mv splunk-8.2.6-a6fe1ee8894b-linux-2.6-amd64.deb /tmp
cd /tmp
sudo dpkg -i splunk-8.2.6-a6fe1ee8894b-linux-2.6-amd64.deb
sudo /opt/splunk/bin/splunk enable boot-start #Enables Splunk on machine boot while also initiating process for admin user creation
sudo service splunk start
```