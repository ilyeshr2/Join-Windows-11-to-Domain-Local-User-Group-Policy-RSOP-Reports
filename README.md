<h1>Overview: Lab 5 Join Windows 10 to Domain (Local User), Group Policy, RSOP Reports</h1>

This section of the lab we will be **joining a Windows 11 machine to a domain** with a **local user**, configuring **Group Policy** settings, and generating **RSOP (Resultant Set of Policy) reports** to analyze the applied policies.

<h2>Objectives</h2>
The project focuses on how to manage and enforce policies across computers in a domain using Group Policy Objects (GPOs) and review their application using RSOP reports. 


<h2>Documentation</h2>

Befor starting we will switch back to the Windows 11 Project machine and enable the administrator account and we will create a dedicated Help Desk account in Active Directory (AD) and managing it using command-line tools (CMD)

Open File Explorer, right-click This PC, and select Manage. This will open Computer Management.

1. <p align="center">
   <img src="media-lab4/1.png" height="100%" width="100%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>

Expand Local Users and Groups, then select Users. Right-click on Administrator and click Properties.
The Account is disabled option is checked by default. Uncheck it, then select Apply and click OK.

2. <p align="center">
   <img src="media-lab4/2.png" height="100%" width="100%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>

Click on Administrator again and select Set Password → Proceed. Create a password, then click OK. A prompt will appear confirming that your password has been set.

3. <p align="center">
   <img src="media-lab4/3.png" height="100%" width="100%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>


Now that the Administrator account is enabled and the password is set, log into that account by first signing out of your Windows 11 Project machine. Right-click the bottom-left Windows icon, select Shut down or sign out, and then choose Sign out.


4. <p align="center">
   <img src="media-lab4/4.png" height="100%" width="100%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>

Next, we will download the RSAT tools to enable access to Active Directory on a local level. 

Before Downloading we are going to change the VM network because right now our VM is in host only mode 
Shut down the Win11 VM completely, In VirtualBox, select Win11 > Settings > Network > Adapter 2.

5. <p align="center">
   <img src="media-lab4/7.png" height="100%" width="100%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>

Check Enable Network Adapter and set Attached to: NAT. Click OK.

6. <p align="center">
   <img src="media-lab4/8.png" height="100%" width="100%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>

Start the VM. Type "Optional" in the search bar at the bottom left and click on Add an optional feature, then select Add a feature.

7. <p align="center">
   <img src="media-lab4/5.png" height="100%" width="100%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>


Type "RSAT" in the search bar for a quicker search, then install the following 7 features:

- RSAT: Active Directory Certificate Services Tools
- RSAT: Active Directory Domain Services and Lightweight Directory Services Tools
- RSAT: DHCP Server Tools
- RSAT: DNS Server Tools
- RSAT: Group Policy Management Tools
- RSAT: Remote Desktop Services Tools
- RSAT: Server Manager

Click **Install (7)**. Once the installation is complete, restart the virtual machine.

8. <p align="center">
   <img src="media-lab4/6.png" height="100%" width="100%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>

9. <p align="center">
   <img src="media-lab4/9.png" height="100%" width="100%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>

Now that all of our administrative tools are installed, we can verify this by clicking the Windows icon at the bottom left and looking for Windows Administrative Tools.

10. <p align="center">
   <img src="media-lab4/10.png" height="100%" width="100%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>

After the restart, open Internet Explorer and download Google Chrome from the web. Once Chrome is installed, download the TeamViewer Full Client 64-bit. We will be using TeamViewer in our upcoming homelabs.

11. <p align="center">
   <img src="media-lab4/11.png" height="100%" width="100%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>
11.2. <p align="center">
   <img src="media-lab4/11-2.png" height="100%" width="100%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>

Now that we downloaded RSAT and Teamviewer Shut down The VM and change to Adapter 1   

Now lets switch to Our Win Server 2022 to create Our Help Desk account with the appropriate permissions for administrative tasks through Active Directory.

Now, open "Active Directory Users and Computers," click on "View" at the top, and then select "Advanced Features" to enable advanced options in the interface.

12. <p align="center">
   <img src="media-lab4/12.png" height="100%" width="100%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>

 the "Harrache.com" domain, select "Users," then right-click on the "Administrator" account and choose "Copy." This will replicate the appropriate permissions from the Administrator account to the new Help Desk account, ensuring it has the necessary administrative permissions for tasks.

13. <p align="center">
   <img src="media-lab4/13.png" height="100%" width="100%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>

For the new Help Desk account, use "Helpdesk" as both the first name and last name, and set the same for the User logon name (Helpdesk). This will help maintain consistency and clarity for the account.
Create a password for our helpdesk account. Then select “finish”.

14. <p align="center">
   <img src="media-lab4/14.png" height="100%" width="100%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>

Now we can see that our Helpdesk account is part of the same groups as our Administrator account.

15. <p align="center">
   <img src="media-lab4/14.png" height="100%" width="100%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>

We have successfully created the Helpdesk account using Active Directory Users and Computers 

In our previous Lab we have added the VM to Harrache.com domain
connect with Helpdesk

16. <p align="center">
   <img src="media-lab4/16.png" height="100%" width="100%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>


<h2>Now Lets Start Our Lab 5</h2>

In this home lab, we will create another virtual machine running Windows 10, named Desktop2, to simulate a local user account for testing purposes. This virtual machine will represent an employee in our lab environment. For example, if this user encounters password issues, we can reset it using the Help Desk account on our primary Windows 11 virtual machine.

