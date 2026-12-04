<h1>Windows Troubleshooting Ticketing System</h1>

<h2>Description</h2>
<p>Below are a series of Windows troubleshooting labs I prepared, with each one representing a ticket for different employees of a company. They focus on DNS Resolution Failures, Port Blocking, Performance & Permission Issues, as well as problems with Passwords. These labs allow me to simulate breaking things in a virtual environment, while utilizing different Windows utilities and commands in order to diagnose problems for the user.</p>

<h2>Environments, Commands, and Utilities Used</h2>
<ul>
  <li>Windows 11 Pro</li>
  <li>VirtualBox</li>
  <li>Command Prompt</li>
  <li>Powershell</li>
  <li>ping</li>
  <li>nslookup</li>
  <li>ipconfig</li>
  <li>ipconfig /flushdns</li>
  <li>Remote Desktop</li>
  <li>Windows Defender Firewall</li>
  <li>Task Manager</li>
  <li>Resource Monitor</li>
</ul>


<h2>Labs</h2>
<p><a href ="#l1">DNS Resolution Failure</a><br>
<a href ="#l2">Port Blocking</a><br>
<a href ="#l3">Performance Issues</a><br>
<a href ="#l4">Permission Issues</a><br>
<a href ="#l5">Password Resets</a></p>

<h2 id="l1">Ticket#1 (TKT-01): DNS Resolution Failure</h2>

<p align="center">
 Employee A reports not being able to connect to Google.com. They already tried restarting their computer. Company wi-fi is showing an active internet connection. Error code: dnsNOTFOUND
</p>

<p align="center">
  <img width="600"  alt="Screenshot 2026-12-02 124538" src="https://github.com/user-attachments/assets/d0678453-7841-406f-b42a-2ca73b1c78cc" />
</p>

<p align="center">
 <b>STEP 1: Run command ncpa.cpl and locate the Ethernet Properties in Network Connections and double click on both the IPv4 and IPv6 address properties.</b>
</p>

<hr>

<p align="center">
<img width="600" alt="Screenshot 2026-12-02 124723" src="https://github.com/user-attachments/assets/47143b9e-549c-4370-9c6c-e2f9f2046ebd" />
</p>

<p align="center">
 <b><ins>THE BREAK</ins></b>
</p>

<p align="center">
 <b>STEP 2: Using the IPv4 properties, select "Use the following DNS server addresses" instead of "Obtain DNS server address automatically". Enter a non-routable address such as 192.168.1.254</b>
</p>

<hr>

<p align="center">
<img width="600"alt="Screenshot 2026-12-02 125237" src="https://github.com/user-attachments/assets/7f095595-55f3-4aea-962c-866472398112" />
</p>

<p align="center">
 <b>STEP 3: Repeat STEP 2, but change the IPv6 DNS server address to another non-routable address such as 100::1</b>
</p>

<hr>

<p align="center">
<img width="700" alt="Screenshot 2026-12-02 125410" src="https://github.com/user-attachments/assets/205e9820-5026-47e7-bb85-34b834c909d6" />
</p>

<p align="center">
 <b>STEP 4: Test internet connectivity. Ping google.com and query the DNS. Connection to internet network has failed and DNS has timed out.</b>
</p>

<hr>

<p align="center">
<img width="700" alt="Screenshot 2026-12-02 125525" src="https://github.com/user-attachments/assets/bdb0e214-c7da-4ae9-9987-8ced4adc7eac" />
</p>

<p align="center">
 <b>STEP 5: Check internet connection to ensure the web pages cannot be accessed. Message shows site cannot be reached with error "dnsNOTFOUND"</b>
</p>

<hr>

<p align="center">
<img width="700" alt="Screenshot 2026-12-02 125610" src="https://github.com/user-attachments/assets/e5764fca-34ff-4eb5-8232-ff48b1faf88d" />
<img width="700"alt="Screenshot 2026-12-02 125625" src="https://github.com/user-attachments/assets/c0ebaa2e-596a-4fb5-86b6-1a6995c480af" />

</p>

<p align="center">
 <b><ins>THE FIX</ins></b>
</p>

<p align="center">
 <b>STEP 6: Reconfigure both IPv4 and IPv6 back to "Obtain DNS server address automatically".</b>
</p>

<hr>

<p align="center">
<img width="700" alt="Screenshot 2026-12-02 125754" src="https://github.com/user-attachments/assets/1c9da2b7-71c3-40bc-ae7b-24b911079481" />
</p>

<p align="center">
 <b>STEP 7: Open Command Prompt and re-test connectivity by running another ping and nslookup. Verify that the DNS server is connected again and internet can be reached and then flush the DNS.</b>
</p>

<hr>

<p align="center">
<img width="700" alt="Screenshot 2026-12-02 131143" src="https://github.com/user-attachments/assets/1ccfade6-7888-4e85-a92a-ca99dfeae035" />
</p>

