<h1>SOC AI Automation Lab w/ Splunk & n8n</h1>

<h2>Description</h2>
Project consists of setting up a Splunk server to act as a SIEM environment monitoring a base Windows 10 virtual machine and an n8n server on an Ubuntu machine that allows us to set up an alert automation workflow for our lab. The n8n server leverages the power of webhooks and OpenAI to convey information to any analysts in a Discord/Slack chatroom through a bot I've set up on each platform. These bots act as "assistants" and regurgitate the information along with what the event ID suggests the issue is, further details of the issue, along with remediation steps (if applicable) to resolve the issue.
<br />


<h2>Utilities Used</h2>

- <b>PowerShell</b> 
- <b>Splunk</b>
- <b>n8n</b>
- <b>OpenAI</b>
- <b>Discord/Slack/Any communication platform with a developer portal and n8n compatibility</b>

<h2>Environments Used </h2>

- <b>Windows 10/11</b>
- <b>Ubuntu Server 24.04.3 LTS</b>

<h2>Program walk-through:</h2>

<p align="center">
Launch the utility: <br/>
<img src="https://i.imgur.com/62TgaWL.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
Select the disk:  <br/>
<img src="https://i.imgur.com/tcTyMUE.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
Enter the number of passes: <br/>
<img src="https://i.imgur.com/nCIbXbg.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
Confirm your selection:  <br/>
<img src="https://i.imgur.com/cdFHBiU.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
Wait for process to complete (may take some time):  <br/>
<img src="https://i.imgur.com/JL945Ga.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
Sanitization complete:  <br/>
<img src="https://i.imgur.com/K71yaM2.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
Observe the wiped disk:  <br/>
<img src="https://i.imgur.com/AeZkvFQ.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
</p>

<!--
 ```diff
- text in red
+ text in green
! text in orange
# text in gray
@@ text in purple (and bold)@@
```
--!>
