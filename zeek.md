# Zeek
## NTP
Install the NTP package
```
sudo apt install ntp
```

Check to see if ntp is enabled on boot with this command:

![image](https://user-images.githubusercontent.com/70721251/162226180-099b8af4-8dd0-4cca-95df-0afc9c3f389b.png)

If it is not enabled, use the following command
```
sudo systemctl enable ntpd
```

Verify that ntp is working correctly using the command
```
ntpq -p
```

## Installing Zeek
Use the following commands:

```
echo 'deb http://download.opensuse.org/repositories/security:/zeek/xUbuntu_20.04/ /' | sudo tee /etc/apt/sources.list.d/security:zeek.list
curl -fsSL https://download.opensuse.org/repositories/security:zeek/xUbuntu_20.04/Release.key | gpg --dearmor | sudo tee /etc/apt/trusted.gpg.d/security_zeek.gpg > /dev/null
sudo apt update
sudo apt install zeek
```

When installing, select the defaults if you are presented with any package configuration screens for Postfix. DO NOT CHOOSE ANY OTHER OPTION.

Zeek is located in /opt/zeek

## Node.cfg
Edit /opt/zeek/etc/node.cfg to that it looks like this. Make sure you are using the correct network interfaces!

![image](https://user-images.githubusercontent.com/70721251/166065656-ef77e1e8-4b41-4851-a52f-4db5eebe1af8.png)

![image](https://user-images.githubusercontent.com/70721251/166065731-fb33dcc7-2904-4d8f-bad6-a65c6825db97.png)

### networks.cfg
Edit `/opt/zeek/etc/networks.cfg` so it looks like this:

![image](https://user-images.githubusercontent.com/70721251/166065875-f139fdc6-1122-45d9-a400-12c702ba49a4.png)

### json logging and log rotation
Append the following to the end of the /opt/zeek/share/zeek/site/local.zeek file:

![image](https://user-images.githubusercontent.com/70721251/166066101-86a82bbf-3990-496d-8776-9bbc3838f5f1.png)

Adjust the log rotation value in /otp/zeek/etc so that it rotates every 86400 seconds (once a day)

![image](https://user-images.githubusercontent.com/70721251/166066251-d1bb3c83-85da-40d2-93c3-d3a7fc25b08d.png)

## Adjusting root's PATH
The following screenshot shows how to add /opt/zeek/bin to root's path.  The last line shown in the example .profile should be added to yours.  All zeek work needs to happen as the root user as nearly all actions are highly privileged

![image](https://user-images.githubusercontent.com/70721251/166066402-0b0fa225-b2f8-4e08-8fcb-a204d912cc5c.png)

## Starting zeek
Use the following commands to start zeek:

```
zeekctl
deploy
status
```

**Disable ufw it caused us like thiiiiiiiis much pain**