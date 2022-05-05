# Installing Sysmon

Sysmon is extremely easy to install on Windows systems, especially with this automated script. 

To install, open PowerShell as an administrator. Copy and paste the following command line. Then, you're done!

```
[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; . { iwr -useb http://dl.blumira.com/agent/poshim.ps1 }| iex; Blumira-Agent -Install -Sensor A.B.C.D
```

Sysmon logs can be found in this location in Event Viewer: `Applications and Services\Microsoft\Windows\Sysmon.`

## Integrating Sysmon with Graylog
First, we are going to create a new beat for windows.
1. Navigate to `System->Inputs`. 
1. Select the Input dropdown and select `Beats`. Click the `launch new input button`
1. Now, configure the beat to look like the following:

![image](https://user-images.githubusercontent.com/70721251/166927840-c59ae761-4aea-4f97-bde1-3692da20a490.png)

Next, we are going configure a Graylog sidecar for windows. 
1. Go go `System->sidecars` and click the text: `Create or reuse a token for the graylog-sidecar user`
1. Enter "Windows" in the `Token Name` field
1. Click the `Create token` button. Save this token somewhere safe so you can use it later

Now, we need to configure the sidecar service on Windows. You can do this two ways: through the installer or powershell. We will be installing this through PowerShell. Run the following commands
```
wget https://github.com/Graylog2/collector-sidecar/releases/download/1.1.0/graylog_sidecar_installer_1.1.0-1.exe
./sidecar.exe /S -SERVERURL=http://log01:9000/api -APITOKEN=yourapitoken
```

Then, install the service and start it
```
cd 'C:\Program Files\Graylog\sidecar\'
./graylog-sidecar.exe -service install
./graylog-sidecar.exe -service start
```

If everything went correctly, you will see srv1 in the sidecars overview. 
![image](https://user-images.githubusercontent.com/70721251/166927124-a2632085-a2b1-4b49-beef-450eb8cd1118.png)

If not, you might need to edit the `sidecar.yml` file to have the correct address and token. This can be found at `C:\Program Files\Graylog\sidecar\sidecar.yml`

Now, it's time to configure the winlogbeat collector. 
1. Navigate to `System->sidecars`
1.  Select the configuration tab in the left hand corner, and then select the `create configuration` tab
1. Input a name -> I used `winlogbeat`.
1. change the configuration color if desired
1. Change the collector to `winlogbeat on Windows`
1. In your `configuration` field, you should have the following already:
```
# Needed for Graylog
fields_under_root: true
fields.collector_node_id: ${sidecar.nodeName}
fields.gl2_source_collector: ${sidecar.nodeId}
output.logstash:
   hosts: ["<your_graylog_ip>:5044"]
path:
  data: C:\Program Files\Graylog\sidecar\cache\winlogbeat\data
  logs: C:\Program Files\Graylog\sidecar\logs
tags:
 - windows
winlogbeat:
  event_logs:
   - name: Application
   - name: System
   - name: Security
```

We will modify this so we only get the sysmon logs. It will look like this:
```
# Needed for Graylog
fields_under_root: true
fields.collector_node_id: ${sidecar.nodeName}
fields.gl2_source_collector: ${sidecar.nodeId}
output.logstash:
   hosts: ["<your_graylog_ip>:5044"]
path:
  data: C:\Program Files\Graylog\sidecar\cache\winlogbeat\data
  logs: C:\Program Files\Graylog\sidecar\logs
tags:
 - windows
winlogbeat:
  event_logs:
   - name: Microsoft-Windows-Sysmon/Operational
```

Save this, and that's it! Graylog will now be receiving more verbose logs from Sysmon!

![image](https://user-images.githubusercontent.com/70721251/166928948-cb5a9c63-a542-4340-9c69-4e27f868aae7.png)

## References
https://www.blumira.com/integration/poshim-automate-windows-log-collection/
https://docs.graylog.org/docs/sidecar#step-by-step-guide
https://www.graylog.org/post/back-to-basics-enhance-windows-security-with-sysmon-and-graylog