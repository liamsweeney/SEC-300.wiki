# Week 2 Linux Hardening Assignment

For this assignment we were asked to add new security controls to our fresh Ubuntu system, as well as some new users with different security protocols for each.

## UFW Firewall rules 

Using the commands shown below I was able to add port 22 for remote access via PuTTy as well as a rule for incoming connections from port 80:

![](https://user-images.githubusercontent.com/47860561/127905879-07c2a98b-3ebb-4b02-ab77-f26bfc566529.png)

In the next screenshot you can see me block the IP address 10.0.5.150 using the following commands:

![](https://user-images.githubusercontent.com/47860561/127908539-87fe490f-372c-46c4-985a-62692d498c60.png)

## Installing Logwatch

Logwatch is a program that a system security admin can use to monitor the actions taken on their systems to make sure that everything security control is working properly, and that no user is doing something they shouldn't be.

Using the below commands I create my directory for Logwatch for my installation, and copy over my Logwatch files:

![](https://user-images.githubusercontent.com/47860561/127909584-9dc6d468-9565-4acd-bbac-25a703434e8d.png)

The image underneath shows what my configuration file for Logwatch looks like, with the mailing address for the logs highlighted in yellow:

![](https://user-images.githubusercontent.com/47860561/127915620-9696f936-8ef6-4b62-b58b-d8bf7c6151cf.png)

## Installing fail2ban

The below images show the commands I used to install and configure the fail2ban service:

![](https://user-images.githubusercontent.com/47860561/127911298-b8f9092d-e499-4486-bb9f-ed19c93cc895.png)

![](https://user-images.githubusercontent.com/47860561/127913674-93327e54-3e86-48d5-88b4-fa332460bdb0.png)

The below screenshot shows a configuration file with the ban timer and a whitelisted IP:

![](https://user-images.githubusercontent.com/47860561/127913930-9d92d21e-338c-4aab-bebf-b6ad0e67ea56.png)

## Adding New Users and Editing the Sudoers File

Using the Useradd command I added the three users show below:

![](https://user-images.githubusercontent.com/47860561/128530703-35423f62-9952-4a8b-83f3-dddd32885527.png) 

Then by using nano, I changed my /etc/sudoers file to look like the image below:

![](https://user-images.githubusercontent.com/47860561/128768852-eed3775e-55e0-47b0-8fc6-0588f822e0f1.png)

## Logwatch Output

After configuring my alias and testing them out with my users I can look at the output of the logwatch command, to see the interactions on the server as show below:

![](https://user-images.githubusercontent.com/47860561/128768726-42894f96-dc55-4962-9618-b7ad66cd9073.png)