<p align="center">
 <b>STEP 8: Open internet browser again to confirm web pages can be accessed again.</b>
</p>

<br><br><br>

<h2 id="l2">Ticket#2 (TKT-02): Port Blocked By Firewall</h2>

<p align="center">
 Employee B needs to be able to remote desktop into their work computer from home. They say Remote Desktop is enabled in settings for host computer. Error message saying "Remote Desktop can't connect to the computer for the following reasons..."
</p>

<p align="center">
<img width="700" alt="Screenshot 2026-12-04 113334" src="https://github.com/user-attachments/assets/d9601bcf-315a-4adc-ad94-1a3ee28802b4" />
</p>

<p align="center">
 <b>STEP 1: Open Settings and double check that Remote Desktop is enabled on the host computer. In this case, the host is a virtual machine I will be connecting to.</b>
</p>

<hr>

<p align="center">
<img width="600" alt="730041855-3f70bd6b-5344-4deb-96e6-b155513fce05" src="https://github.com/user-attachments/assets/04b444b2-0cba-484f-8962-85ede3661109" />
</p>

<p align="center">
 <b>STEP 2: Grab the host machine's IPv4 address (10.0.0.99) by running the command ipconfig.</b>
</p>

<hr>

<p align="center">
<img width="600" alt="Screenshot 2026-12-04 120856" src="https://github.com/user-attachments/assets/08884e0c-eac4-4c6b-be57-73beff3757e3" />
</p>

<p align="center">
 <b>STEP 3: Open Windows Defender Firewall. Go to Windows Defender Firewall with Advance Security.</b>
</p>

<hr>

<p align="center">
<img width="600" alt="Screenshot 2026-12-04 121011" src="https://github.com/user-attachments/assets/8c800a48-8560-4356-8593-3b199c901e54" />
<img width="600" alt="Screenshot 2026-12-04 121023" src="https://github.com/user-attachments/assets/5946ff36-868a-4e72-adc8-5717b878d8a7" />
<img width="600"  alt="Screenshot 2026-12-04 122922" src="https://github.com/user-attachments/assets/fe4027ec-8043-419a-9c0e-9593c168d33c" />
</p>

<p align="center">
 <b><ins>THE BREAK</ins></b>
</p>


<p align="center">
 <b>STEP 4: Create new inbound rules by blocking port 3389 using both TCP and UDP protocols.</b>
</p>

<hr>

<p align="center">
<img width="600" alt="Screenshot 2026-12-04 145232" src="https://github.com/user-attachments/assets/71b3605e-070d-4be8-be7b-2a371b52393e" />
</p>

<p align="center">
 <b>STEP 5: Open Windows Powershell and run the command Test-NetConnection 10.0.0.99 -Port 3389. It should return a failed connection.</b>
</p>

<hr>

<p align="center">
<img width="600" alt="Screenshot 2026-12-04 123238" src="https://github.com/user-attachments/assets/043c3f01-616d-4637-9021-f1531b3f42e4" />
</p>

<p align="center">
 <b>STEP 6: Open Remote Desktop Connection in Settings and enter the host computer's 10.0.0.99 IPv4 address. Confirm that the connection is denied.</b>
</p>

<hr>

<p align="center">
<img width="600" alt="Screenshot 2026-12-04 125619" src="https://github.com/user-attachments/assets/a7fbe427-3a33-4b26-a120-fe8df3f7b5fc" />
</p>

<p align="center">
 <b><ins>THE FIX</ins></b>
</p>

<p align="center">
 <b>STEP 7: Open up Windows Defender Firewall again and go back to the Inbound Rules page. Right click on the newly created rules and click on Disable Rule.</b>
</p>

<hr>

<p align="center">
<img width="600" alt="Screenshot 2026-12-04 145419" src="https://github.com/user-attachments/assets/eebcd05a-ac26-45e4-bc96-628a9c8549c8" />
<img width="600" alt="Screenshot 2026-12-04 125920" src="https://github.com/user-attachments/assets/c3ef8918-9237-4b19-8732-548dc1c59ac2" />
<img width="600" alt="Screenshot 2026-12-04 125935" src="https://github.com/user-attachments/assets/104dee79-d3ad-4bcf-b960-83b0dff3aed2" />

</p>

<p align="center">
 <b>STEP 8: Check Powershell again to confirm the ports are back open. TcpTestSuceceded should now return True. Open up Remote Desktop Connection and try connecting again. You should see a message stating "The identity of the remote computer cannot be identified. Do you want to click on it anyway?" Click yes and Employee B can now remote desktop into their computer.</b>
</p>

<br><br><br>

<h2 id="l3">Ticket#3 (TKT-03): Computer Performance Issues</h2>

<p align="center">
 Employee C reports that their computer has been acting very slow the last couple of days. They have also have received a popup saying "Your computer is low on memory." Employee C has stated this is urgent because they haven't been able to get their reports in on time.
</p>
