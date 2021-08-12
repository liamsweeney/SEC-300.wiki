# SEC-300-02 Windows Hardening Assignment
 In this assignment the purpose was to better increase security on our windows system through the use of the built in Local Security Policy feature and other steps taken to reduce the risk of ransomware and remote code execution style attacks. 

## Using Local Security Policy to Secure the System

By searching for "Local Security Policy" in the bottom left search bar for windows, I pulled up the utility to secure the system. The below images show what changes I made to the Password Policy section of the utility to add more days until the password expires, as well as adding complexity and lockout policy for wrong passwords:

![](https://user-images.githubusercontent.com/47860561/129230083-684c0891-83ca-4b8b-9a75-a300af51c53c.png)

![](https://user-images.githubusercontent.com/47860561/129230928-9f6a6250-f856-4e22-a259-54b4d19ef0a3.png)

The next image displays what the settings that I configured for the windows Audit Policy are. The auditing that I had enabled pertained to both successful and failed attempts and logged these on the system:

![](https://user-images.githubusercontent.com/47860561/129231617-0c37026b-1471-44e3-b105-3c35d8849714.png)  


  