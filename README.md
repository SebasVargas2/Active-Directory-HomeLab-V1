# Active Directory (Home Lab) V1

Today I want to share my Project of Active Directory Home Lab V1, I decide to create this project to review, reinforce and put hands-on over one of the most important topics talking about Windows Cyber Security, While I was designing this project I finally understood deeply how many Universities, Companies, Libraries, etc works, how we can prevent Cyber attacks and how avoid misconfigurations that could lead into a breach of security.

Doing this LAB we have some troubleshooting's with some configuration and we after trying different approaches I was able to achieve this Home Lab, so I don't just learn about AD, I also learn how to manage the troubleshooting that we can have working in a real environment and how analyzing the issue step by step we can solve this kind of problems.

# **Building the Environment**

So the first steps we need to follow to develop this laboratory is setting up all the Tools and Operating Systems that we will use at the project

1. VirtualBox: VirtualBox is a open source virtualization software that let you run multiple OS at your system 
    
    [https://www.virtualbox.org/wiki/Downloads](https://www.virtualbox.org/wiki/Downloads)
    
2. Windows Server 2019: this OS is going to be the base of our Windows Domain
    
    [https://www.microsoft.com/en-us/evalcenter/download-windows-server-2019](https://www.microsoft.com/en-us/evalcenter/download-windows-server-2019)
    
3. Windows 10: This machine is going to be our user computer (we will try different users here)
    
    [https://www.microsoft.com/en-us/software-download/windows10](https://www.microsoft.com/en-us/software-download/windows10)]
    

# **Lab Architecture**

At this part we are gonna design the architecture of our Internal red, I find an interesting Network architecture that we can reply in our lab

![[https://www.youtube.com/watch?v=MHsI8hJmggI](https://www.youtube.com/watch?v=MHsI8hJmggI)](3C014F80-4BF2-4E98-8B12-9AA233BA2B21.png)

[https://www.youtube.com/watch?v=MHsI8hJmggI](https://www.youtube.com/watch?v=MHsI8hJmggI)

So let’s gonna see what are we doing here:

- First at all I want to create a VM with 2 different Network Adapters:
    1.  NAT that would be in charge to provide internet connection for our VM trough our mainly Internet Network at home and de 
    2. Internal Network where we could connect our AD DS with the Cliente PC
- We will configure a DHCP service where that could assign automatically a IP to our Client PC
- We we download a PowerShell script where we can create more than 1k Users automatically for our DC, the Script writer is  Josh Madakor, you can find the script right here:
    - https://github.com/joshmadakor1/AD_PS/blob/master/Generate-Names-Create-Users.ps1

# Deploying our Windows Server VM

1. First we will deploy and install our Windows Server machine In VirtualBox

![{126CF396-5C02-4686-8B99-B79938C93AB1}.png](126CF396-5C02-4686-8B99-B79938C93AB1.png)

1. Depending on the resources of your computer you can add more or less resources to your VM, I used the above configuration and run smoothly

1. We Procced an install our System

![{9B594072-C4A8-4EBB-81B5-1836134640B1}.png](e85791bd-7c56-46b4-bccf-6093a47cdfc0.png)

1. We setup password for our System and we completed the installation of our system

![{00FA8100-D5EE-49D2-993E-79847569DE07}.png](00FA8100-D5EE-49D2-993E-79847569DE07.png)

- Tip download the guess addition tools from VirtualBox to have a better experience

![{693E0D24-D32A-4F18-908D-A1B3B53C7BFD}.png](693E0D24-D32A-4F18-908D-A1B3B53C7BFD.png)

1. After Installing our OS and Rebooting the system we are ready to start to work at our server, so like I said before, we need to make an internal network where we can connect our DC with the Client 

![{B1AB79B8-D119-4BAC-A6F1-B5CA5A6A125A}.png](B1AB79B8-D119-4BAC-A6F1-B5CA5A6A125A.png)

1. We have to access to the properties of our INTERNAL RED, Internet Protocol Version 4 and configure the IP with the data of the diagram, we can put our loop IP address at DNS server because when we start our DC service it’ll bring its own DNS Server

![{C25627E7-6DEF-4E48-B3F4-F7EE64EF2ED8}.png](C25627E7-6DEF-4E48-B3F4-F7EE64EF2ED8.png)

1. After that we can Rename our machine just to clarify that is our DC and restart the machine

![{F2ED17CE-2209-477C-99A2-7DBA49F38518}.png](F2ED17CE-2209-477C-99A2-7DBA49F38518.png)

# Creation of our AD DS and Domain

1. So we have to go to our server manager, Add roles and Features Wizard and make the selection of the server that we want.

![{2EB1657F-C9E9-42BE-872B-4A9A86230644}.png](2EB1657F-C9E9-42BE-872B-4A9A86230644.png)

![{EEA1E0CA-6783-4560-96A2-7733444A87D6}.png](EEA1E0CA-6783-4560-96A2-7733444A87D6.png)

1. After this we just push next and install
2. The next step is creating our Root Domain Name, so for that we are going to deploy configuration and select a name for our domain: in this case I will use proving.com

![{6C93A377-5D87-415D-9C5C-62191CDCB750}.png](6C93A377-5D87-415D-9C5C-62191CDCB750.png)

1. once we select our name domain we just click next and restart the system and login with our ADMINSTRATOR DOMAIN account

# Creation of our Active Directory network

1. Go to Windows, Windows Administrative Tools and pick Active Directory Users and Computers

![2026-02-25_21-26.png](2026-02-25_21-26.png)

1. Once we are at the tool, we will create our First OU (Organization Unit) and First User 

![{DE938A48-58B9-4F8F-80D7-7F2CDEDF2F88}.png](DE938A48-58B9-4F8F-80D7-7F2CDEDF2F88.png)

![{D9124186-F853-477D-9831-2722317A1D69}.png](D9124186-F853-477D-9831-2722317A1D69.png)

1. We are gonna set our first user like a admin domain

![{F1668C64-B920-436E-BEA1-2104D81AC466}.png](F1668C64-B920-436E-BEA1-2104D81AC466.png)

1. After creating and giving permission to our User we can log in like the new user 

![{486DAA1D-DB07-4064-8DF3-445BAC37582F}.png](486DAA1D-DB07-4064-8DF3-445BAC37582F.png)

# RAS / NAT Installation

So now we are gonna install RAS / NAT,  this service let us create a tunnel with where our Cliente will be connected to our internal network but still will have access to internet

![{D9B7B1F5-B0CF-4FD3-BF8F-57633CBDAA55}.png](D9B7B1F5-B0CF-4FD3-BF8F-57633CBDAA55.png)

1. So now we are going to our server manage and we are gonna add a new Role and Feature with the next configurations

![{D32D4F52-EA8B-4601-8EA0-46480D476717}.png](D32D4F52-EA8B-4601-8EA0-46480D476717.png)

![{32AB1573-35D3-4DCD-B224-E479760B81A7}.png](32AB1573-35D3-4DCD-B224-E479760B81A7.png)

1. we click and install and wait
2. After installing the new Role we go Tools, Routing and remote access, right click to DC Local, Configure and enable routing and we select NAT (to allow internal red access to internet)

![{045B89C4-0D55-4AF0-91A1-1CE4B0D5FCBB}.png](045B89C4-0D55-4AF0-91A1-1CE4B0D5FCBB.png)

1. next step just next and install and we have successfully configure our RAS /NAT system to let our Client computer have access to the net Installing and setting up  DHCP 

# Setting Up DHCP

1. So now we are going to our server manage and we are gonna add a new Role and Feature with the next configurations as before

![{F68F2F25-E03B-42C3-A044-BD3BD16E0412}.png](F68F2F25-E03B-42C3-A044-BD3BD16E0412.png)

1. after we select DHCP server we just pick next and install
2. The next step is going Tools, DHCP 

![{D04E58FA-86B5-47B2-B30C-E9971BF107B8}.png](D04E58FA-86B5-47B2-B30C-E9971BF107B8.png)

1. we will set the range in the name space: 172.16.0.100:200 (100 we start, 200 we finish)

![{F51271FC-C8B3-497A-8AA9-745F726ABA3C}.png](F51271FC-C8B3-497A-8AA9-745F726ABA3C.png)

1. At the next step we will set the duration of our IP assignment, this depends on the kind of businesses, if you have a little cafe shop is better to have assignment for just hours to avoid keeping the IP busy with a customer that only goes one time to your store
2. Now we are gonna set the Router default gateway, so because of we are doing forwarding we have to use the IP address that have access to internet, at this case the DC IP address

![{62340FA1-120F-4ABA-AC9D-7879CFCD62A1}.png](62340FA1-120F-4ABA-AC9D-7879CFCD62A1.png)

1. now we pick next and finish
2. Now we pick our server domain, select authorize, refresh an we will have our IP scope working in green

![{5E1E5BDF-5D64-48B3-8CF4-B6DA818984B4}.png](5E1E5BDF-5D64-48B3-8CF4-B6DA818984B4.png)

# PowerShell 1000+ users script

at this module we are gonna set up and make use of the script in Powershell created by Josh to automatically create 1k+ users at our DC 

1. Now we will set up local server, at our Sever Manager we will click local Server and desactívate the iE Enhanced Security Configuration

![{8A838E88-182A-4E75-9108-9AF590DF25FF}.png](8A838E88-182A-4E75-9108-9AF590DF25FF.png)

1. We are gonna take the next link and paste into Explorer

```jsx
https://www.youtube.com/redirect?event=video_description&redir_token=QUFFLUhqbjE5Z1AzSjI0ekM2cjBWQlYtVUJlQUNLN05vUXxBQ3Jtc0tuWmY4Szl5aF9jTlF1Z2tHQXE5T0FCeTEzVjg0Vy1TRi1wUUl3aUJLYkhEOEZ3UHVlb012TXJGVGZSLVVNOGxwRVhvTHNPMTNZcEpLTm1CUzl2UGk0aHZaOXRvbTRRalpnOVNtYms2RDNVblNMc19ZOA&q=https%3A%2F%2Fgithub.com%2Fjoshmadakor1%2FAD_PS%2Farchive%2Frefs%2Fheads%2Fmaster.zip&v=MHsI8hJmggI
```

1. So once you Download the archive extract the zip and you can find the next information 

![{69D08D68-4848-4239-AFED-1D9DD91CD294}.png](69D08D68-4848-4239-AFED-1D9DD91CD294.png)

1. we will run powerShell ISE as adminsitrator
2. We will open our Script at the powershell an put the next command to avoid security features and let the script run (Just do it here because is a lab)

![{296D5876-CECC-485A-847D-75D21CD54AA1}.png](296D5876-CECC-485A-847D-75D21CD54AA1.png)

1. We have to locate at the Script directory and once we pick play it start to create users

![{A1A94265-3807-436E-BD5C-458DEECF226D}.png](A1A94265-3807-436E-BD5C-458DEECF226D.png)

1. Now we can go to our AD page and we can see the OU ‘__USERS__’ full of new users

![{34FDB07B-34F8-4295-9C52-074B0A71402C}.png](34FDB07B-34F8-4295-9C52-074B0A71402C.png)

1. And with this we will finish our AD Configuration with DHCP to auto assigned new IP at our network, Remote access to let those machines access to internet and we create more than 1 thousand users that can log now into our AD server

# Setting Up Windows 10 Machine

Now at this point we are gonna start to install our VM Client, that is gonna be Windows 10, We just have to do the same process as we did installing our Windows Server Machine 

- We create our VM with Internal Network adapter to emulate a corporate network

![{B1450145-CDE1-435A-97B5-2387CFE69FE5}.png](B1450145-CDE1-435A-97B5-2387CFE69FE5.png)

1. So once we install our OS Windows 10 we are going to CMD and we are gonna make a ipconfig to be sure that we have an IP and a Default Gateway selected, If we have that means our DHCP server goes well

 

![{094277A0-18BE-411C-9BB3-8BC2AAA50985}.png](094277A0-18BE-411C-9BB3-8BC2AAA50985.png)

# Troubleshooting

So I wanna take advantage and explain a few troubleshooting that I have at this point and how Can I made an analysis and find the problem to this

Once I was checking “ping google.com” I realize it wasn't working:

- First I check if I have internet Connection doing a ping 8.8.8.8 and it works!
- That means the problem was de DNS server, I though was a firewall rule, you know, sometimes firewall and port 53 UDP
- I write the next commands at PowerShell to enable the connections trough  UDP 53 port, does not work 😟
    
    ```jsx
    New-NetFirewallRule -DisplayName "Permitir DNS" -Direction Inbound -LocalPort 53 -Protocol UDP -Action Allow
    ```
    
- I try after this disabling all the Firewall of the system to see if I can sucesfully make ping google.com, doesnt work
    
    ```jsx
    Set-NetFirewallProfile -Profile Domain,Public,Private -Enabled False
    
    ```
    
- After this almos finishing my options I decide to do a ipconfig /all at the Client machine and I saw it! The DNS Server Address was completely different from the DHCP Server address, this misconfiguration make that my client do DNS request to a IP that doesnt exist!

![tenor.gif](tenor.gif)

- So immediately I went to my DHCP server and at scope configuration change the DNS server address and put the same as the DHCP server, come back to the Cliente ipconfig /renew and now, we have it!

![{AD967786-6C58-4D93-B662-5627494EB172}.png](AD967786-6C58-4D93-B662-5627494EB172.png)

# Final configuration Client machine

1. So after this problems that we had here, we can continue with our home lab, so now we are gonna chance the name of our system, so for that we go to configuration, about, and Rename this PC (Advanced),click Change and we are gonna name our client ad set the domain that would be the AD DS

![{21C55D65-78E8-4871-991C-A841AB5A3FE3}.png](21C55D65-78E8-4871-991C-A841AB5A3FE3.png)

1. So, right now we are gonna add whatever of the users that we create before (remember we have more than 1k to choose) and restar the system

![{27CFE383-ACFA-4DC0-A1CC-6D35159CDC9E}.png](27CFE383-ACFA-4DC0-A1CC-6D35159CDC9E.png)

1. Now lets go to our DHCP server, click on the scope and we would have a new archive call “Addresses Leases”, here we can find which computer has joined to our network

![{69DD4443-AC97-4F72-9653-B541E8D91CEF}.png](69DD4443-AC97-4F72-9653-B541E8D91CEF.png)

1. We can check also at Active Directory Users and Computer that we already has add a new computer or client to our AD server

![{E80231C2-7C6F-4B18-8532-EA2DF428E699}.png](E80231C2-7C6F-4B18-8532-EA2DF428E699.png)

1. Now we came back to our Client machine and we can login with whatever user that we created before

![{C09366A5-2D98-4B34-8A01-B26806F774C1}.png](C09366A5-2D98-4B34-8A01-B26806F774C1.png)

![{2A4A27F9-949A-417C-8E61-767EC1ED5CF0}.png](2A4A27F9-949A-417C-8E61-767EC1ED5CF0.png)

- So with this we can finish this LAB, this is the base for now, I want to continue practicing over this lab and continue adding new features, configurations and more!