Follow this Lab to creat a Win11 VM and rename it [Lab 4 : Windows 11, Join Machine to Domain, Server Manager]([https://github.com/Simokid/Common-Active-Directory-Issues-CMD-Commands-PC-Offline](https://github.com/ilyeshr2/Windows10-Join-Machine-to-Domain))


17. <p align="center">
   <img src="media-lab4/17.png" height="100%" width="100%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>


Now that Desktop2 is created, we can create a user for this computer. To do this, open up your Helpdesk PC virtual machine and sign in as Helpdesk. Keep in mind that Windows Server 2022 needs to be running in the background to provide access to Active Directory Users and Computers on our Desktop1 lab machine.

Remember, we currently have three virtual machines running: Windows Server 2022, Windows 11 Helpdesk, and our newly created Windows 11 local user account.


18. <p align="center">
   <img src="media-lab4/18.png" height="100%" width="100%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>

Let’s open Active Directory Users and Computers on the Windows 10 Helpdesk machine. Right-click on our domain Harrache.com, then select New → Organizational Unit. Name the first Organizational Unit HR. Repeat the process and create a second Organizational Unit, naming it IT. You should now have two OUs: HR and IT.

19. <p align="center">
   <img src="media-lab4/19.png" height="100%" width="100%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>

Next, let’s create a user in Active Directory. Right-click on Users under the domain, then select New → User. Name the user Bob (first and last name) and set the Logon Name to Bob. Make sure all the options are unchecked, then set a password for Bob and click Finish to complete the user creation.

20. <p align="center">
   <img src="media-lab4/20.png" height="100%" width="100%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>

Now, let's drag the newly created user Bob into the HR organizational unit (OU). When the prompt appears asking if you are sure, click Yes to confirm the action. This will successfully move Bob into the HR OU.

21. <p align="center">
   <img src="media-lab4/21.png" height="100%" width="100%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>

Next, move the 'Helpdesk' user into the IT OU. After completing this, you should have 'Bob' in the HR OU and 'Helpdesk' in the IT OU. To verify the users' locations, enable 'Advanced Features' by selecting the 'View' tab at the top, then choosing 'Advanced Features'.

Now, to locate the user 'Bob,' right-click on the domain Harrache.com and select 'Find.' In the 'Find' window, right-click on 'Users' and choose 'Properties.' Then, select 'Entire Directory' and type 'Bob' in the search box. Double-click on his name when it appears, and navigate to the 'Objects' tab to view his details.

22. <p align="center">
   <img src="media-lab4/22.png" height="100%" width="100%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>

23. <p align="center">
   <img src="media-lab4/23.png" height="100%" width="100%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>


In the Objects tab, you should see that Bob is part of the HR organizational unit, listed as Harrache.com/HR/Bob.


24. <p align="center">
   <img src="media-lab4/24.png" height="100%" width="100%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>

We can confirm this with Helpdesk.

25. <p align="center">
   <img src="media-lab4/25.png" height="100%" width="100%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>


Let's navigate to Group Policy Management in Server Manager using our Helpdesk account. From there, go to "Tools" and select "Group Policy Management."

26. <p align="center">
   <img src="media-lab4/26.png" height="100%" width="100%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>


This will display the group policy for our domain controller. Select "Domains" → "Harrache.com" → "Default Domain", then click "Generate Report." Next, go to "Settings" and click "Show All" in the top-right corner.

27. <p align="center">
   <img src="media-lab4/27.png" height="100%" width="100%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>


This report offers a comprehensive view of various policies, including account policies, password policies, and account lockout policies. It is an invaluable tool for understanding the policies applied to a user. For instance, we can observe that the Account Lockout Policy is configured with a threshold of 0 invalid logon attempts. This setting poses a security risk, as it allows unlimited login attempts, making the system vulnerable to brute-force attacks.


28. <p align="center">
   <img src="media-lab4/28.png" height="100%" width="100%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>

To modify this policy, right-click on "Default Domain Policy" and select "Edit."

29. <p align="center">
   <img src="media-lab4/29.png" height="100%" width="100%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>


Select "Policy," navigate to "Windows Settings," then to "Security Settings," and double-click on "Account Policies."

30. <p align="center">
   <img src="media-lab4/30.png" height="100%" width="100%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>

Double-click "Account lockout duration," enable the "Define this policy setting" option, and set it to 1 minutes. Additionally, as a personal preference, you can modify the "Account lockout threshold" by double-clicking it and reducing the number of invalid logon attempts from 5 to 4.

31. <p align="center">
   <img src="media-lab4/31.png" height="100%" width="100%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>

Now, let's configure some settings in the Password Policy tab. Adjust the Minimume password length to x chars.

32. <p align="center">
   <img src="media-lab4/32.png" height="100%" width="100%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>


After configuring the policies, let's enforce them by right-clicking on "Default Domain Policy" and selecting "Enforced."


33. <p align="center">
   <img src="media-lab4/33.png" height="100%" width="100%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>


To verify that our policies have been updated, open Server Manager and navigate to Tools → Group Policy Management → Default Domain Policy. Generate a report, go to Settings, and select Show All. Confirm that all changes are enforced: the Maximum password age is set to x days, and the Account lockout threshold and Account lockout duration reflect the configurations we applied.


34. <p align="center">
   <img src="media-lab4/34.png" height="100%" width="100%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>






