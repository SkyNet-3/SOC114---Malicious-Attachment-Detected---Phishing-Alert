<h1>SOC114 - Malicious Attachment Detected - Phishing Alert</h1>


<h2>Description</h2>
In this investigation, an alert indicates that a malicious attachment was successfully delivered to the user. At first glance, the email appears to originate from a legitimate domain associated with Carleton University in Canada; however, the domain may be spoofed or the sender account compromised. The subject line “Invoice” is commonly used in phishing campaigns to prompt user interaction, warranting further analysis. Since the attachment was allowed, additional investigation is required to determine whether the user interacted with the file and if any endpoint activity occurred.
<br />


<h2> Utilities Used</h2>

- <b>LetsDefend SIEM</b> 
- <b>LetsDefend Email Security</b>
- <b>LetsDefend EDR</b>
- <b>AnyRun</b>
- <b>VirusTotal</b>

<h2>Environments Used </h2>

- <b>Windows 10</b> (22H2)

<h2>Alert walk-through:</h2>

<p align="center">
Go to investigation channel in Monitoring to get the context of the alert: <br/>
<img src="https://i.imgur.com/sGWh81j.jpeg" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
After taking ownership of the case, parse the email for the needed information to perform analyses:  <br/>
<img src="https://i.imgur.com/AqLVkIs.jpeg" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
In order to see if the email had any URLs or attachments, check the Email Security: <br/>
<img src="https://i.imgur.com/GX0WMf1.jpeg" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
Searching the email subject in Email Security allows us to locate the message and its attachment. The body of the email is vague, lacks specific details, and appears generic and suspicious, which is common among phishing emails. Once confirmed, we proceed by answering “Yes” in the case management section:  <br/>
<img src="https://i.imgur.com/vDPCF3L.jpeg" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
Log Management shows that shortly after the alert time (4:15 PM), the affected host made an outbound HTTP GET request to an external destination IP (5.135.143.133) to download an executable file (network.exe). The request was initiated by EQNEDT32.EXE, with excel.exe identified as the parent process. This process chain is a strong red flag, as it suggests the malicious attachment was opened and used to download additional payloads, warranting further investigation:  <br/>
<img src="https://i.imgur.com/RnrWinY.jpeg" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<img src="https://i.imgur.com/wEqibI7.jpeg" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
Endpoint Security telemetry across Processes, Network Connections, and Browser History confirms that the user’s machine communicated with a suspicious external IP and accessed a malicious URL. In addition to EQNEDT32.EXE being spawned by excel.exe, a process named JuicyPotato.exe is also observed on the system. The presence of this process further increases concern, as it is commonly associated with post-exploitation activity and suggests potential escalation beyond initial payload retrieval:  <br/>
<img src="https://i.imgur.com/x2f11Ks.jpeg" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
The hash for EQNEDT32.EXE was analyzed in VirusTotal and returned clean results. But JuicyPotato.exe was flagged by multiple security vendors as malicious, classified as a hacktool and trojan malware:  <br/>
<img src="https://i.imgur.com/II3YAN3.jpeg" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
Although the SMTP IP is not currently flagged by antivirus vendors, negative community reputation, external reports of phishing activity, and geolocation inconsistencies indicate the Tencent Cloud infrastructure, which appears legitimate may have been temporarily abused for malicious purposes and should be treated as suspicious:  <br/>
<img src="https://i.imgur.com/In4qjsb.jpeg" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<img src="https://i.imgur.com/E3Njw5W.jpeg" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
The dynamic analysis of the attachment revealed abnormal behavior immediately upon detonation. Multiple outbound HTTP requests, external connections, DNS requests, and a network threat were automatically generated. Indicators of compromise show an XLSX drop file, which upon further analysis was identified as containing embedded malicious content. This behavior can be observed in the following slide. <br/>
<img src="https://i.imgur.com/NyjAg3H.jpeg" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<img src="https://i.imgur.com/6pvliSs.jpeg" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
VirusTotal analysis of the extracted XLSX drop file revealed URL associations to "http://andaluciabeach......network.exe", which directly correlates with the URL observed in the user’s browser history. This alignment strongly suggests that outbound network connections and related process activity originated from the user’s system rather than being isolated to the sandbox environment:  <br/>
<img src="https://i.imgur.com/wzIzHQ1.jpeg" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<img src="https://i.imgur.com/bzkirqf.jpeg"80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
Continuing the investigation on the a case management side, our static and dynamic analysis confirms that the email attachment and the subsequent payload (JuicyPotato.exe) are malicious:  <br/>
<img src="https://i.imgur.com/FlpOOeR.jpeg" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
As we already know the Device action shows "allowed". So unfortantely this was deliviered to the users system:  <br/>
<img src="https://i.imgur.com/xaQLoKN.jpeg" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
Go and delete the malicious email from Email Security:  <br/>
<img src="https://i.imgur.com/AcB2uLk.jpeg" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
Based on analysis of endpoint process activity, network actions, and browser history, we confirmed that the user opened the malicious attachment, which led to subsequent outbound network connections. So proceed to quarantine the users system in Endpoint Security:  <br/>
<img src="https://i.imgur.com/4rorGvQ.jpeg" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<img src="https://i.imgur.com/UNlY1Gx.jpeg" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
Add the artifacts collected from your investgation in the case:  <br/>
<img src="https://i.imgur.com/drskFUS.jpeg" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
write your analyst notes from the case. click confirm and youre finished! Next closing the case..:  <br/>
<img src="https://i.imgur.com/Mw68psh.jpeg" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
Lastly, close out your case by identifying this alert as a True Positive because the security system correctly identified the malicious activities and IOCs. Write your notes, close it out, and youre done! :  <br/>
<img src="https://i.imgur.com/qPCDaSK.jpeg" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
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
