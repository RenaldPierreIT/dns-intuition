<p align="center">
<img width="1300" height="500" alt="DNS" src="https://github.com/user-attachments/assets/4957721d-b93f-4020-8649-064433f015c1" />
</p>

<h1 align="center">Building DNS Intuition</h1>

<p>
This tutorial explores DNS name resolution through hands-on experimentation with A and CNAME records, hostname resolution, DNS caching, and cache flushing to understand how clients resolve hostnames and retrieve updated DNS records.
</p>

<h2>Environments and Technologies Used</h2>

- Microsoft Azure (Virtual Machines/Compute)
- Remote Desktop (RDP)
- Active Directory Domain Services (AD DS)
- Command Prompt (CMD)

<h2>Operating Systems Used </h2>

- Windows 10</b> (21H2)
- Windows Server (Domain Controller)

<h2>List of Prerequisites</h2>

- Microsoft Azure account
- Windows Server VM configured as a Domain Controller (DC-1)
- Windows 10 Client VM (Client-1)
- Client-1 Jointed to the Active Directory domain
- Network connectivity between DC-1 and Client-1
<!--Active Directory Domain Services (AD DS) installed and configured-->
<!--- DNS Server role installed and configured-->

<h2>DNS Concepts in Practice</h2>

<h3 align="center">A-Record Walkthrough</h3>

> [!IMPORTANT]
> This lab builds on a previous lab in which I joined Client-1 to mydomain.com. I will be logged in as Jane Doe (an administrator account) on both the Client-1 and domain controller (DC-1) VMs. For the lab to work properly, you must be logged in as an administrator.

<img width="1300" height="500" alt="Pic" src="https://github.com/user-attachments/assets/065b9128-822e-4fdb-b5ab-d18eba22c37a" />

<br>
<br>

<p>The following screenshot shows Jane Doe logging in as an administrator </p>

<img width="1500" height="700" alt="Pic2" src="https://github.com/user-attachments/assets/74e5a64c-021e-4a10-94ad-7f9f01754042" />

<br>
<br>

<p>The screenshot below shows the DNS server’s various records along with their corresponding IP addresses. Note that there is an A-record for Client-1 and an A-record for DC-1.</p>

<img width="1500" height="800" alt="Pic3" src="https://github.com/user-attachments/assets/e5d391d1-48b4-4fbe-845f-37493dc4d953" />

<br>
<br>

<p>Before we get started, it's helpful to understand how your computer resolves hostnames on the network. When your computer attempts to communicate with a host using its hostname (e.g., browsing to a website or pinging another device), it first checks the local DNS cache. Next, it checks the local Hosts file. If the hostname is not found in either location, the computer queries the DNS server. Checking the DNS cache is the fastest option because the information is stored in memory. Checking the local Hosts file on disk is also relatively fast, but slower than accessing the cache. Querying a DNS server is generally slower because it requires sending a request over the network.</p>

For all intents and purposes, *Mainframe* will be the arbitrary hostname that we will soon add to the DNS server’s A record.

To get started, we'll first open Command Prompt on Client-1 and run the following commands: `ping mainframe` and `nslookup mainframe`. We'll then observe the ping response.

Again, the hostname *mainframe* does not exist in the DNS records, so neither command will successfully resolve it.

<img width="1900" height="900" alt="Pic4 mainframe ping fail" src="https://github.com/user-attachments/assets/ed2af63f-bdb6-491b-9885-0d976fc6df14" />

<br>
<br>

The next thing we're going to do is create an A-record on the DNS server for *mainframe* and point it to the domain controller's private IP address (i.e., 10.0.0.4).

<h4>Creating an A-Record</h4>

1.	On DC-1, open the **Start Menu** and navigate to **Windows Administrative Tools** → **DNS**.
2.	Expand **DC-1** → **Forward Lookup Zones** → **mydomain.com**.
3.	Right-click inside DNS Manager and select **New Host**.
4.	Enter the following details:
    - **Name**: mainframe
    - **IP Address**: 10.0.0.4
5.	Click **Add Host** to create the A record.

<img width="1200" height="500" alt="Pic5" src="https://github.com/user-attachments/assets/66837682-3929-495f-8166-9d1b4354c212" />

<br>
<br>

As shown below, the DNS server now contains an A record for *mainframe* with its corresponding IP address.

> [!TIP]
> You can have two DNS records (i.e., hostnames) pointing to the same IP address. Simply put, DNS names are like labels, while IP addresses are like destinations. Multiple labels can point to the same destination.

<img width="804" height="512" alt="Pic6" src="https://github.com/user-attachments/assets/f911ef5f-4200-4983-9c56-07dc996552e4" />

<br>
<br>

<p>From here, run the command ping mainframe on Client-1. This time, Client-1 should successfully resolve the hostname through the DNS server. You'll see that the ping response resolves to the IP address 10.0.0.4.</p>

At this point, the DNS server has successfully resolved the hostname *mainframe*, allowing Client-1 to store the corresponding IP address in its local DNS cache for faster future resolution.

<img width="1800" height="800" alt="Pic7  mainframe reply" src="https://github.com/user-attachments/assets/4792934a-9659-4063-adfa-ae6accb997bc" />

<h3 align="center">Local DNS Cache Walkthrough</h3>

Next, we'll modify the A record for *mainframe* to point to 8.8.8.8 instead of 10.0.0.4.

<p>The IP address 8.8.8.8 belongs to Google's public DNS service. However, for the purposes of this example, we'll use it simply as an arbitrary IP address.</p>

