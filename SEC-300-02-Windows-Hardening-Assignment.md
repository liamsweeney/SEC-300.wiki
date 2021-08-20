# SEC-300-02 Windows Hardening Assignment
 In this assignment the purpose was to better increase security on our windows system through the use of the built in Local Security Policy feature and other steps taken to reduce the risk of ransomware and remote code execution style attacks. 

## Using Local Security Policy to Secure the System

By searching for "Local Security Policy" in the bottom left search bar for windows, I pulled up the utility to secure the system. The below images show what changes I made to the Password Policy section of the utility to add more days until the password expires, as well as adding complexity and lockout policy for wrong passwords:

![](https://user-images.githubusercontent.com/47860561/129230083-684c0891-83ca-4b8b-9a75-a300af51c53c.png)

![](https://user-images.githubusercontent.com/47860561/129230928-9f6a6250-f856-4e22-a259-54b4d19ef0a3.png)

The next image displays what the settings that I configured for the windows Audit Policy are. The auditing that I had enabled pertained to both successful and failed attempts and logged these on the system:

![](https://user-images.githubusercontent.com/47860561/129231617-0c37026b-1471-44e3-b105-3c35d8849714.png)  

## Hiding Administrator and Creating a Banner

The images shown below show the settings that were changed in the local policies section of the utility. The first image displays the names of the administrator and guest users changed to go along with the system naming protocol while also obfuscating their purpose, helping to prevent brute force attacks on the system:

![](https://user-images.githubusercontent.com/47860561/129240335-56bac43a-d998-4fe9-9eac-48a9432294db.png)

The second image displays the settings utilized to initiate a banner to pop up before a user can sign on to the system, with the third image being the banner itself:

![](https://user-images.githubusercontent.com/47860561/129240826-e087361b-fdcc-4736-8efd-8e6777948e3a.png)

![](https://user-images.githubusercontent.com/47860561/129241154-df74e162-77df-4c38-9ad8-9528f37f3707.png)

## Securing the System Against Ransomware with Windows Defender

By going to the bottom left Windows system search bar I typed in "Windows Defender" and was taken to the Windows Defender page where I was able to access the settings so that they could be changed to secure the system better against attack. The following images show the various settings that I enabled in the Virus & threat protection tab of the Windows Defender settings. 

The first image below shows the Automatic sample submission setting turned off, so as not to accidentally send private information to Microsoft:

![](https://user-images.githubusercontent.com/47860561/130281925-52356cb7-0a59-4854-9244-c3a3bda8669a.png)

The next image shows the Controlled folder access setting turned on in the Ransomware protection tab:
![](https://user-images.githubusercontent.com/47860561/130282130-fab80a39-2e6a-4605-91c1-026f00ae94d3.png) 

The following image shows a simulated ransomware attack being blocked by Windows Defender:
![](https://user-images.githubusercontent.com/47860561/130284408-703f58d0-d13a-4974-b0d8-b88990bc1940.png)

The next image shows an untrusted application being blocked from saving a .txt file on the system:
![](https://user-images.githubusercontent.com/47860561/130285632-19a8b3b1-d66d-43ab-b70e-231128bd4fb3.png)

The final image shows the same program as above "BabelPad.exe" being added as a trusted application in the Controlled folder access tab:
![](https://user-images.githubusercontent.com/47860561/130285632-19a8b3b1-d66d-43ab-b70e-231128bd4fb3.png)
  