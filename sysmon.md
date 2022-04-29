# Installing Sysmon

Sysmon is extremely easy to install on Windows systems, especially with this automated script. 

To install, open PowerShell as an administrator. Copy and paste the following command line. Then, you're done!

```
[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; . { iwr -useb http://dl.blumira.com/agent/poshim.ps1 }| iex; Blumira-Agent -Install -Sensor A.B.C.D
```

Sysmon logs can be found in this location in Event Viewer: `Applications and Services\Microsoft\Windows\Sysmon.`

## Integrating Sysmon with Splunk
[insert stuff here]

## References
https://www.blumira.com/integration/poshim-automate-windows-log-collection/