<h4>Changing the Mainframe A Record IP Address</h4> 

1.	On DC-1, open the **Start Menu** and navigate to **Windows Administrative Tools** → **DNS**.
2.	Expand **DC-1** → **Forward Lookup Zones** → **mydomain.com**.
3.	Right-click **mainframe** and select **Properties**.
4.	Under IP Address, enter the following address:
    - **IP Address**: 8.8.8.8
5.	Click **OK** to save the changes.

<img width="746" height="523" alt="Pic8" src="https://github.com/user-attachments/assets/8cde657d-4ac1-4cc5-8d4a-b4196cdec290" />

<br>
<br>

Next, navigate back to Client-1's Command Prompt and run the command `ping mainframe`. The ping response will still resolve to the old IP address, **10.0.0.4**, because Client-1 previously stored that hostname-to-IP mapping in its local DNS cache.

> [!NOTE]
> Depending on how long records remain in the cache, this can become problematic if a resource's IP address changes unexpectedly. The local computer may continue using the outdated IP address stored in its DNS cache or an outdated entry in its local Hosts file.

<img width="1800" height="800" alt="Pic9  mainframe test #2" src="https://github.com/user-attachments/assets/704cd549-80df-477e-ab08-47fe268b8d61" />

<br>
<br>

<p>From here, you can view the records currently stored in the local DNS cache.</p>

With Command Prompt open, run the command `ipconfig /displaydns > dns.txt`. This displays the computer's DNS cache and redirects the output to a text file named dns.txt instead of displaying it directly in Command Prompt.

Next, run the command `notepad dns.txt` to open the dns.txt file in Notepad.

Now, observe the previous **mainframe.mydomain.com entry**, which still shows the IP address **10.0.0.4** instead of the updated address, **8.8.8.8**.

<img width="1200" height="600" alt="Pic10 dns txt" src="https://github.com/user-attachments/assets/06bf77c6-37b7-4b72-b5a7-c0c0fcf62ef8" />

<br>
<br>

<p>To resolve the outdated IP address, we'll need to flush the local DNS cache.</p>

To do this, run the command `ipconfig /flushdns` to clear the local DNS cache. Next, run `ping mainframe` to verify that the hostname now resolves to the updated IP address, **8.8.8.8**.

<img width="1800" height="800" alt="Pic11  flushdns" src="https://github.com/user-attachments/assets/245d7215-679e-422c-b482-24344891399c" />

<br>
<br>

<h3 align="center">CNAME Record Walkthrough</h3>

In this section, we'll create a CNAME record that points the arbitrary hostname **search** to **www.google.com**.

<p>In layman’s terms, a CNAME is like telling the internet: "When someone looks for this name, look up that name instead."</p>

<h4>Creating a DNS CNAME Record</h4>

1.	On DC-1, open the **Start Menu** and navigate to **Windows Administrative Tools** → **DNS**.
2.	Expand **DC-1** → **Forward Lookup Zones** → **mydomain.com**.
3.	Right-click inside DNS Manager and select **New Alias (CNAME)**.
4.	Enter the following details:
    - **Alias Name**: mainframe
    - **Fully qualified domain name (FQDN)**: www.google.com
5.	Click **OK** to create the CNAME record.

<img width="1100" height="500" alt="Pic12" src="https://github.com/user-attachments/assets/5d7a327f-cd92-4f45-8b4c-408300a8eb72" />

<br>
<br>

Once we navigate back to Client-1, open Command Prompt and run the command ping search. We should see that the hostname **search** resolves to **www.google.com** and returns its corresponding IP address, **142.250.31.104**.

Lastly, run the command `nslookup search` to verify that the DNS server resolves the alias *search* to **www.google.com**.

<img width="1800" height="800" alt="Pic13  ping   nslookup search" src="https://github.com/user-attachments/assets/04e555b4-2a62-4fb6-b8b9-3849fb020273" />

<br>
<br>

This officially concludes the DNS tutorial.

<h2>Purpose</h2> 

When a user on **Client-1 VM** attempts to ping a domain name, such as *mainframe*, using Command Prompt (cmd), the computer must first resolve the domain name into an IP address. This process is called **DNS name resolution**. 

Before contacting a DNS server, Client-1 checks three places in a specific order: **Local Cache**, **Local Host File**, and **DNS Server**. First, Client-1 checks its **Local Cache** to see if it already has a previously resolved IP address for *mainframe*. If no matching entry is found, it checks the Local Host File, which is a manually maintained file containing hostname-to-IP address mappings. If the hostname is not listed there either, Client-1 sends a DNS query to its configured DNS Server to request the IP address. 

In this example, assume the IP address for *mainframe* was recently changed in the DNS server's A-record, but Client-1 still has an outdated DNS entry cached locally. If the cached entry is no longer available or the DNS server does not have a record for mainframe, the name resolution will fail, and the ping command will return an error indicating that the host could not be found. 

To clear any outdated DNS information stored locally, the user runs `ipconfig /flushdns` in Command Prompt. This command clears Client-1's DNS resolver cache. When the user attempts to ping mainframe a second time, Client-1 repeats the name resolution process: it checks its Local Cache, checks the Local Host File, and then queries the DNS Server. This time, assuming the DNS server contains the correct, updated A-record for *mainframe*, it responds with the new IP address. Client-1 receives that IP address, stores the hostname-to-IP mapping in its Local Cache for future lookups. 
